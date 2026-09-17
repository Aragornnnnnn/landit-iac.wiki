# Incident Response Runbook

Production 장애를 감지한 시점부터 복구와 후속 작업을 남길 때까지 사용하는 공통 절차입니다. 개별 증상의 조사 명령은 [Troubleshooting](Troubleshooting)에서 확인합니다.

## 적용 범위

- Production BE·AI 5xx, 응답 지연과 주요 사용자 경로 실패.
- Sentry 신규·회귀·급증 issue.
- Grafana `CRITICAL`, `WARNING`, `MONITORING`.
- ECS, ALB, SSM, 관측 파이프라인과 Terraform 문제.
- Push Queue 적체, DLQ와 Scheduler 문제.
- WAF Count, ALB access log와 공통 콘텐츠 제공 문제.

develop은 production 변경 전 재현과 검증에 사용합니다. develop 정상만으로 production 복구를 선언하지 않습니다.

## 대응 원칙

- 사실, 가설, 실행한 조치와 검증 결과를 구분합니다.
- 알림 이름과 상위 오류 코드만으로 원인을 정하지 않습니다.
- 발생 시각을 맞춰 BE, AI, ECS, ALB, Sentry와 Grafana 증거를 비교합니다.
- read-only 확인부터 시작합니다.
- 상태를 바꾸는 조치는 정확한 대상, 영향과 복구 방법을 정한 뒤 승인받습니다.
- 알림이 Resolved로 바뀌어도 사용자 경로와 실제 resource 상태를 따로 확인합니다.
- credential, 사용자 원문, raw prompt와 message body를 incident 기록에 넣지 않습니다.

## 1. 감지와 접수

알림을 받으면 다음 항목을 먼저 기록합니다.

| 항목 | 기록할 내용 |
| --- | --- |
| 발생 시각 | 원본 alert·event 시각과 `Asia/Seoul` 환산 시각 |
| 환경 | `prod`인지 확인 |
| 서비스 | BE, AI, 공통 인프라, Push 또는 관측 경로 |
| 신호 | Grafana severity, Sentry issue, health 실패 또는 사용자 제보 |
| 원본 | Sentry event나 Grafana alert 상세 링크 |
| 최초 영향 | 확인된 endpoint, 기능과 사용자 범위 |

Discord 메시지만 복사하지 말고 원본 alert를 엽니다. 동일한 알림이 묶이거나 재전송됐는지 확인해 최초 발생 시각을 보존합니다.

### 신호 해석

| 신호 | 첫 판단 |
| --- | --- |
| `CRITICAL` | 즉시 사용자 영향과 서비스 상태를 확인 |
| `WARNING` | 제한적 오류나 성능 저하가 지속되는지 확인 |
| `MONITORING` | 서비스 장애와 telemetry 공백을 모두 확인 |
| Sentry 신규·회귀 | exception 발생 경로와 배포 SHA를 확인 |
| Sentry 반복 급증 | 같은 issue의 발생 빈도와 영향 범위를 확인 |

신호의 severity는 조사 우선순위입니다. 원인이나 최종 incident 등급을 자동으로 결정하지 않습니다.

## 2. 영향 확인

먼저 public health를 확인합니다.

```bash
curl -sS -o /dev/null -w 'BE %{http_code}\n' \
  https://api.landit.im/actuator/health
curl -sS -o /dev/null -w 'AI %{http_code}\n' \
  https://ai.landit.im/health
```

health가 정상이어도 실제 사용자 기능은 실패할 수 있습니다. 비밀정보와 운영 데이터를 만들지 않는 범위에서 영향을 받은 API 또는 화면 흐름을 확인합니다.

다음 질문에 답합니다.

- 전체 요청이 실패합니까, 특정 endpoint나 workflow만 실패합니까?
- BE와 AI 중 어느 경계에서 처음 실패합니까?
- 새 배포, SSM 변경, Terraform apply와 발생 시각이 겹칩니까?
- 오류율, 지연과 affected user 범위가 증가하고 있습니까?
- 데이터 손상, 보안 또는 message 중복 위험이 있습니까?

확인하지 못한 영향은 사실로 적지 않습니다. `확인 필요`로 분리합니다.

## 3. 대응 선언과 기록

한 명을 진행 담당으로 정합니다. 인원이 충분하면 기록 담당을 따로 둡니다.

진행 담당은 다음 항목을 유지합니다.

- 현재 확인된 영향과 범위.
- 가장 최근의 시간순 증거.
- 검증 중인 가설.
- 승인받은 조치와 실행자.
- 복구 기준과 다음 확인 시각.

여러 사람이 같은 resource를 동시에 바꾸지 않습니다. Terraform, ECS, SSM, WAF, Grafana와 Queue 조치는 진행 담당을 거쳐 한 흐름으로 관리합니다.

## 4. 증거 수집

### 애플리케이션과 관측 신호

1. Grafana alert의 condition, service, severity와 evaluation 시각을 확인합니다.
2. Overview에서 같은 시각의 5xx, latency, 배포 annotation과 BE·AI 로그를 봅니다.
3. Sentry event의 environment, stack trace, cause와 release 정보를 확인합니다.
4. BE wrapper 오류라면 같은 시각의 AI 응답·로그와 ALB 상태를 비교합니다.

`AI_GENERATION_FAILED`는 BE가 AI 호출 실패를 감싼 코드입니다. model, provider, network, timeout과 AI 5xx 중 어느 원인인지 하위 증거로 확인합니다.

### ECS와 ALB

Production ECS service를 read-only로 확인합니다.

```bash
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws ecs describe-services \
  --cluster prod-landit-cluster \
  --services prod-landit-api prod-landit-worker \
  --query 'services[].{Name:serviceName,Desired:desiredCount,Running:runningCount,Primary:deployments[?status==`PRIMARY`]|[0].rolloutState,Task:taskDefinition}' \
  --output table
```

새 task가 반복 종료되면 stopped task의 `stopCode`, `stoppedReason`, container reason과 CloudWatch startup log를 확인합니다. ALB target은 정확한 target group ARN을 먼저 확인한 뒤 조회합니다.

```bash
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

### 설정과 변경 이력

- 실행 중인 task definition의 image와 SSM parameter 이름을 확인합니다.
- BE·AI release, deployment workflow와 Git commit SHA를 확인합니다.
- 최근 IaC commit과 Terraform apply 기록을 확인합니다.
- 값 자체를 읽지 않고 SSM name, type과 version만 확인합니다.
- IaC drift가 의심되면 read-only plan을 만들고 전체 변경을 검토합니다.

증거는 사건 발생 전후를 함께 봅니다. 한 시점의 정상 값만으로 장애가 없었다고 결론내리지 않습니다.

## 5. 원인 경계 좁히기

| 경계 | 확인할 증거 |
| --- | --- |
| BE 애플리케이션 | controller·client stack trace, DB·thread pool, task log와 배포 SHA |
| BE→AI | request timeout, AI health·status, 응답 code와 같은 시각의 AI log |
| AI 애플리케이션 | provider·model 설정, validation·repair log, process 상태와 배포 SHA |
| ECS 배포 | PRIMARY rollout, stopped reason, image 존재, health check와 task 설정 |
| ALB와 WAF | target health, listener rule, ALB status, access log와 WAF Count |
| SSM 설정 | parameter 이름·version, task definition mapping과 새 deployment |
| 관측 파이프라인 | app export, CloudWatch, Firehose, Loki 또는 alert route |
| Push | Queue attribute, Consumer 상태, Scheduler, Alarm과 DLQ count |

가설마다 반증할 수 있는 다음 확인을 정합니다. 증거가 맞지 않으면 가설을 버리고 기록을 고칩니다.

## 6. 완화와 승인

### Read-only 기본 확인

다음 작업은 정확한 환경과 대상을 확인한 뒤 기본 조사에 사용할 수 있습니다.

- Sentry event와 trace 조회.
- Grafana dashboard, alert 상태와 Loki 조회.
- AWS `describe`, `list`, `get` 계열 조회.
- public health와 비민감 smoke test.
- Terraform state 조회와 plan.
- Git history, workflow와 배포 SHA 확인.

### 승인 필수 변경

| 조치 | 승인 전에 정할 내용 |
| --- | --- |
| Terraform apply·destroy | saved plan, 추가·변경·삭제, 영향과 복구 방법 |
| ECS 재배포·scale·task 교체 | cluster, service, revision, 사용자 영향과 되돌릴 revision |
| SSM·secret 변경 | parameter 이름, 소비 task, 재배포와 rotation 순서 |
| WAF action·한도 변경 | 대상 rule, 오탐·공유 NAT, 신뢰 IP 예외와 rollback |
| Grafana·Sentry rule 또는 route 변경 | 정확한 rule, 수신 채널, 알림 누락·중복 영향 |
| Queue·DLQ 이동·삭제·재처리 | Queue, message 범위, 멱등성, 중복 발송과 복구 |
| S3 object·log·state·운영 데이터 삭제 | 정확한 bucket·key, 보존 요구와 복구 가능 여부 |

가능한 조치 중 영향이 가장 작고 되돌릴 수 있는 방법을 선택합니다. 원인을 확인하지 않은 반복 재배포, timeout 증가와 대규모 설정 변경은 피합니다.

운영 IaC plan은 현재 API·AI image digest를 캡처하고 apply 직전 같은 deployment인지 다시 확인합니다. 코드 롤백은 보존된 task revision과 ECR digest, 저장 데이터·BE/AI 인증 호환성을 확인한 뒤 진행합니다. 이미지 롤백만으로 SSM 값과 DB 채널 설정이 복구되지는 않습니다. [배포 중 이미지와 학습 보존](Terraform-Operations#배포-중-이미지와-학습-보존)을 따릅니다.

## 7. 복구 확인

알림 상태 하나가 아니라 다음 조건을 함께 확인합니다.

- 영향을 받은 사용자 경로와 BE·AI health가 정상입니다.
- ECS PRIMARY deployment가 `COMPLETED`이고 desired count와 running count가 일치합니다.
- ALB target이 `healthy`입니다.
- 같은 오류의 신규 발생, 5xx와 latency가 관찰 구간에서 정상으로 돌아왔습니다.
- Sentry와 Grafana에 대응 뒤 새 이상 신호가 없습니다.
- Push 장애라면 backlog가 감소하고 DLQ 추가 증가와 중복 발송이 없습니다.
- Scheduler 실패라면 기존 DLQ의 Consumer 실패와 구분하고 예약·캠페인 상태를 확인합니다. 이메일은 SES 접수와 실제 수신을 분리해 검증합니다.
- 배포 중 학습 장애라면 동일 학습의 진행·피드백 저장·재요청 복구를 확인합니다. health만으로 종료하지 않습니다.
- IaC 변경이 있었다면 후속 plan에 의도하지 않은 drift가 없습니다.
- 임시 rule, credential, 우회 설정과 test data를 정리했습니다.

관찰 구간은 해당 alert의 평가·pending·재전송 주기보다 짧게 잡지 않습니다. Resolved 직후 바로 종료하지 않습니다.

## 8. 종료와 후속 조치

종료 기록에는 다음 내용을 남깁니다.

- 최초 감지, 영향 시작, 완화, 복구 확인과 종료 시각.
- 확인된 원인과 이를 뒷받침한 증거.
- 실행한 변경, 승인자와 검증 결과.
- 남은 위험과 임시 조치.
- 재발 방지 issue, 담당과 검증 기준.
- 함께 갱신할 source 문서와 Wiki 페이지.

근본 원인이 확인되지 않았다면 `미확인`이라고 씁니다. wrapper 오류나 상관관계를 원인으로 바꾸지 않습니다.

## 상황 공유 형식

```markdown
### 현재 상태

- 사실. [확인한 상태와 시각]
- 영향. [확인된 사용자·기능 범위]

### 조사

- 증거. [원본 alert, dashboard, event 또는 AWS 상태]
- 가설. [현재 검증 중인 원인 후보]
- 반증 확인. [다음 read-only 확인]

### 조치

- 실행. [승인받아 실행한 변경 또는 아직 실행하지 않음]
- 결과. [명령·workflow 결과]
- 검증 결과. [health, 사용자 경로, ECS, ALB와 관측 신호]

### 다음

- 다음 확인 시각. [시각]
- 남은 위험. [확인할 항목]
- 후속 작업. [issue와 완료 기준]
```

사용자 원문, credential, raw prompt, message body와 내부 식별자를 상황 공유에 붙이지 않습니다.

## 관련 문서

- [Observability and Alerting](Observability).
- [Troubleshooting](Troubleshooting).
- [Terraform Operations](Terraform-Operations).
- [Secrets and Configuration](Secrets-and-Configuration).
- [Push Notifications](Push-Notifications).
- [Content Delivery](Content-Delivery).
- [Landit Backend Troubleshooting](https://github.com/Aragornnnnnn/landit-be/wiki/Troubleshooting).
- [Landit AI Troubleshooting and Observability](https://github.com/Aragornnnnnn/landit-ai/wiki/Troubleshooting-and-Observability).

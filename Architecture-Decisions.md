# Architecture Decisions

이 페이지는 여러 Terraform root와 운영 절차에 영향을 주는 결정을 기록합니다. 세부 resource 속성은 코드와 각 운영 문서를 기준으로 확인합니다.

## 상태

| 상태 | 의미 |
| --- | --- |
| `Accepted` | 현재 코드와 운영 절차가 따르는 결정 |
| `Review` | 현재 동작은 유지하지만 조건이 충족되면 다시 결정할 항목 |
| `Superseded` | 새 결정으로 교체된 항목 |

## 현재 결정

| 결정 | 상태 | 선택한 방식 | 이유 |
| --- | --- | --- | --- |
| Terraform state | Accepted | state-backend bootstrap, terraform-actions bootstrap, shared, develop, production을 별도 state로 관리 | 소유권과 변경 범위를 분리하기 위함 |
| Application platform | Accepted | 공통 module을 사용하되 develop은 EC2 Compose, production은 ECS·ALB | 환경별 실행 구조와 변경 범위를 구분하기 위함 |
| Runtime secret | Accepted | SSM 값은 Terraform 밖에서 관리하고 runtime mapping은 이름만 참조 | secret이 Terraform state에 남는 범위를 줄이기 위함 |
| Terraform Actions 인증과 plan 전달 | Accepted | target·phase별 OIDC role과 private S3 saved plan, SHA-256 검증 사용 | public 저장소에서 장기 credential과 평문 plan artifact 노출을 피하기 위함 |
| 장기기억 활성화 | Accepted | WRITE와 USE를 분리해 단계적으로 활성화 | 저장 오류와 검색 품질을 관찰한 뒤 사용자 응답 경로에 반영하기 위함 |
| DNS | Accepted | Vercel이 record를 관리하고 Terraform은 ALB와 endpoint를 제공 | 현재 DNS 소유 경계를 유지하기 위함 |
| 공통 콘텐츠 | Accepted | private S3와 CloudFront OAC를 shared root가 소유 | public S3 없이 환경 공통 이미지를 제공하기 위함 |
| 애플리케이션 지표 | Accepted | BE·AI가 OTLP로 Grafana Cloud에 직접 전송 | 애플리케이션 route와 runtime 지표를 환경 label로 조회하기 위함 |
| 애플리케이션 로그 | Accepted | CloudWatch Logs에서 Firehose를 거쳐 Grafana Loki로 전송 | AWS 원본 로그를 유지하면서 통합 검색하기 위함 |
| production 장애 알림 | Accepted | Grafana와 Sentry를 서로 다른 Discord 경로로 전달 | 지표 기반 장애와 exception issue를 구분하기 위함 |
| Push Consumer | Accepted | 별도 worker 없이 Backend API service가 Push Queue를 소비 | 현재 처리 책임과 배포 단위를 늘리지 않기 위함 |
| 인프라 배포 이미지 | Accepted | 실행 digest를 plan에 고정하고 apply 직전 비교, 이전 task revision 보존 | IaC 변경에 다른 코드 배포가 섞이는 것을 막기 위함 |
| 일회성 알림과 SES | Accepted | 환경별 예약 그룹·기존 Push Queue·DLQ 재사용, 발신 identity는 개발 root 단일 소유 | 알림별 서버를 늘리지 않고 권한과 발신 구성을 분리하기 위함 |
| 공통 콘텐츠 브라우저 경로 | Accepted | CloudFront 조회 CORS와 S3 presigned PUT CORS 분리 | 공개 조회와 관리자 업로드의 요구가 다르기 때문 |

## 재검토할 결정

| 항목 | 현재 상태 | 다시 결정할 조건 |
| --- | --- | --- |
| WAF action·한도 | Common Count, 관리형 IP reputation action 유지, 선택 label·rate Block | 실제 차단 로그와 정상 트래픽·공유 NAT 영향을 근거로 변경 검토 |
| Sentry relay 실패 보관 | 비동기 재시도 뒤 실패 destination과 DLQ 없음 | 알림 유실 추적과 재처리가 운영 요구가 된 뒤 |
| Grafana CloudWatch integration | 조직 정책 제약으로 사용하지 않음 | `tag:GetResources` 제약이 해소된 뒤 |
| Push Scheduler | dev·prod root 기본값 `ENABLED` | 발송 정책·시각·처리 용량 변경 시 실제 예약 상태와 E2E를 재검증 |
| CloudFront custom domain | 기본 CloudFront domain 사용 | custom domain과 TLS 정책이 제품 요구가 된 뒤 |

Review 상태를 현재 적용 예정인 변경처럼 쓰지 않습니다. 조건이 충족되면 새 ADR에서 대안, 영향과 검증 기준을 비교합니다.

## ADR-001. Terraform Actions OIDC와 private saved plan

### 상태

Accepted.

### 배경

public 저장소의 Terraform workflow가 target별 state를 읽고 apply하려면 장기 AWS credential 없이 인증해야 합니다. saved plan에는 민감 값이 평문으로 포함될 수 있어 public GitHub Actions artifact로 전달할 수 없습니다.

### 결정

plan·apply와 shared·develop·production 조합별 OIDC role을 분리합니다. `plan-and-apply`의 saved plan은 실행별 private S3 key로 전달하고 apply 전에 SHA-256을 검증합니다. role trust는 정확한 GitHub environment subject에 고정하고, mutation 권한은 target별 리소스와 정확한 runtime role ARN으로 제한합니다.

### 검토한 대안

- 기존 BE·AI 배포 role 재사용은 저장소와 subject 경계가 달라 선택하지 않았습니다.
- 장기 access key는 rotation과 유출 위험 때문에 선택하지 않았습니다.
- GitHub Actions artifact는 public 저장소의 plan 기밀성 경계에 맞지 않아 선택하지 않았습니다.

### 영향

후속 Terraform 변경이 새 mutation을 요구하면 먼저 bootstrap policy를 검토하고 확장해야 합니다. required reviewer·wait timer는 workflow 코드 밖의 GitHub 설정이므로 실행 전에 실제 보호 규칙을 확인합니다. 2026-08-28의 reviewer 부재 기록을 현재 상태로 간주하지 않습니다.

### 검증

OIDC trust의 audience와 subject, role별 target 권한, plan bucket의 public access block·암호화·lifecycle, workflow의 실행별 key와 SHA-256 검증을 확인합니다. apply 결과는 해당 target의 live 리소스와 실제 사용 경로로 별도 검증합니다.

### 다시 검토할 조건

GitHub required reviewer를 도입하거나, 새 Terraform target·state·mutation이 추가되거나, saved plan 보관 정책이 바뀔 때 다시 검토합니다.

## ADR-002. 장기기억 WRITE와 USE 단계적 활성화

### 상태

Accepted.

### 배경

장기기억 저장과 검색을 동시에 켜면 저장 오류와 검색 품질 문제가 즉시 사용자 응답에 함께 영향을 줄 수 있습니다. SSM 값 변경은 실행 중인 container에 자동 반영되지 않습니다.

### 결정

두 플래그를 처음에는 모두 비활성화하고, 먼저 `WRITE=true`, `USE=false`로 저장 경로만 관찰한 뒤 검증을 통과하면 `USE=true`를 별도 승인으로 활성화합니다. 각 변경 뒤 Backend를 다시 배포하고 container 환경, 배포 SHA, health와 기능 경로를 확인합니다.

### 검토한 대안

- WRITE와 USE 동시 활성화는 원인 분리와 rollback 판단이 어려워 선택하지 않았습니다.
- SSM 값만 바꾸고 재배포를 생략하는 방식은 실행 중인 container에 반영되지 않아 선택하지 않았습니다.

### 영향

단계마다 배포와 관찰 시간이 추가됩니다. 대신 저장과 검색 문제를 분리해 확인할 수 있고, `USE=false`를 유지한 채 사용자 응답 영향 없이 저장 경로를 검증할 수 있습니다.

### 검증

SSM은 값 원문을 기록하지 않고 이름, 타입, 버전과 기대 상태 판정만 남깁니다. 배포 workflow 성공, container의 두 플래그와 이미지 SHA, 내외부 health, 오류 log를 확인합니다. 실제 저장 성공은 인증된 FreeTalk 요청과 저장 데이터 또는 전용 관측 신호로 검증합니다.

### 다시 검토할 조건

저장 경로의 오류와 데이터 품질 검증이 완료되어 `USE=true` 승인을 요청할 때, 또는 플래그 전달 방식과 rollout 정책이 바뀔 때 다시 검토합니다.

## ADR-003. 실행 이미지 보존과 배포 중 학습 복구 경계

### 상태

Accepted. [배포 중 학습 보존](https://github.com/Aragornnnnnn/landit-iac/blob/6e85e5f70b61919fb89fc777c10699eb9549a9a5/docs/deployment-safety.md)과 현재 Terraform·workflow를 기준으로 기록합니다.

### 배경과 결정

인프라 변경에 mutable image tag의 새 코드가 섞이면 변경 영향과 롤백 대상을 구분하기 어렵습니다. plan은 실행 중인 API·AI digest와 deployment 기준을 캡처하고 apply 직전에 다시 비교합니다. 변경됐으면 새 plan을 검토합니다. task definition은 `skip_destroy=true`로 이전 revision을 보존합니다.

### 대안과 영향

`latest` task의 강제 재배포는 운영 코드 배포 방식으로 사용하지 않습니다. digest 고정은 이미지 혼입을 줄이지만 검사와 apply 사이를 원자적으로 잠그지 않으므로 해당 구간 코드 배포를 멈춰야 합니다. rollback revision의 ECR 이미지와 BE·AI 데이터·인증 호환성도 유지해야 합니다.

### 검증과 재검토 조건

실행 revision·digest, saved plan, 종료 유예와 ALB drain을 확인합니다. 진행 중 학습·피드백의 재시작 복구는 BE DB와 실제 요청으로 별도 검증합니다. 동시 배포 제어 방식이나 저장·인증 계약이 바뀌면 재검토합니다. [운영 절차](Terraform-Operations#배포-중-이미지와-학습-보존)를 따릅니다.

## ADR-004. 일회성 알림 예약과 SES 발신 인프라

### 상태

Accepted. LAN-462 예약 계약과 [LAN-505 승인·적용 기록](https://github.com/Aragornnnnnn/landit-iac/blob/6e85e5f70b61919fb89fc777c10699eb9549a9a5/docs/tasks/LAN-505/plan.md)을 기준으로 합니다.

### 배경과 결정

관리자 예약과 체험 알림은 기존 Backend API·Push Queue를 사용합니다. 환경별 admin-push 그룹의 `admin-push-*`와 `notification-job-*` 권한을 구분하고 기존 DLQ에 Scheduler 전달 실패도 보관합니다. 개별 예약과 발송 채널 ON/OFF는 BE가 관리합니다.

SES `landit.im` identity는 개발 root 한 곳에서 소유하고 환경별 configuration set·최소 발송 권한을 사용합니다. 운영도 같은 identity를 참조하며 중복 생성하지 않습니다.

### 대안과 영향

알림 전용 서버·Queue를 추가하거나 환경별로 같은 발신 identity를 중복 생성하지 않는 구조입니다. 기존 DLQ 재사용으로 Consumer·Scheduler 실패를 구분해야 하며 일괄 redrive는 사용하지 않습니다. 개발 root의 identity 변경은 운영 발송에 영향을 줄 수 있습니다.

### 검증과 재검토 조건

그룹·예약 prefix·PassRole·DLQ 연결, SES identity·configuration set·실행 API 설정을 확인합니다. BE 배포·마이그레이션·채널 제어와 실제 Push·이메일 수신은 별도 검증합니다. identity 소유 root 이전, 실패 경로 분리 또는 개별 메일 전달 이벤트 처리가 필요할 때 재검토합니다.

## ADR 작성 기준

새 ADR 제목은 `ADR-NNN. 제목` 형식을 사용하고 다음 항목을 포함합니다.

| 항목 | 기록할 내용 |
| --- | --- |
| 상태 | Accepted, Review 또는 Superseded |
| 배경 | 현재 문제와 결정이 필요한 범위 |
| 결정 | 선택한 방식과 책임 경계 |
| 검토한 대안 | 선택하지 않은 방식과 이유 |
| 영향 | 운영, 보안, 비용과 복구에 미치는 영향 |
| 검증 | 결정이 코드와 운영에서 지켜지는지 확인하는 방법 |
| 다시 검토할 조건 | 결정을 바꿔야 하는 구체적인 신호 |

## 기록 위치

- 아키텍처 수준 결정은 이 Wiki에서 관리합니다.
- Terraform resource와 workflow 변경 이유는 Pull Request에 남깁니다.
- 작업 계획·발견 사항·검증 결과는 `docs/tasks/{ISSUE_NUMBER}/plan.md` 또는 `design.md`에 기록합니다. 기존 `context-notes.md`와 `checklist.md`는 과거 기록으로만 유지합니다.
- incident의 사실, 조치, 복구와 후속 작업은 [Incident Response Runbook](Incident-Response-Runbook)의 형식을 사용합니다.

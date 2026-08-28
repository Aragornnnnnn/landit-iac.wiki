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
| Terraform state | Accepted | bootstrap, shared, develop, production을 별도 state로 관리 | 소유권과 변경 범위를 분리하기 위함 |
| Application platform | Accepted | develop과 production이 `modules/app-platform`을 공유 | 구조는 맞추고 환경별 state와 값을 분리하기 위함 |
| Runtime secret | Accepted | SSM 값은 Terraform 밖에서 관리하고 runtime mapping은 이름만 참조 | secret이 Terraform state에 남는 범위를 줄이기 위함 |
| Terraform Actions 인증과 plan 전달 | Accepted | target·phase별 OIDC role과 private S3 saved plan, SHA-256 검증 사용 | public 저장소에서 장기 credential과 평문 plan artifact 노출을 피하기 위함 |
| 장기기억 활성화 | Accepted | WRITE와 USE를 분리해 단계적으로 활성화 | 저장 오류와 검색 품질을 관찰한 뒤 사용자 응답 경로에 반영하기 위함 |
| DNS | Accepted | Vercel이 record를 관리하고 Terraform은 ALB와 endpoint를 제공 | 현재 DNS 소유 경계를 유지하기 위함 |
| 공통 콘텐츠 | Accepted | private S3와 CloudFront OAC를 shared root가 소유 | public S3 없이 환경 공통 이미지를 제공하기 위함 |
| 애플리케이션 지표 | Accepted | BE·AI가 OTLP로 Grafana Cloud에 직접 전송 | 애플리케이션 route와 runtime 지표를 환경 label로 조회하기 위함 |
| 애플리케이션 로그 | Accepted | CloudWatch Logs에서 Firehose를 거쳐 Grafana Loki로 전송 | AWS 원본 로그를 유지하면서 통합 검색하기 위함 |
| production 장애 알림 | Accepted | Grafana와 Sentry를 서로 다른 Discord 경로로 전달 | 지표 기반 장애와 exception issue를 구분하기 위함 |
| Push Consumer | Accepted | 별도 worker 없이 Backend API service가 Push Queue를 소비 | 현재 처리 책임과 배포 단위를 늘리지 않기 위함 |

## 재검토할 결정

| 항목 | 현재 상태 | 다시 결정할 조건 |
| --- | --- | --- |
| WAF action | production 규칙은 Count | 정상 트래픽과 공유 NAT 영향을 관찰하고 차단 예외와 승인을 정한 뒤 |
| Sentry relay 실패 보관 | 비동기 재시도 뒤 실패 destination과 DLQ 없음 | 알림 유실 추적과 재처리가 운영 요구가 된 뒤 |
| Grafana CloudWatch integration | 조직 정책 제약으로 사용하지 않음 | `tag:GetResources` 제약이 해소된 뒤 |
| Push Scheduler | dev·prod 모두 `DISABLED` | Backend Consumer의 dev E2E와 별도 enable plan 승인이 끝난 뒤 |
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

후속 Terraform 변경이 새 mutation을 요구하면 먼저 bootstrap policy를 검토하고 확장해야 합니다. 현재 environment에는 required reviewer가 없으므로 `main` 제한과 production 확인 문자열 외의 사람 승인 강제는 운영 절차에 의존합니다.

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
- 일회성 실행 결과는 `context-notes.md`에 기록합니다.
- incident의 사실, 조치, 복구와 후속 작업은 [Incident Response Runbook](Incident-Response-Runbook)의 형식을 사용합니다.

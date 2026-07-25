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
| Runtime secret | Accepted | SSM 값은 Terraform 밖에서 관리하고 task definition은 이름만 참조 | secret이 Terraform state에 남는 범위를 줄이기 위함 |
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

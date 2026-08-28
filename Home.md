# Landit IaC Wiki

Landit IaC는 develop·production 애플리케이션 플랫폼, 공통 콘텐츠 제공 경로, runtime 설정 이름과 관측 인프라를 관리합니다. 이 Wiki는 구조를 이해하고 변경을 검토하거나 production 장애를 대응할 때 사용합니다.

## 이 저장소가 맡는 일

- Terraform state backend와 환경별 state root를 관리합니다.
- develop의 단일 EC2 애플리케이션 플랫폼과 production의 VPC, ALB, ECS Fargate, ECR, SQS와 application S3를 관리합니다.
- Terraform Actions 전용 OIDC 역할과 private saved-plan 저장소를 별도 bootstrap root에서 관리합니다.
- 공통 콘텐츠를 private S3와 CloudFront OAC로 제공합니다.
- Sentry, Grafana Cloud, CloudWatch Logs, ALB access log와 WAF Count 경로를 관리합니다.
- Push Queue·DLQ, EventBridge Scheduler와 상태 확인용 CloudWatch Alarm을 관리합니다.

애플리케이션 코드와 배포 workflow는 [Landit Backend](https://github.com/Aragornnnnnn/landit-be)와 [Landit AI](https://github.com/Aragornnnnnn/landit-ai)가 각각 관리합니다. DNS record와 SSM 실제 값도 Terraform 관리 범위 밖입니다.

## 현재 문서 기준

| 구분 | 기준 |
| --- | --- |
| 소스 | `origin/main`의 `56ec36a` |
| 검증 날짜 | `2026-08-28` |
| AWS region | `ap-northeast-2` |
| Terraform workflow | 수동 `workflow_dispatch` |
| 일반 workflow target | `shared`, `develop`, `production` |

문서 기준 커밋은 Wiki가 확인한 코드 시점입니다. 실제 운영 상태가 필요하면 배포 SHA, ECS deployment, target health, AWS API와 원본 관측 신호를 따로 확인합니다.

## 환경과 관리 경계

| Root | 역할 | State key |
| --- | --- | --- |
| `bootstrap/state-backend` | Terraform state bucket 관리자 작업 | `bootstrap/state-backend/terraform.tfstate` |
| `environments/shared` | 공통 콘텐츠 S3와 CloudFront | `shared/landit-iac/terraform.tfstate` |
| `environments/dev` | develop 애플리케이션 플랫폼 | `dev/landit-iac/terraform.tfstate` |
| `environments/prod` | production 애플리케이션 플랫폼과 장애 알림 중계 | `prod/landit-iac/terraform.tfstate` |

develop과 production은 `modules/app-platform`을 함께 사용하지만 state와 AWS 리소스는 분리합니다. develop 애플리케이션은 단일 EC2에서 실행하고 production은 ECS Fargate를 사용합니다. production에는 ALB access log, WAF Count와 Sentry Discord relay가 추가됩니다.

## 처음 합류했다면

1. [Getting Started](Getting-Started)에서 AWS 인증과 첫 read-only 확인을 진행합니다.
2. [Infrastructure Architecture](Infrastructure-Architecture)에서 요청, 비동기 작업, 설정과 관측 경로를 확인합니다.
3. [Architecture Decisions](Architecture-Decisions)에서 현재 결정과 재검토 조건을 읽습니다.
4. [Terraform Operations](Terraform-Operations)에서 plan과 승인 절차를 확인합니다.

## 운영 중이라면

| 작업 | 문서 |
| --- | --- |
| Terraform plan과 apply 검토 | [Terraform Operations](Terraform-Operations) |
| SSM parameter와 ECS 반영 | [Secrets and Configuration](Secrets-and-Configuration) |
| Sentry, Grafana와 Discord 알림 | [Observability and Alerting](Observability) |
| Push Queue, DLQ와 Scheduler | [Push Notifications](Push-Notifications) |
| 공통 콘텐츠 게시와 교체 | [Content Delivery](Content-Delivery) |

정상 변경 절차와 장애 대응 절차를 섞지 않습니다. 계획된 변경은 해당 운영 문서를 따르고, 장애가 진행 중이면 먼저 [Incident Response Runbook](Incident-Response-Runbook)을 엽니다.

## 장애 대응 중이라면

1. [Incident Response Runbook](Incident-Response-Runbook)에서 영향 확인, 기록과 승인 경계를 확인합니다.
2. [Observability and Alerting](Observability)에서 알림의 의미와 원본 신호 위치를 찾습니다.
3. [Troubleshooting](Troubleshooting)의 빠른 분류표에서 증상별 조사 순서로 이동합니다.
4. 복구 뒤 Runbook의 종료 조건과 후속 조치를 확인합니다.

알림 이름이나 상위 오류 코드만으로 원인을 단정하지 않습니다. 같은 시각의 BE, AI, ECS, ALB, Sentry와 Grafana 증거를 연결합니다.

## 문서와 코드가 다를 때

- Terraform resource와 workflow 입력은 최신 `origin/main`의 코드를 우선합니다.
- runtime parameter 이름과 타입은 `docs/ssm-parameters.md`를 우선합니다.
- 관측성과 알림 계약은 `docs/observability.md`, `grafana/`와 계약 검사 script를 확인합니다.
- Push 인프라 계약은 `docs/push-notifications.md`와 `modules/app-platform/push-notifications.tf`를 확인합니다.
- 적용 여부는 코드 존재만으로 판단하지 않습니다. Terraform state, AWS API와 실제 endpoint를 read-only로 확인합니다.
- 확인하지 못한 상태는 현재 동작처럼 고치지 말고 확인이 필요한 항목으로 남깁니다.

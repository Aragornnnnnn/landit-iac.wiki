# Landit IaC Wiki

## 한 줄 설명

Landit IaC는 Terraform backend, runtime 설정, ECS Fargate application platform, 공통 콘텐츠 제공 구조를 관리하는 저장소입니다. 이 Wiki는 신규 합류자와 인프라 운영자가 구조를 이해하고 안전하게 변경을 검토할 수 있도록 작성했습니다.

## 현재 기준

| 항목 | 기준 |
| --- | --- |
| 기준 branch | `main` |
| 기준 commit | `16223d3` |
| 기본 AWS region | `ap-northeast-2` |
| Terraform workflow | 수동 `workflow_dispatch` |
| 일반 workflow target | `shared`, `develop`, `production` |

기준 commit은 이 Wiki가 확인한 코드 시점입니다. Terraform, workflow, 운영 문서가 변경되면 최신 `origin/main`을 기준으로 Wiki도 함께 갱신합니다.

## 관리 범위

- Terraform state backend와 환경별 state root.
- develop과 production의 ECS Fargate, ALB, ECR, SQS, application S3 기반 platform.
- `/landit/develop`, `/landit/prod` 경로의 runtime 설정 이름과 ECS 주입 규칙.
- 공통 콘텐츠 이미지의 private S3와 CloudFront OAC 조회 구조.
- Sentry, Grafana Cloud OTLP metrics, CloudWatch Logs와 Grafana Loki 연동.

실제 리소스 상태는 Terraform 코드만으로 단정하지 않습니다. 운영 상태가 필요하면 Terraform state, AWS API, ECS deployment, target health 같은 읽기 전용 근거로 확인합니다.

## 환경과 Terraform root

| 경로 | 역할 | state key |
| --- | --- | --- |
| `bootstrap/state-backend` | Terraform state bucket을 관리하는 관리자 root | `bootstrap/state-backend/terraform.tfstate` |
| `environments/shared` | 공통 콘텐츠 S3와 CloudFront root | `shared/landit-iac/terraform.tfstate` |
| `environments/dev` | develop application platform root | `dev/landit-iac/terraform.tfstate` |
| `environments/prod` | production application platform root | `prod/landit-iac/terraform.tfstate` |

`bootstrap`은 일반 application 변경에 사용하지 않습니다. `shared`, `develop`, `production`은 GitHub Actions Terraform workflow에서 선택할 수 있습니다.

## 문서 안내

| 목적 | 문서 | 확인할 내용 |
| --- | --- | --- |
| 처음 시작하기 | [Getting Started](Getting-Started) | 도구, AWS 인증, 첫 validate와 plan |
| 인프라 이해하기 | [Infrastructure Architecture](Infrastructure-Architecture) | Terraform root, ECS, SQS, S3, CloudFront 관계 |
| 설계 결정 확인하기 | [Architecture Decisions](Architecture-Decisions) | 확정된 결정, 보류 항목, ADR 형식 |
| Terraform 변경하기 | [Terraform Operations](Terraform-Operations) | 로컬 plan, GitHub Actions, 승인 조건 |
| runtime 값 관리하기 | [Secrets and Configuration](Secrets-and-Configuration) | SSM, ECS secret 주입, 재배포 |
| 관측성 확인하기 | [Observability](Observability) | Sentry, metrics, logs, Grafana |
| 콘텐츠 교체하기 | [Content Delivery](Content-Delivery) | 공통 이미지 key, CloudFront cache, 교체 절차 |
| 장애 확인하기 | [Troubleshooting](Troubleshooting) | 초기화, ECS, SSM, Grafana 점검 순서 |

## 기준 소스

- `README.md`는 저장소의 빠른 소개와 문서 링크를 제공합니다.
- `docs/developer-guide.md`는 Terraform 실행과 Git 작업 흐름을 정의합니다.
- `docs/ssm-parameters.md`는 runtime parameter 이름, 타입, ECS 반영 규칙을 정의합니다.
- `docs/observability.md`와 `docs/content-storage.md`는 운영 절차의 기준 문서입니다.
- Terraform root, module, workflow는 실제 동작 기준입니다.

## 갱신 원칙

- 코드와 Wiki가 다르면 최신 `origin/main`의 Terraform과 workflow를 우선합니다.
- secret 값, token, access key, DB credential, 내부 IP는 Wiki에 기록하지 않습니다.
- 아직 적용하지 않았거나 확인하지 않은 내용은 현재 운영 상태처럼 쓰지 않습니다.
- 아키텍처 수준 결정은 [Architecture Decisions](Architecture-Decisions)에 남기고, 코드 수준 변경과 검증 결과는 Pull Request에 남깁니다.

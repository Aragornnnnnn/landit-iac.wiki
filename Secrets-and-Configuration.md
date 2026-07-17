# Secrets and Configuration

Landit runtime 값은 `/landit/develop`, `/landit/prod` 아래 AWS Systems Manager Parameter Store에서 관리합니다. Terraform은 parameter 값이 아니라 ECS task definition의 주입 경로를 관리합니다.

## 기본 원칙

- secret 값은 Wiki, Terraform code, Terraform state, Git history, shell history, CI log에 남기지 않습니다.
- `SecureString`은 secret 값에, `String`은 공개 가능한 설정값에 사용합니다.
- SSM에 parameter를 만들었다고 ECS container에 자동 반영되지는 않습니다.
- parameter 값만 변경해도 실행 중인 task에는 자동 반영되지 않습니다.

## SSM 경로

| 환경 | path |
| --- | --- |
| develop | `/landit/develop` |
| production | `/landit/prod` |

같은 parameter 이름을 두 path에 유지합니다. application은 환경에 따라 해당 path의 값을 받습니다.

## Parameter 분류

| 그룹 | 예시 parameter | 타입 | 소비 서비스 |
| --- | --- | --- |
| DB | `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | `SecureString` | API, worker |
| API 인증과 CORS | `LANDIT_CORS_ALLOWED_ORIGINS`, `LANDIT_AUTH_TOKEN_SECRET`, `LANDIT_AUTH_OIDC_*_AUDIENCES` | `String`, `SecureString` | API |
| API와 AI 통신 | `LANDIT_AI_CLIENT_MODE`, `LANDIT_AI_BASE_URL` | `String` | API |
| AI provider | `LLM_PROVIDER`, `OPENROUTER_BASE_URL`, `OPENROUTER_MODEL`, `OPENROUTER_API_KEY` | `String`, `SecureString` | worker |
| 메시지 피드백 | `MESSAGE_FEEDBACK_MODEL`, `MESSAGE_FEEDBACK_REVIEW_ENABLED` | `String` | worker |
| 오류 추적 | `LANDIT_BE_SENTRY_DSN`, `LANDIT_AI_SENTRY_DSN` | `SecureString` | API, worker |
| 관측성 | `LANDIT_GRAFANA_CLOUD_OTLP_HEADERS` | `SecureString` | API, worker |

전체 이름, 타입, 용도는 저장소의 `docs/ssm-parameters.md`를 기준으로 확인합니다. Wiki 표는 값을 포함하지 않습니다.

## SSM에서 Container까지

```mermaid
flowchart LR
    Parameter[SSM Parameter] --> Registry[Parameter Registry 문서]
    Registry --> TaskDefinition[Terraform task definition secrets]
    TaskDefinition --> Plan[Terraform plan]
    Plan --> Deployment[ECS 새 deployment]
    Deployment --> Verification[Task definition과 실제 사용 경로 검증]
```

API task는 DB, CORS, auth, AI client, backend Sentry 값을 주입합니다. worker task는 DB, LLM provider, 메시지 피드백, AI Sentry 값을 주입합니다. 두 task는 필요할 때 Grafana OTLP 인증 header를 `OTEL_EXPORTER_OTLP_HEADERS`로 받습니다.

## 새 Parameter 추가

1. develop과 production path에 같은 이름의 parameter를 만듭니다.
2. `docs/ssm-parameters.md`에 이름, type, 용도를 기록합니다.
3. application이 environment variable로 읽는다면 `modules/app-platform/main.tf`의 해당 container `secrets`에 mapping을 추가합니다.
4. `terraform fmt -recursive`, `validate`, `plan`으로 task definition 변경 범위를 확인합니다.
5. 사용자 승인 뒤 apply하여 새 task definition revision과 ECS deployment를 만듭니다.
6. `aws ecs describe-task-definition`에서 parameter 이름이 `secrets`에 들어갔는지 확인합니다.
7. health check, preflight, smoke test처럼 실제 사용 경로를 검증합니다.

## 기존 값 변경

기존 parameter 값만 바꾸어도 running task는 이전 값을 유지합니다. ECS secret은 container 시작 시점에 주입되므로 새 deployment가 필요합니다.

1. value를 안전한 경로로 갱신합니다.
2. value 대신 parameter 이름, type, version만 확인합니다.
3. ECS service를 새 deployment로 갱신합니다.
4. 새 task definition, service rollout, 실제 사용 경로를 확인합니다.
5. 오류가 없을 때 이전 credential 또는 token을 폐기합니다.

## 안전한 검증

parameter 값 없이 이름, type, version만 확인합니다.

```bash
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws ssm get-parameters-by-path \
  --path /landit \
  --recursive \
  --query 'Parameters[].{Name:Name,Type:Type,Version:Version}' \
  --output table
```

ECS 주입 여부는 task definition의 `secrets` 이름만 확인합니다. `--with-decryption` 출력, secret value가 포함된 environment dump, token이 들어간 screenshot은 공유하지 않습니다.

## 금지 사항

- Terraform variable, `tfvars`, state에 secret value를 넣지 않습니다.
- Wiki나 issue에 token, DSN, DB URL의 credential 부분을 붙이지 않습니다.
- parameter 생성만 하고 task definition mapping을 생략하지 않습니다.
- value 변경 뒤 새 deployment 없이 반영됐다고 판단하지 않습니다.

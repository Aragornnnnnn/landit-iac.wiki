# Secrets and Configuration

Landit runtime 설정은 `/landit/develop`과 `/landit/prod` 아래의 SSM Parameter Store에서 관리합니다. Terraform은 parameter 값이 아니라 이름과 ECS 주입 경로를 관리합니다.

## 기본 원칙

- actual value와 rotation은 Terraform 밖에서 관리합니다.
- secret은 `SecureString`, 비밀이 아닌 설정은 `String`을 사용합니다.
- Wiki, issue, shell history, CI log와 Terraform state에 secret 값을 남기지 않습니다.
- 값 변경 뒤에는 새 ECS task가 시작돼야 container에 반영됩니다.
- 적용 여부는 parameter 존재, task definition mapping, deployment와 실제 사용 경로로 확인합니다.

## SSM 경로

| 환경 | Path |
| --- | --- |
| develop | `/landit/develop` |
| production | `/landit/prod` |

registry의 `{environment}`에는 `develop` 또는 `prod`만 사용합니다.

## Parameter 분류

### Backend

| 이름 | Type | 용도 |
| --- | --- | --- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | `SecureString` | JDBC 연결 |
| `LANDIT_CORS_ALLOWED_ORIGINS` | `String` | CORS origin 목록 |
| `LANDIT_AUTH_TOKEN_SECRET` | `SecureString` | 자체 token signing |
| `LANDIT_AUTH_TOKEN_ACCESS_EXPIRES_IN_SECONDS` | `String` | access token 만료시간 |
| `LANDIT_AUTH_TOKEN_REFRESH_EXPIRES_IN_SECONDS` | `String` | refresh token 만료시간 |
| `LANDIT_AUTH_OIDC_*_AUDIENCES` | `String` | provider별 OIDC audience 목록 |
| `LANDIT_AI_CLIENT_MODE`, `LANDIT_AI_BASE_URL` | `String` | Backend에서 AI Server로 연결 |
| `LANDIT_BE_SENTRY_DSN` | `SecureString` | Backend Sentry |

### AI Server

| 이름 | Type | 용도 |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | `SecureString` | AI provider 인증 |
| `LLM_PROVIDER`, `OPENROUTER_BASE_URL`, `OPENROUTER_MODEL` | `String` | provider와 기본 model |
| `MESSAGE_FEEDBACK_MODEL` | `String` | 메시지 피드백 전용 model |
| `MESSAGE_FEEDBACK_REVIEW_ENABLED` | `String` | 피드백 문구 검수 사용 여부 |
| `LANDIT_AI_SENTRY_DSN` | `SecureString` | AI Sentry |

### 공통 관측성과 relay

| 이름 | Type | 용도 |
| --- | --- | --- |
| `LANDIT_GRAFANA_CLOUD_OTLP_HEADERS` | `SecureString` | BE·AI OTLP 인증 header |
| `LANDIT_SENTRY_RELAY_AUTH_TOKEN` | `SecureString` | production Sentry App signing secret |
| `LANDIT_SENTRY_DISCORD_WEBHOOK_URL` | `SecureString` | production Sentry Discord webhook |

Sentry relay 두 parameter는 production에만 있습니다. 전체 이름과 최신 분류는 source 저장소의 `docs/ssm-parameters.md`를 기준으로 확인합니다.

## SSM에서 Container까지

```mermaid
flowchart LR
    Value["Approved SSM value"] --> Parameter["String or SecureString"]
    Registry["docs/ssm-parameters.md"] --> Mapping["Task definition secrets mapping"]
    Parameter --> Mapping
    Mapping --> Plan["Terraform plan"]
    Plan --> Deployment["Approved apply and new deployment"]
    Deployment --> Container["New container"]
    Container --> Verification["Endpoint or smoke test"]
```

SSM parameter를 생성해도 task definition에 같은 이름을 연결하지 않으면 container에 들어가지 않습니다. 기존 값만 바꾼 경우도 실행 중인 task는 자동으로 다시 읽지 않습니다.

## 새 Parameter 추가

1. 애플리케이션이 읽는 환경변수 이름과 타입을 확정합니다.
2. develop과 production에 필요한 parameter를 Terraform 밖에서 작성합니다.
3. `docs/ssm-parameters.md` registry에 이름, 타입과 소비 서비스를 기록합니다.
4. API나 worker task definition의 `secrets` mapping에 같은 이름을 추가합니다.
5. develop과 production plan에서 task definition과 ECS service 외의 변경이 없는지 확인합니다.
6. 사용자 승인 뒤 apply합니다.
7. 새 task definition, PRIMARY deployment와 실제 endpoint를 확인합니다.

## 기존 값 변경

값 변경은 secret이 포함되지 않는 승인된 경로에서 수행합니다. 변경 뒤에는 다음 순서를 확인합니다.

1. parameter name, type과 version이 예상대로 바뀌었습니다.
2. task definition에 해당 parameter 이름이 연결돼 있습니다.
3. 새 ECS task가 시작됐습니다.
4. health, CORS preflight, AI 연결 또는 해당 기능 smoke test가 성공합니다.

값을 조회해 비교하지 않습니다. version과 실제 사용 결과로 반영 여부를 확인합니다.

## 안전한 검증

값 없이 이름, 타입과 version을 조회합니다.

```bash
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws ssm get-parameters-by-path \
  --path /landit \
  --recursive \
  --query 'Parameters[].{Name:Name,Type:Type,Version:Version}' \
  --output table
```

task definition에서는 환경변수 값이 아니라 `secrets[].name`과 `valueFrom`의 parameter 경로만 확인합니다. terminal이나 PR에 full task definition을 그대로 붙이지 않습니다.

## 금지 사항

- secret 값을 Terraform variable, tfvars와 output에 넣지 않습니다.
- `SecureString` 값을 복호화해 공용 terminal 기록에 출력하지 않습니다.
- credential을 임시 Markdown, plan 파일과 issue에 저장하지 않습니다.
- production 값을 develop에 복사해 테스트하지 않습니다.
- SSM 값만 바꾸고 새 deployment와 실제 사용 경로 검증을 생략하지 않습니다.

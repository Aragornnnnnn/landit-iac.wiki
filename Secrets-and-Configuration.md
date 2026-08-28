# Secrets and Configuration

Landit runtime 설정은 `/landit/develop`과 `/landit/prod` 아래의 SSM Parameter Store에서 관리합니다. Terraform은 parameter 값이 아니라 이름과 ECS 주입 경로를 관리합니다.

## 기본 원칙

- actual value와 rotation은 Terraform 밖에서 관리합니다.
- secret은 `SecureString`, 비밀이 아닌 설정은 `String`을 사용합니다.
- Wiki, issue, shell history, CI log와 Terraform state에 secret 값을 남기지 않습니다.
- 값 변경 뒤에는 develop EC2 서비스 또는 production ECS task를 새로 배포해야 container에 반영됩니다.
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
| `LANDIT_MEMORY_WRITE_ENABLED` | `String` | 장기기억 저장 기능 사용 여부 |
| `LANDIT_MEMORY_USE_ENABLED` | `String` | 프리톡 장기기억 검색 기능 사용 여부 |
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
    Registry["docs/ssm-parameters.md"] --> Mapping["Runtime environment mapping"]
    Parameter --> Mapping
    Mapping --> Plan["Terraform plan"]
    Plan --> Deployment["Approved apply and new deployment"]
    Deployment --> Container["New container"]
    Container --> Verification["Endpoint or smoke test"]
```

SSM parameter를 생성해도 develop EC2 배포 문서나 production task definition에 같은 이름을 연결하지 않으면 container에 들어가지 않습니다. 기존 값만 바꾼 경우도 실행 중인 container는 자동으로 다시 읽지 않습니다.

## 장기기억 단계적 활성화

장기기억은 저장과 검색을 분리해 `모두 false → WRITE=true, USE=false → 모두 true` 순서로 활성화합니다. 각 단계에서 SSM 변경만으로 끝내지 않고 Backend 재배포와 런타임 검증을 수행합니다.

2026-08-28 검증 상태입니다. 값 원문은 기록하지 않고 기대 상태와의 일치 여부, 타입과 버전만 확인했습니다.

| 환경 | WRITE | USE | 런타임 상태 |
| --- | --- | --- | --- |
| develop | 활성, `String` version 2 | 비활성, `String` version 1 | Backend develop 배포와 container 검증 완료 |
| production | 비활성, `String` version 1 | 비활성, `String` version 1 | 활성화와 새 ECS deployment 전 |

develop은 Backend workflow [33148438209](https://github.com/Aragornnnnnn/landit-be/actions/runs/33148438209)로 `develop` SHA `bc27ac5e8d54f25c4f1a462b79886cfa277ad2fe`를 다시 배포했습니다. EC2 container에서 배포 SHA 일치, `WRITE=true`, `USE=false`, loopback health를 확인했고 외부 health는 HTTP 200, 배포 직후 API `ERROR` log는 0건이었습니다.

이 증거는 설정 반영과 정상 기동을 확인한 결과입니다. 실제 장기기억 저장 성공은 인증된 FreeTalk 요청과 저장 데이터 또는 전용 관측 신호로 별도 검증해야 합니다. 이 검증 전에는 production 활성화나 `USE=true`로 진행하지 않습니다.

## 새 Parameter 추가

1. 애플리케이션이 읽는 환경변수 이름과 타입을 확정합니다.
2. develop과 production에 필요한 parameter를 Terraform 밖에서 작성합니다.
3. `docs/ssm-parameters.md` registry에 이름, 타입과 소비 서비스를 기록합니다.
4. develop EC2 runtime env 또는 production API·worker task definition의 `secrets` mapping에 같은 이름을 추가합니다.
5. develop과 production plan에서 요청한 runtime mapping과 배포 리소스 외의 변경이 없는지 확인합니다.
6. 사용자 승인 뒤 apply합니다.
7. 새 develop container 또는 production task definition과 PRIMARY deployment, 실제 endpoint를 확인합니다.

## 기존 값 변경

값 변경은 secret이 포함되지 않는 승인된 경로에서 수행합니다. 변경 뒤에는 다음 순서를 확인합니다.

1. parameter name, type과 version이 예상대로 바뀌었습니다.
2. develop EC2 배포 문서 또는 production task definition에 해당 parameter 이름이 연결돼 있습니다.
3. 새 develop container 또는 production ECS task가 시작됐습니다.
4. health, CORS preflight, AI 연결 또는 해당 기능 smoke test가 성공합니다.

값 원문을 출력하지 않고 기대값과의 일치 여부만 판정합니다. type, version과 실제 사용 결과를 함께 확인합니다.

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

runtime 설정에서는 환경변수 값이 아니라 변수 이름과 parameter 경로만 확인합니다. terminal이나 PR에 전체 container 환경변수 또는 task definition을 그대로 붙이지 않습니다.

## 금지 사항

- secret 값을 Terraform variable, tfvars와 output에 넣지 않습니다.
- `SecureString` 값을 복호화해 공용 terminal 기록에 출력하지 않습니다.
- credential을 임시 Markdown, plan 파일과 issue에 저장하지 않습니다.
- production 값을 develop에 복사해 테스트하지 않습니다.
- SSM 값만 바꾸고 새 deployment와 실제 사용 경로 검증을 생략하지 않습니다.

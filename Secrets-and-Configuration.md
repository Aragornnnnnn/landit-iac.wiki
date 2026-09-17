# Secrets and Configuration

Landit runtime 설정은 `/landit/develop`과 `/landit/prod` 아래의 SSM Parameter Store에서 관리합니다. Terraform은 parameter 값이 아니라 이름과 개발 EC2·운영 ECS 주입 경로를 관리합니다.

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
| `LANDIT_PUSH_AUDIENCE_DB_URL`, `LANDIT_PUSH_AUDIENCE_DB_USERNAME`, `LANDIT_PUSH_AUDIENCE_DB_PASSWORD` | `SecureString` | 관리자 Push 대상 SQL용 별도 읽기 DB 계정 |
| `LANDIT_CORS_ALLOWED_ORIGINS` | `String` | CORS origin 목록 |
| `LANDIT_AUTH_TOKEN_SECRET` | `SecureString` | 자체 token signing |
| `LANDIT_AUTH_TOKEN_ACCESS_EXPIRES_IN_SECONDS` | `String` | access token 만료시간 |
| `LANDIT_AUTH_TOKEN_REFRESH_EXPIRES_IN_SECONDS` | `String` | refresh token 만료시간 |
| `LANDIT_AUTH_OIDC_*_AUDIENCES` | `String` | provider별 OIDC audience 목록 |
| `LANDIT_AI_CLIENT_MODE`, `LANDIT_AI_BASE_URL` | `String` | Backend에서 AI Server로 연결 |
| `LANDIT_AI_INTERNAL_TOKEN` | `SecureString` | BE가 보내고 AI가 검증하는 내부 호출 토큰, 단계적 주입 |
| `LANDIT_MEMORY_WRITE_ENABLED` | `String` | 장기기억 저장 기능 사용 여부 |
| `LANDIT_MEMORY_USE_ENABLED` | `String` | 프리톡 장기기억 검색 기능 사용 여부 |
| `LANDIT_REVENUECAT_WEBHOOK_AUTHORIZATION` | `SecureString` | RevenueCat 웹훅 Authorization 검증 |
| `LANDIT_SUBSCRIPTION_LAUNCHED_AT` | `String` | 개발 API만 주입하는 결제 도입 시각 |
| `LANDIT_FREE_TALK_SPEAKING_TIME_LIMIT_MS` | `String` | 프리톡 일일 발화 한도 SSM 이름, 운영 container는 새 변수명 사용 |
| `LANDIT_FREE_TALK_DAILY_REQUEST_LIMIT`, `LANDIT_FREE_TALK_REQUESTS_PER_MINUTE_LIMIT` | `String` | 프리톡 일일·분당 요청 수 한도 |
| `LANDIT_TRIAL_REMINDER_ANNUAL_PRODUCT_IDS` | `String` | 체험 종료 알림 대상 연간 상품 ID 목록 |
| `LANDIT_BE_SENTRY_DSN` | `SecureString` | Backend Sentry |

### AI Server

| 이름 | Type | 용도 |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | `SecureString` | AI provider 인증 |
| `LLM_PROVIDER`, `OPENROUTER_BASE_URL`, `OPENROUTER_MODEL` | `String` | provider와 기본 model |
| `MESSAGE_FEEDBACK_MODEL` | `String` | 메시지 피드백 전용 model |
| `MESSAGE_FEEDBACK_REVIEW_ENABLED` | `String` | 피드백 문구 검수 사용 여부 |
| `LANDIT_AI_SENTRY_DSN` | `SecureString` | AI Sentry |
| `LANDIT_AI_INTERNAL_TOKEN` | `SecureString` | BE 호출 인증을 켠 단계에서 같은 환경의 토큰 주입 |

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

개발 API의 `LANDIT_AI_BASE_URL`은 SSM 값 대신 Compose 내부 `http://ai:8000`으로 고정합니다. 개발은 SSM 배포 문서가 runtime-env와 Compose 설정을 동기화한 뒤 container를 교체합니다. 단순 container 재시작은 배포 문서 변경을 반영하는 절차가 아닙니다.

## AI 호출 인증과 결제 설정

- `LANDIT_AI_INTERNAL_TOKEN`은 같은 환경의 BE와 AI가 공유합니다. 개발은 optional SSM parameter를 읽고 API → AI 순서로 배포합니다. 운영은 `ai_internal_token_enabled=true`로 BE에 먼저 주입한 뒤 `ai_internal_auth_enabled=true`로 AI에 주입합니다. 두 입력의 기본값은 `false`입니다.
- 토큰을 보내는 BE가 모두 교체됐는지 확인한 뒤 AI 인증을 켭니다. 인증을 지원하는 AI 코드에서 `/health`는 제외하고 `/api/v1` 요청을 검증합니다. 토큰 미주입은 보호 완료 상태가 아닙니다. 롤백할 BE도 이 계약을 지원해야 합니다.
- RevenueCat 인증값은 dev API env와 prod API secrets에 연결합니다. parameter 준비·mapping 적용·새 container 배포와 실제 웹훅 처리를 각각 확인합니다.
- 기준 코드에는 `/landit/prod/LANDIT_SUBSCRIPTION_LAUNCHED_AT` 주입이 없습니다. 운영에 SSM 값만 만들면 결제가 열린다고 판단하지 않습니다. 개발 도입 시각은 오프셋이 있는 ISO 8601 `String`으로 준비합니다.
- `LANDIT_REVENUECAT_APPLY_SANDBOX_EVENTS`는 SSM이 아닌 일반 환경변수입니다. 개발은 `true`, 운영은 Terraform 입력 `revenuecat_apply_sandbox_events`의 기본값 `true`를 사용합니다. 이 설정과 체험 알림 sandbox 제외 설정은 별개입니다.

## 프리톡 한도와 환경변수 이름

한도 값은 Terraform 밖에서 관리합니다. registry의 목표값은 KST 하루 발화 7,200,000ms(120분), 하루 생성 요청 1,000회, 고정 1분 구간 요청 20회입니다. 실제 적용값은 SSM과 실행 API를 따로 확인합니다.

| SSM 이름 | 개발 API 환경변수 | 운영 API 환경변수 |
| --- | --- | --- |
| `LANDIT_FREE_TALK_SPEAKING_TIME_LIMIT_MS` | 같은 이름 | `LANDIT_FREE_TALK_DAILY_SPEAKING_TIME_LIMIT_MS` |
| `LANDIT_FREE_TALK_DAILY_REQUEST_LIMIT` | 같은 이름 | 같은 이름 |
| `LANDIT_FREE_TALK_REQUESTS_PER_MINUTE_LIMIT` | 같은 이름 | 같은 이름 |

운영의 새 변수명은 이전 BE가 기존 1분 기본값을 유지하도록 한 호환 장치입니다. 120분·요청 수 제한 적용 여부는 LAN-478 호환 BE 배포까지 확인해야 하며 AI container에는 주입하지 않습니다.

관리자 Push의 읽기 DB 설정, Terraform이 직접 주입하는 Scheduler 그룹·Queue·DLQ·역할, SES 발신 설정과 체험 알림 채널 제어는 [Push and Email Notifications](Push-Notifications)를 확인합니다.

## 장기기억 단계적 활성화

장기기억은 저장과 검색을 분리해 `모두 false → WRITE=true, USE=false → 모두 true` 순서로 활성화합니다. 각 단계에서 SSM 변경만으로 끝내지 않고 Backend 재배포와 런타임 검증을 수행합니다.

아래는 2026-08-28의 과거 검증 기록이며 현재 설정이 아닙니다. 이번 소스 기준 갱신에서는 SSM 값과 실행 container를 다시 조회하지 않았습니다. 값 원문 대신 기대 상태와의 일치 여부, 타입과 버전만 기록합니다.

| 환경 | WRITE | USE | 런타임 상태 |
| --- | --- | --- | --- |
| develop | 활성, `String` version 2 | 비활성, `String` version 1 | Backend develop 배포와 container 검증 완료 |
| production | 비활성, `String` version 1 | 비활성, `String` version 1 | 활성화와 새 ECS deployment 전 |

develop은 Backend workflow [33148438209](https://github.com/Aragornnnnnn/landit-be/actions/runs/33148438209)로 `develop` SHA `bc27ac5e8d54f25c4f1a462b79886cfa277ad2fe`를 다시 배포했습니다. EC2 container에서 배포 SHA 일치, `WRITE=true`, `USE=false`, loopback health를 확인했고 외부 health는 HTTP 200, 배포 직후 API `ERROR` log는 0건이었습니다.

이 증거는 당시 설정 반영과 정상 기동을 확인한 결과입니다. 실제 저장 성공은 인증된 FreeTalk 요청과 저장 데이터 또는 전용 관측 신호로 별도 검증합니다. 운영 USE 변경은 현재 WRITE와 두 mapping, 배포 digest를 먼저 확인하고 API 재배포 뒤 기억 검색·응답을 검수합니다. USE를 꺼도 WRITE와 저장된 기억은 유지됩니다. 값 변경은 배포 실패나 이미지 롤백으로 자동 복구되지 않습니다.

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

기준 소스: [SSM registry](https://github.com/Aragornnnnnn/landit-iac/blob/6e85e5f70b61919fb89fc777c10699eb9549a9a5/docs/ssm-parameters.md), [개발 runtime env](https://github.com/Aragornnnnnn/landit-iac/blob/6e85e5f70b61919fb89fc777c10699eb9549a9a5/environments/dev/templates/ec2-runtime-env.sh.tftpl), [운영 mapping](https://github.com/Aragornnnnnn/landit-iac/blob/6e85e5f70b61919fb89fc777c10699eb9549a9a5/modules/app-platform/main.tf).

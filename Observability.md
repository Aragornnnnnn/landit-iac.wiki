# Observability

Landit은 Sentry로 애플리케이션 오류를 확인하고, Grafana Cloud에서 application metrics와 CloudWatch Logs를 함께 조회합니다.

## 데이터 흐름

```mermaid
flowchart LR
    API[BE API metrics] --> OTLP[Grafana Cloud OTLP]
    Worker[AI worker metrics] --> OTLP
    APILogs[BE API stdout] --> CW[CloudWatch Logs]
    WorkerLogs[AI worker stdout] --> CW
    CW --> Firehose[Amazon Data Firehose]
    Firehose --> Loki[Grafana Cloud Logs]
```

BE와 AI는 OTLP endpoint로 metrics를 직접 전송합니다. Logs는 CloudWatch Logs에서 Firehose를 거쳐 Grafana Cloud Logs로 전달합니다.

## Sentry

API와 worker는 서로 다른 Sentry DSN parameter를 사용합니다. ECS task definition은 두 parameter를 각 container의 `SENTRY_DSN`으로 주입합니다. DSN 값은 Wiki, Terraform state, 검증 출력에 기록하지 않습니다.

## 애플리케이션 메트릭

| 서비스 | 주요 확인 항목 |
| --- | --- |
| BE | HTTP 요청, JVM memory, JVM GC, thread |
| AI | HTTP 요청, process CPU·memory·thread, CPython GC |

공통 resource attribute에는 `service.namespace=landit`과 환경 이름을 사용합니다. service name은 `landit-be`, `landit-ai`입니다. trace와 log exporter는 `none`으로 제한하고 metrics만 OTLP로 전송합니다.

## 로그

환경별 API와 worker log group은 CloudWatch Logs에 남습니다. 환경별 Firehose delivery stream은 두 log group을 함께 Grafana Loki로 전달합니다. Firehose 전달 실패 데이터는 같은 환경의 application bucket `grafana-logs-failed/` prefix에 저장됩니다.

Loki에서 조회할 때는 `project`, `environment`, `aws_log_group` label을 사용합니다. 별도 level label이 없으므로 에러 로그는 `error`, `exception`, `traceback`, `critical`, `fatal` 본문 정규식으로 구분합니다.

## Grafana Dashboard

`Landit` folder에는 다음 dashboard가 있습니다.

| dashboard | 용도 |
| --- | --- |
| Landit Overview | BE·AI TPS, 5xx 오류율, 응답시간, 통합 로그 |
| Landit BE | BE endpoint, JVM, API 로그 |
| Landit AI | AI endpoint, process, CPython GC, worker 로그 |

세 dashboard는 `prod`와 `develop` 환경을 전환합니다. 기본 시간대는 한국 표준시이며, Dashboard JSON은 `grafana/dashboards/`에서 관리합니다.

## 인증과 Token

- OTLP 인증 header는 환경별 SSM `SecureString`에서 API와 worker에 주입합니다.
- Firehose Logs 인증값은 Terraform 밖의 Secrets Manager에 보관하고 Firehose가 실행 시점에 읽습니다.
- dashboard 동기화에는 권한이 제한된 Grafana service account token을 환경변수로만 전달합니다.
- token은 작업이 끝난 뒤 즉시 폐기합니다. token value, Authorization header, secret ARN은 Wiki에 기록하지 않습니다.

## 검증

Terraform 변경 뒤에는 formatting, develop·production validate와 plan을 실행합니다. apply 뒤에는 아래를 함께 확인합니다.

1. ECS task가 새 OTLP header를 받은 상태로 실행되는지 확인합니다.
2. Grafana Explore에서 BE와 AI의 환경별 metrics series가 조회되는지 확인합니다.
3. Firehose delivery 성공과 실패 backup을 확인합니다.
4. Grafana Loki에서 API와 worker logs가 환경 label로 조회되는지 확인합니다.
5. Sentry에서 해당 환경의 오류 이벤트가 수집되는지 확인합니다.

## 현재 범위 밖

Grafana Cloud의 CloudWatch scrape는 조직 권한 제약으로 사용하지 않습니다. 따라서 ALB TPS와 ECS CPU·memory는 현재 Grafana Cloud 수집 범위에 포함하지 않습니다. 로컬 버퍼링이나 다중 backend 전송이 필요해질 때 Alloy 도입을 별도 결정으로 검토합니다.

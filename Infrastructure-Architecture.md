# Infrastructure Architecture

Landit IaC는 환경별 애플리케이션 플랫폼과 공통 콘텐츠 경로를 나눠 관리합니다. 같은 module을 쓰더라도 state와 실제 AWS 리소스는 환경별로 분리합니다.

## 책임 경계

| 영역 | IaC 책임 | 다른 저장소 또는 외부 책임 |
| --- | --- | --- |
| 요청 수신 | ALB, listener, target group, WAF Count | DNS record는 Vercel |
| 애플리케이션 실행 | ECS cluster, service, task definition, ECR | image build와 배포는 BE·AI workflow |
| 비동기 작업 | jobs Queue·DLQ, Push Queue·DLQ·Scheduler | 메시지 생성과 처리는 BE·AI 코드 |
| runtime 설정 | SSM parameter 이름과 ECS 주입 | 실제 값 작성과 rotation은 Terraform 밖 |
| 관측성 | log group, Firehose, ALB log, WAF, Sentry relay | Grafana·Sentry live credential과 rule 운영 |
| 콘텐츠 | private shared S3, CloudFront OAC | DB URL 변경과 콘텐츠 생성 |

## Terraform root와 state

```mermaid
flowchart TB
    Bootstrap["bootstrap/state-backend"] --> StateBucket["Terraform state bucket"]
    Shared["environments/shared"] --> SharedState["shared state"]
    Dev["environments/dev"] --> DevState["develop state"]
    Prod["environments/prod"] --> ProdState["production state"]
    Dev --> Module["modules/app-platform"]
    Prod --> Module
    Shared --> Content["Shared content S3 + CloudFront"]
```

`bootstrap`은 state bucket 자체를 다룹니다. `shared`는 환경에 속하지 않는 공통 콘텐츠를 소유합니다. develop과 production은 같은 application platform module을 쓰지만 별도 state key를 사용합니다.

## 요청 경로

```mermaid
flowchart LR
    Client["Web or App"] --> DNS["Vercel DNS"]
    DNS --> WAF["production WAF Count"]
    WAF --> ALB["Environment ALB"]
    ALB -->|API host| API["Landit Backend API"]
    ALB -->|AI host| AI["Landit AI Server"]
    API --> DB["External PostgreSQL"]
    API --> AI
```

develop에는 WAF와 ALB access log가 없습니다. production WAF 규칙은 현재 모두 Count이므로 요청을 차단하지 않습니다.

## 비동기 작업 경로

```mermaid
flowchart LR
    API["Backend API"] --> Jobs["AI jobs Queue"]
    Jobs --> AI["AI worker service"]
    Jobs --> JobsDLQ["AI jobs DLQ"]

    Scheduler["Review reminder Scheduler"] --> Push["Push Queue"]
    API --> Push
    Push --> Consumer["Backend API Consumer"]
    Push --> PushDLQ["Push DLQ"]
```

Push 전용 ECS worker는 없습니다. 기존 Backend API service가 Push Queue를 소비합니다. Scheduler는 기본적으로 `DISABLED`이며 Consumer 배포와 dev E2E가 끝난 뒤 별도 plan과 승인을 거쳐 활성화합니다.

## 관측성과 장애 알림 경로

```mermaid
flowchart LR
    API["BE API"] --> OTLP["Grafana Cloud OTLP"]
    AI["AI Server"] --> OTLP
    API --> CW["CloudWatch Logs"]
    AI --> CW
    CW --> Firehose["Amazon Data Firehose"]
    Firehose --> Loki["Grafana Loki"]
    Grafana["Grafana Alerting"] --> GDiscord["Grafana prod Discord"]

    Sentry["Sentry prod issue alert"] --> APIGW["API Gateway"]
    APIGW --> Relay["Async Lambda relay"]
    Relay --> SDiscord["Sentry prod Discord"]

    ALB["prod ALB"] --> AccessLog["Private S3 access log"]
    AccessLog --> Athena["Glue + Athena"]
    WAF["prod WAF Count"] --> CWMetric["CloudWatch metrics"]
```

Grafana와 Sentry 알림은 조사 시작점입니다. 알림만으로 애플리케이션, provider, network 또는 인프라 원인을 확정하지 않습니다.

## 스토리지 경계

| 데이터 | 저장 위치 |
| --- | --- |
| 시나리오 썸네일과 연습 예문 이미지 | shared content bucket의 `content/` |
| 사용자 콘텐츠 | 환경별 application bucket의 `user-content/` |
| Firehose 전달 실패 데이터 | 환경별 application bucket의 `grafana-logs-failed/` |
| production ALB access log | 전용 private log bucket의 `alb/` |

shared content bucket은 public access를 차단합니다. CloudFront OAC만 `content/*`를 읽습니다.

## Runtime 설정 경로

```mermaid
flowchart LR
    Operator["Approved operator"] --> SSM["SSM String or SecureString"]
    Terraform["Terraform mapping"] --> TaskDefinition["ECS task definition"]
    SSM --> TaskDefinition
    TaskDefinition --> Deployment["New ECS deployment"]
    Deployment --> Container["Container environment"]
```

SSM에 값을 만든 것만으로 container에 주입되지 않습니다. task definition mapping과 새 ECS deployment가 모두 필요합니다. 실행 중인 task는 바뀐 값을 자동으로 다시 읽지 않습니다.

## Terraform 밖의 책임

- Vercel의 DNS record.
- SSM actual value와 secret rotation.
- BE·AI image build, database migration과 애플리케이션 release.
- Grafana와 Sentry의 credential 발급.
- 공통 콘텐츠 object 업로드와 DB URL 변경.
- 장애 중 사용자 공지와 incident 의사결정.

경계를 넘는 변경은 해당 저장소와 운영 담당자의 절차를 함께 확인합니다.

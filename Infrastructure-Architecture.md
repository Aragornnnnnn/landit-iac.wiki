# Infrastructure Architecture

Landit IaC는 공통 콘텐츠와 환경별 application platform을 서로 다른 Terraform state로 관리합니다. 같은 module을 사용하더라도 develop과 production의 리소스와 state는 분리됩니다.

## 전체 구조

```mermaid
flowchart LR
    Client[Client] --> ALB[Environment ALB]
    ALB --> API[ECS API]
    ALB --> AI[ECS AI]
    API --> SQS[SQS Jobs]
    SQS --> Worker[ECS Worker]
    API --> AppS3[Environment App S3]
    CloudFront --> ContentS3[Shared Content S3]
    SSM[SSM Parameter Store] --> API
    SSM --> AI
    SSM --> Worker
```

이 다이어그램은 Terraform 코드가 관리하는 관계를 설명합니다. 내부 IP, security group ID, secret 값은 표시하지 않습니다.

## Terraform root와 state 소유권

| Root | 소유 리소스 | 분리 이유 |
| --- | --- | --- |
| `bootstrap/state-backend` | Terraform state backend | state bucket을 일반 application 변경과 분리합니다. |
| `environments/shared` | 공통 콘텐츠 S3, CloudFront OAC, distribution | develop과 production이 같은 콘텐츠 URL을 공유합니다. |
| `environments/dev` | develop application platform | develop 변경과 state를 production에서 분리합니다. |
| `environments/prod` | production application platform | production 변경과 state를 develop에서 분리합니다. |

각 environment root는 `modules/app-platform`을 호출합니다. module은 VPC, ALB, target group, ECR repository, SQS queue와 DLQ, application S3 bucket, ECS cluster와 service를 정의합니다.

## Develop과 Production

develop과 production은 각각 BE API와 AI host rule을 가진 ALB를 사용합니다. API는 backend 요청을 처리하고, AI service는 별도 target group으로 라우팅됩니다. 두 환경은 같은 Terraform module 패턴을 사용하지만 VPC, ECS cluster, ECR repository, SQS, application bucket을 공유하지 않습니다.

Terraform은 DNS record를 만들지 않습니다. DNS record와 hosted zone 관리는 Vercel 범위입니다.

## 요청 흐름

1. client가 환경별 API 또는 AI hostname으로 HTTPS 요청을 보냅니다.
2. ALB host rule이 hostname에 따라 API 또는 AI target group으로 요청을 전달합니다.
3. ECS service의 healthy task가 요청을 처리합니다.
4. API가 application object를 다룰 때는 해당 환경의 application S3 bucket을 사용합니다.

public URL, target health, 실행 중인 task 수는 배포 시점에 달라집니다. 운영 확인에는 ECS service, target group, health endpoint를 읽기 전용으로 조회합니다.

## 비동기 작업 흐름

API와 worker는 SQS jobs queue로 연결됩니다. queue는 재시도 한계를 넘긴 메시지를 DLQ로 보냅니다. worker는 별도 ECS service와 ECR repository를 사용하므로, worker image와 API image의 배포 상태를 나누어 확인합니다.

## 스토리지 경계

- 환경별 application S3 bucket은 application 데이터와 사용자 콘텐츠처럼 환경에 종속된 데이터를 위한 영역입니다.
- shared content S3 bucket은 시나리오 썸네일과 연습 예문 이미지처럼 환경과 무관한 공통 콘텐츠를 위한 영역입니다.
- shared content bucket은 public access를 차단하고 CloudFront OAC만 `content/*`를 읽습니다.
- Grafana 실패 로그 backup prefix와 사용자 음성은 shared content bucket이 아니라 환경별 application bucket에 남습니다.

## Runtime 설정 흐름

runtime parameter는 `/landit/develop` 또는 `/landit/prod` 아래에 저장합니다. ECS task definition은 필요한 SSM parameter를 container environment에 주입합니다.

SSM에 parameter를 만들었다고 container에 자동 주입되지는 않습니다. [Secrets and Configuration](Secrets-and-Configuration)의 parameter 추가와 새 deployment 절차를 따라야 합니다.

## Terraform 관리 범위 밖

- DNS record와 hosted zone 관리.
- SSM parameter의 실제 secret 값 작성.
- application image build와 push.
- 공통 콘텐츠 파일 업로드와 DB URL 반영.
- AWS resource 변경 전의 사용자 승인.

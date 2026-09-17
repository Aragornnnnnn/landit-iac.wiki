# Getting Started

처음에는 적용 명령보다 현재 상태를 읽는 방법부터 익힙니다. Terraform 변경은 root와 state를 정한 뒤 plan으로 범위를 확인합니다.

## 준비할 도구

- Git.
- Terraform CLI.
- AWS CLI.
- Python 3. 운영 plan의 실행 이미지 캡처에 사용합니다.
- `landit` AWS profile을 사용할 수 있는 권한.

버전과 설치 상태를 확인합니다.

```bash
git --version
terraform version
aws --version
```

## 저장소와 기준 문서

저장소를 받은 뒤 현재 branch와 변경 파일부터 확인합니다.

```bash
git status --short
git branch --show-current
git log -1 --oneline
```

다음 문서를 먼저 읽습니다.

- `AGENTS.md`의 작업, 승인과 검증 규칙.
- `docs/developer-guide.md`의 Terraform과 GitHub Actions 실행 절차.
- `docs/ssm-parameters.md`의 runtime parameter registry.
- `docs/observability.md`의 관측성과 장애 알림 계약.
- `docs/push-notifications.md`의 Push 인프라 운영 순서.
- `docs/deployment-safety.md`의 이미지 고정, 종료 유예와 롤백 절차.
- `docs/tasks/LAN-505/plan.md`의 SES·체험 알림 구성과 날짜별 적용 기록.

## AWS 인증 확인

기본 profile은 `landit`, region은 `ap-northeast-2`입니다.

```bash
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws sts get-caller-identity \
  --query '{Account:Account,Arn:Arn}' \
  --output json
```

예상한 Landit 계정이 아니면 Terraform이나 AWS 명령을 진행하지 않습니다. credential 값은 출력하거나 문서에 붙이지 않습니다.

## Terraform root 선택

| Root | 선택하는 경우 |
| --- | --- |
| `environments/dev` | develop 애플리케이션 플랫폼 변경 |
| `environments/prod` | production 애플리케이션 플랫폼과 장애 알림 중계 변경 |
| `environments/shared` | 공통 콘텐츠 S3와 CloudFront 변경 |
| `bootstrap/state-backend` | state bucket 자체를 관리하는 별도 관리자 작업 |
| `bootstrap/terraform-actions` | OIDC·saved plan과 코드 배포 역할 권한 관리자 작업 |

일반 애플리케이션 변경에 `bootstrap/state-backend`를 사용하지 않습니다. develop과 production을 한 plan에 섞지 않습니다.

## 첫 read-only 확인

production 서비스 상태를 볼 때는 변경 없는 조회부터 시작합니다.

```bash
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws ecs describe-services \
  --cluster prod-landit-cluster \
  --services prod-landit-api prod-landit-worker \
  --query 'services[].{Name:serviceName,Desired:desiredCount,Running:runningCount,Primary:deployments[?status==`PRIMARY`]|[0].rolloutState}' \
  --output table
```

정상 기준은 service별 desired count와 running count가 일치하고 PRIMARY deployment가 `COMPLETED`인 상태입니다. 실제 장애 대응은 [Incident Response Runbook](Incident-Response-Runbook)을 먼저 따릅니다.

## 첫 validate와 plan

전체 Terraform formatting을 먼저 확인합니다.

```bash
terraform fmt -recursive -check
```

develop은 다음 순서로 확인합니다.

```bash
AWS_PROFILE=landit terraform -chdir=environments/dev init -reconfigure
terraform -chdir=environments/dev validate
AWS_PROFILE=landit terraform -chdir=environments/dev plan
```

production은 실행 이미지 digest를 먼저 캡처해 plan 입력으로 전달합니다. shared는 일반 root 절차를 따릅니다.

```bash
AWS_PROFILE=landit terraform -chdir=environments/prod init -reconfigure
terraform -chdir=environments/prod validate
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 python3 scripts/capture-prod-images.py --output /tmp/landit-release.tfvars.json
AWS_PROFILE=landit terraform -chdir=environments/prod plan \
  -var-file=/tmp/landit-release.tfvars.json -out=/tmp/landit-production.tfplan

AWS_PROFILE=landit terraform -chdir=environments/shared init -reconfigure
terraform -chdir=environments/shared validate
AWS_PROFILE=landit terraform -chdir=environments/shared plan
```

plan에는 요청한 변경과 직접 연결된 resource만 있어야 합니다. 예상하지 않은 replacement, deletion, IAM 또는 network 변경이 있으면 중단하고 [Troubleshooting](Troubleshooting)을 확인합니다.

운영 AI 인증·sandbox 변수는 승인된 현재 설정에 맞춰 전달합니다. 이미지 캡처 파일은 0600 권한으로 생성되며 커밋하지 않습니다. [Terraform Operations](Terraform-Operations)의 입력과 apply 직전 검사도 확인합니다.

## 변경 전 확인

- 작업 범위와 branch가 맞는지 확인합니다.
- source와 state가 같은 환경을 가리키는지 확인합니다.
- 실제 `*.tfvars`, `*.tfplan`, state와 secret 값이 Git에 포함되지 않았는지 확인합니다.
- production apply는 saved plan, `confirm_environment=production`, `main`과 required reviewer 승인이 모두 필요합니다.
- apply, ECS 재배포, SSM 값 변경과 리소스 삭제는 사용자 승인 전에는 실행하지 않습니다.

자세한 plan과 apply 흐름은 [Terraform Operations](Terraform-Operations)을 따릅니다.

## 막혔을 때

| 증상 | 먼저 볼 문서 |
| --- | --- |
| backend initialization required | [Troubleshooting](Troubleshooting#terraform-backend와-oidc-오류) |
| AWS profile 또는 OIDC 오류 | [Troubleshooting](Troubleshooting#terraform-backend와-oidc-오류) |
| plan에 예상 밖 변경이 있음 | [Troubleshooting](Troubleshooting#terraform-plan에-예상하지-않은-변경이-있음) |
| SSM 변경이 task에 반영되지 않음 | [Secrets and Configuration](Secrets-and-Configuration) |
| production 알림이나 5xx가 발생함 | [Incident Response Runbook](Incident-Response-Runbook) |

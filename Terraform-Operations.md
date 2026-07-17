# Terraform Operations

Terraform 변경은 작은 범위로 만들고, formatting, validate, plan, 승인, runtime 검증 순서로 진행합니다. plan 없이 apply하지 않습니다.

## 작업 원칙

1. issue number와 작업 브랜치를 확인합니다. 예외는 사용자 승인과 함께 기록합니다.
2. `AGENTS.md`, `checklist.md`, `context-notes.md`, 변경 대상 파일을 읽습니다.
3. `terraform fmt -recursive`와 해당 root의 `validate`, `plan`을 실행합니다.
4. plan에서 예상한 리소스만 변경되는지 확인합니다.
5. apply가 필요하면 변경 내용과 plan을 사용자에게 보고하고 승인받습니다.
6. apply 뒤에는 Terraform 상태만 보지 않고 ECS service, task definition, target health 또는 실제 endpoint처럼 변경 유형에 맞는 경로를 확인합니다.

## Root별 로컬 실행

### Bootstrap

state bucket이나 backend 정책을 바꿀 때만 사용합니다.

```bash
terraform fmt -recursive
terraform -chdir=bootstrap/state-backend init -backend=false
AWS_PROFILE=landit terraform -chdir=bootstrap/state-backend plan
```

bootstrap apply와 state migration은 별도 사용자 승인이 필요합니다.

### Shared 콘텐츠

```bash
terraform fmt -recursive
AWS_PROFILE=landit terraform -chdir=environments/shared init -reconfigure
terraform -chdir=environments/shared validate
AWS_PROFILE=landit terraform -chdir=environments/shared plan
```

### Develop

```bash
terraform fmt -recursive
AWS_PROFILE=landit terraform -chdir=environments/dev init -reconfigure
terraform -chdir=environments/dev validate
AWS_PROFILE=landit terraform -chdir=environments/dev plan
```

### Production

```bash
terraform fmt -recursive
AWS_PROFILE=landit terraform -chdir=environments/prod init -reconfigure
terraform -chdir=environments/prod validate
AWS_PROFILE=landit terraform -chdir=environments/prod plan
```

## GitHub Actions 입력

Terraform workflow는 자동 push trigger가 아니라 수동 `workflow_dispatch`만 사용합니다.

| 입력 | 값 | 의미 |
| --- | --- | --- |
| `target` | `shared`, `develop`, `production` | 실행할 Terraform root를 선택합니다. |
| `operation` | `plan-only`, `plan-and-apply` | plan만 실행하거나 승인 뒤 apply까지 실행합니다. |
| `confirm_environment` | `production` 또는 빈 값 | production apply에서만 `production`을 입력합니다. |

workflow는 target에 따라 root, state key, plan artifact 이름, apply environment를 정합니다. `bootstrap`은 일반 workflow target이 아닙니다.

## Plan 흐름

1. workflow가 target과 root, state key, apply environment를 출력합니다.
2. `terraform fmt -recursive -check`, `init`, `validate`를 실행합니다.
3. `terraform plan -out`으로 plan file을 만들고 내용을 출력합니다.
4. plan artifact를 1일 보관합니다.
5. `plan-and-apply`를 선택한 경우에만 apply job이 다음 단계로 진행합니다.

plan은 그대로 apply할 artifact입니다. 새 plan을 만들거나 로컬에서 다른 plan을 apply하지 않습니다.

## Apply 승인 조건

apply는 다음 조건을 모두 만족해야 합니다.

- `operation=plan-and-apply`를 선택합니다.
- 실행 branch가 `refs/heads/main`입니다.
- target별 `terraform-apply-*` GitHub Environment의 required reviewer 승인을 받습니다.
- production은 `confirm_environment=production`을 입력합니다.
- apply job은 plan job이 만든 같은 artifact를 내려받아 사용합니다.

`terraform destroy`는 일반 운영 절차에 포함하지 않습니다. 삭제가 필요한 경우 대상, 영향, 복구 방법을 별도로 확인합니다.

## 변경 유형별 검증

| 변경 | 최소 확인 |
| --- | --- |
| ECS task definition | 새 revision의 `secrets`와 `environment`, service deployment |
| ECS service | desired/running count, PRIMARY deployment, target health |
| ALB 또는 host rule | listener rule, 대상 hostname의 health endpoint |
| SSM 주입 | parameter 이름, task definition mapping, 새 deployment |
| CloudFront와 콘텐츠 bucket | private access policy, OAC, 콘텐츠 URL 응답 |
| Grafana 전달 | Firehose delivery, 로그 label, metric series |

검증 결과에는 secret 값이 아니라 resource 이름, revision, 상태 코드, 이름과 type·version 같은 비밀이 아닌 정보만 남깁니다.

## Git 작업 흐름

- branch는 작업 단위를 나타냅니다. `develop`과 `production`은 branch 이름이 아니라 Terraform target과 state key입니다.
- 커밋은 한 문장으로 설명 가능한 논리 단위로 나눕니다.
- 커밋 메시지는 `{type}: 설명` 형식을 사용합니다.
- Terraform 설정, workflow, 개발 환경 변경은 `ci`가 아니라 `chore` 타입을 사용합니다.
- 변경 뒤에는 `git diff`와 `git status --short`로 의도하지 않은 파일이 없는지 확인합니다.

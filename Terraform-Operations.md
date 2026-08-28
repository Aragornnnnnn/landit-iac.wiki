# Terraform Operations

이 페이지는 계획된 인프라 변경의 정상 절차를 설명합니다. 장애가 진행 중이면 먼저 [Incident Response Runbook](Incident-Response-Runbook)에서 영향과 승인 경계를 확인합니다.

## 작업 원칙

- 변경할 root와 state를 먼저 정합니다.
- source, state와 AWS 계정이 같은 환경을 가리키는지 확인합니다.
- formatting, init, validate, plan 순서로 실행합니다.
- plan 전체를 읽고 요청 범위 밖 변경이 없는지 확인합니다.
- apply는 검토한 saved plan과 사용자 승인으로만 실행합니다.
- apply 뒤에는 Terraform 결과와 실제 사용 경로를 모두 검증합니다.

`terraform destroy`는 정상 운영 절차에 포함하지 않습니다. 삭제가 필요하면 대상, 영향, 백업과 복구 방법을 별도로 검토합니다.

## Root 선택

| Workflow target | Terraform root | State key | Apply environment |
| --- | --- | --- | --- |
| `shared` | `environments/shared` | `shared/landit-iac/terraform.tfstate` | `terraform-apply-shared` |
| `develop` | `environments/dev` | `dev/landit-iac/terraform.tfstate` | `terraform-apply-develop` |
| `production` | `environments/prod` | `prod/landit-iac/terraform.tfstate` | `terraform-apply-production` |

`bootstrap/state-backend`는 일반 workflow target이 아닙니다. state bucket 자체를 관리하는 별도 관리자 root입니다.

## 로컬 validate와 plan

먼저 전체 formatting을 확인합니다.

```bash
terraform fmt -recursive -check
```

환경별 root를 초기화하고 validate와 plan을 실행합니다.

```bash
AWS_PROFILE=landit terraform -chdir=environments/dev init -reconfigure
terraform -chdir=environments/dev validate
AWS_PROFILE=landit terraform -chdir=environments/dev plan

AWS_PROFILE=landit terraform -chdir=environments/prod init -reconfigure
terraform -chdir=environments/prod validate
AWS_PROFILE=landit terraform -chdir=environments/prod plan

AWS_PROFILE=landit terraform -chdir=environments/shared init -reconfigure
terraform -chdir=environments/shared validate
AWS_PROFILE=landit terraform -chdir=environments/shared plan
```

plan에는 추가, 변경, 교체와 삭제가 모두 표시됩니다. task definition의 새 revision처럼 정상적인 `delete,create`도 있지만, 예상한 변경인지 resource 주소와 속성으로 확인해야 합니다.

## GitHub Actions plan

`.github/workflows/terraform.yml`은 수동 `workflow_dispatch`만 지원합니다.

| 입력 | 값 |
| --- | --- |
| `target` | `shared`, `develop`, `production` |
| `operation` | `plan-only`, `plan-and-apply` |
| `confirm_environment` | production apply 때 `production` |

plan job은 target별 `terraform-plan-*` environment에서 전용 OIDC role을 사용합니다. 선택한 root에서 formatting, init과 validate를 실행합니다. `plan-only`는 speculative plan만 만들고, `plan-and-apply`는 saved plan을 target별 private S3 경로에 1일간 보관합니다.

`plan-only`는 apply job을 만들지 않습니다. 변경 검토만 필요할 때 기본값으로 사용합니다.

## Apply 승인 조건

apply는 다음 조건을 모두 만족해야 합니다.

1. `operation=plan-and-apply`를 선택했습니다.
2. 실행 ref가 `refs/heads/main`입니다.
3. target별 `terraform-apply-*` environment와 OIDC role이 선택한 target과 일치합니다.
4. production은 `confirm_environment=production`을 입력했습니다.
5. apply job이 같은 workflow run의 private S3 key에서 saved plan을 내려받아 SHA-256 일치를 확인했습니다.
6. 사용자에게 추가, 변경, 교체, 삭제와 예상 영향을 보고했습니다.

새 plan을 만들었다면 이전 승인은 그대로 재사용하지 않습니다. plan이 달라졌으므로 변경 범위를 다시 확인합니다.

현재 여섯 Terraform environment에는 required reviewer와 wait timer가 없습니다. workflow는 apply를 `refs/heads/main`으로 제한하고 production에는 `confirm_environment=production`을 요구하지만, GitHub environment가 별도 사람 승인을 강제하지는 않습니다. 따라서 실행 전 사용자 승인을 운영 절차로 반드시 확인하고, required reviewer는 후속 보안 강화로 남깁니다.

## OIDC와 saved plan 보안 경계

`bootstrap/terraform-actions`는 plan·apply와 shared·develop·production 조합의 OIDC role 여섯 개와 private saved-plan bucket을 관리합니다. 각 trust policy는 정확한 GitHub environment subject 하나와 `sts.amazonaws.com` audience만 허용합니다.

- public GitHub Actions artifact에는 saved plan을 올리지 않습니다.
- plan role은 자기 target의 실행별 S3 prefix에만 saved plan을 작성합니다.
- apply role은 같은 target의 plan을 읽고 SHA-256 검증 뒤 적용합니다.
- plan bucket은 public access를 차단하고 AES256 암호화와 1일 lifecycle을 사용합니다.
- develop·production apply role의 `iam:PutRolePolicy`는 각 환경의 정확한 runtime role ARN 하나로 제한합니다. shared apply role에는 runtime role 정책 변경 권한이 없습니다.
- production task definition 등록은 `Project=landit`, `Environment=prod` request tag와 정확한 task·execution role의 `iam:PassRole`로 제한합니다.

2026-08-28 `origin/main`의 `56ec36a`에서 develop `plan-and-apply` workflow [33145242994](https://github.com/Aragornnnnnn/landit-iac/actions/runs/33145242994)가 saved-plan SHA-256 검증 후 `0 added, 1 changed, 0 destroyed`로 성공했습니다. 이 실행은 OIDC 권한과 전달 경로의 develop 적용 증거이며 production 적용 완료 증거로 사용하지 않습니다.

## 변경 유형별 검증

| 변경 유형 | Apply 뒤 확인 |
| --- | --- |
| ECS task definition과 service | PRIMARY `COMPLETED`, desired/running 일치, 새 revision의 image와 설정 |
| ALB, listener와 target group | listener rule, target `healthy`, BE·AI public health |
| SSM 주입 | parameter 이름·타입·version, task definition mapping, 새 deployment, 실제 사용 경로 |
| Queue, DLQ와 Scheduler | queue attribute, redrive, Scheduler state, Alarm 상태 |
| Sentry relay | Lambda 상태, API Gateway 경로, 허용된 test alert와 오류 log |
| Grafana log 전달 | Firehose delivery, failure backup, Loki label과 dashboard query |
| WAF와 ALB access log | Web ACL association, Count metric, log object와 Athena query |
| Shared content | private bucket policy, OAC, CloudFront 응답과 DB 참조 URL |

검증 출력에는 resource 이름, revision, 상태 코드와 비민감 속성만 남깁니다. secret 값과 message body를 기록하지 않습니다.

## Drift와 예상하지 않은 변경

다음 항목이 보이면 apply하지 않습니다.

- 요청하지 않은 resource replacement 또는 deletion.
- VPC, subnet, security group, IAM의 예상 밖 변경.
- 다른 환경이나 state의 resource.
- Worker 변경이 없는 작업에서 Worker task definition 또는 service 변경.
- Queue 작업에서 기존 jobs Queue·DLQ 변경.
- provider 정규화가 반복해서 같은 diff를 만드는 상태.

source, 변수, state drift와 live resource를 차례로 확인합니다. 원인이 확실하지 않으면 plan을 보존하고 변경 범위를 보고합니다.

## Git 작업 흐름

1. 작업 시작 전에 issue와 예외 여부를 확인합니다.
2. 작업 branch에서 필요한 파일만 바꿉니다.
3. 관련 검증과 `git diff --check`를 실행합니다.
4. 논리 단위로 커밋합니다.
5. Pull Request에는 변경 이유, plan 요약, 적용 여부와 실제 검증 결과를 분리해 기록합니다.

배포 후보, saved plan, 적용 완료와 운영 검증 완료를 같은 상태로 표현하지 않습니다.

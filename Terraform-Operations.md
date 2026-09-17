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

`bootstrap/state-backend`와 `bootstrap/terraform-actions`는 일반 workflow target이 아닙니다. state bucket, OIDC·saved plan과 배포 역할 권한을 다루는 별도 관리자 root입니다.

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
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 python3 scripts/capture-prod-images.py --output /tmp/landit-release.tfvars.json
AWS_PROFILE=landit terraform -chdir=environments/prod plan \
  -var-file=/tmp/landit-release.tfvars.json -out=/tmp/landit-production.tfplan

AWS_PROFILE=landit terraform -chdir=environments/shared init -reconfigure
terraform -chdir=environments/shared validate
AWS_PROFILE=landit terraform -chdir=environments/shared plan
```

plan에는 추가, 변경, 교체와 삭제가 모두 표시됩니다. task definition의 새 revision처럼 정상적인 `delete,create`도 있지만, 예상한 변경인지 resource 주소와 속성으로 확인해야 합니다.

운영 plan은 실행 중인 API·AI image digest를 입력해야 합니다. `capture-prod-images.py`가 혼합 revision·digest나 진행 중인 배포를 감지하면 중단합니다. AI 토큰·sandbox 입력도 승인된 현재 설정과 맞춰 명시합니다. 생성한 tfvars·saved plan·state는 커밋하지 않습니다.

## GitHub Actions plan

`.github/workflows/terraform.yml`은 수동 `workflow_dispatch`만 지원합니다.

| 입력 | 값 |
| --- | --- |
| `target` | `shared`, `develop`, `production` |
| `operation` | `plan-only`, `plan-and-apply` |
| `confirm_environment` | production apply 때 `production` |

plan job은 target별 `terraform-plan-*` environment에서 전용 OIDC role을 사용합니다. 선택한 root에서 formatting, init과 validate를 실행합니다. `plan-only`는 speculative plan만 만들고, `plan-and-apply`는 saved plan을 target별 private S3 경로에 1일간 보관합니다.

`plan-only`는 apply job을 만들지 않습니다. 변경 검토만 필요할 때 기본값으로 사용합니다.

production job은 실행 이미지를 먼저 캡처하고 다음 GitHub environment 변수를 Terraform 입력으로 바꿉니다. 현재 live 변수 값은 별도 조회해야 합니다.

| GitHub 변수 | Terraform 입력 | 미설정 기본값 |
| --- | --- | --- |
| `AI_INTERNAL_TOKEN_ENABLED` | `ai_internal_token_enabled` | `false` |
| `AI_INTERNAL_AUTH_ENABLED` | `ai_internal_auth_enabled` | `false` |
| `REVENUECAT_APPLY_SANDBOX_EVENTS` | `revenuecat_apply_sandbox_events` | `true` |

## Apply 승인 조건

apply는 다음 조건을 모두 만족해야 합니다.

1. `operation=plan-and-apply`를 선택했습니다.
2. 실행 ref가 `refs/heads/main`입니다.
3. target별 `terraform-apply-*` environment와 OIDC role이 선택한 target과 일치합니다.
4. production은 `confirm_environment=production`을 입력했습니다.
5. apply job이 같은 workflow run의 private S3 key에서 saved plan을 내려받아 SHA-256 일치를 확인했습니다.
6. 사용자에게 추가, 변경, 교체, 삭제와 예상 영향을 보고했습니다.
7. production은 apply 직전 `capture-prod-images.py --check`로 실행 revision·digest·deployment·task 목록이 saved plan 기준과 같은지 확인했습니다.

새 plan을 만들었다면 이전 승인은 그대로 재사용하지 않습니다. plan이 달라졌으므로 변경 범위를 다시 확인합니다.

저장소 운영 규칙은 apply environment의 required reviewer 승인을 요구합니다. 다만 reviewer·wait timer 설정은 이 workflow 코드가 관리하지 않는 GitHub 설정입니다. 실행 전에 실제 보호 규칙과 승인 가능 여부를 확인합니다. 과거 2026-08-28 기록에는 reviewer와 wait timer가 없었으며, 이번 Wiki 갱신에서는 현재 설정을 재조회하지 않았습니다.

## OIDC와 saved plan 보안 경계

`bootstrap/terraform-actions`는 plan·apply와 shared·develop·production 조합의 OIDC role 여섯 개와 private saved-plan bucket을 관리합니다. 각 trust policy는 정확한 GitHub environment subject 하나와 `sts.amazonaws.com` audience만 허용합니다.

- public GitHub Actions artifact에는 saved plan을 올리지 않습니다.
- plan role은 자기 target의 실행별 S3 prefix에만 saved plan을 작성합니다.
- apply role은 같은 target의 plan을 읽고 SHA-256 검증 뒤 적용합니다.
- plan bucket은 public access를 차단하고 AES256 암호화와 1일 lifecycle을 사용합니다.
- develop·production apply role의 `iam:PutRolePolicy`는 각 환경의 정확한 runtime role ARN 하나로 제한합니다. shared apply role에는 runtime role 정책 변경 권한이 없습니다.
- production task definition 등록은 `Project=landit`, `Environment=prod` request tag와 정확한 task·execution role의 `iam:PassRole`로 제한합니다.

2026-08-28 `origin/main`의 `56ec36a`에서 develop `plan-and-apply` workflow [33145242994](https://github.com/Aragornnnnnn/landit-iac/actions/runs/33145242994)가 saved-plan SHA-256 검증 후 `0 added, 1 changed, 0 destroyed`로 성공했습니다. 이 실행은 OIDC 권한과 전달 경로의 develop 적용 증거이며 production 적용 완료 증거로 사용하지 않습니다.

## 배포 중 이미지와 학습 보존

IaC 변경은 현재 실행 이미지의 digest를 유지하고, 코드 변경 배포는 BE·AI 저장소가 맡습니다. 운영 API·AI task definition은 `skip_destroy=true`로 이전 revision을 보존합니다. 롤백할 이미지가 ECR에도 남아 있어야 하며 revision 보존만으로 데이터·API 호환성이 보장되지는 않습니다.

승인된 운영 saved plan의 apply 직전 검증은 다음과 같습니다. 실패하면 새 plan을 만들고 다시 검토합니다.

```bash
set -o pipefail
AWS_PROFILE=landit terraform -chdir=environments/prod show -json /tmp/landit-production.tfplan |
  AWS_PROFILE=landit AWS_REGION=ap-northeast-2 python3 scripts/capture-prod-images.py --check
```

승인부터 apply 종료까지 BE·AI 코드 배포를 멈춥니다. 검사와 apply 사이의 외부 배포를 원자적으로 막는 잠금은 없습니다.

| 경계 | 현재 IaC 설정 |
| --- | --- |
| 운영 ALB idle timeout | 130초 |
| 운영 API·AI target group drain | 150초 |
| 운영 ECS와 개발 Compose 종료 유예 | 120초 |
| BE graceful HTTP·executor 대기 | 각각 50초 |

AI graceful 110초와 학습·피드백 DB 복구는 애플리케이션 계약입니다. timeout 설정과 health 성공만으로 배포 중 학습 보존을 증명하지 않습니다. 진행 중 학습, 피드백 생성 중 재시작, 재요청과 이전·새 BE/AI 조합을 별도로 확인합니다.

개발 배포도 Git SHA를 ECR digest로 해석합니다. `/opt/landit/{api,ai}.previous.ref`·`.previous.tag`와 `deployments.log`에 직전 실행 이미지를 남기고, health 실패 시 이전 digest로 복구합니다. 승인된 수동 롤백은 `deploy-service api|ai sha256:<기록한 digest>`를 사용합니다. SSM 설정 변경은 이미지 롤백만으로 되돌아가지 않습니다.

운영 코드 배포 역할의 task 등록·태깅·ECR 조회·PassRole 추가 권한은 `bootstrap/terraform-actions/production-code-deploy.tf`가 관리합니다. 일반 Terraform workflow에서 자기 역할 권한을 바꾸지 않으며, 권한 변경은 bootstrap saved plan과 별도 승인을 거칩니다.

기준 소스: [배포 중 학습 보존](https://github.com/Aragornnnnnn/landit-iac/blob/6e85e5f70b61919fb89fc777c10699eb9549a9a5/docs/deployment-safety.md), [이미지 캡처·검증 script](https://github.com/Aragornnnnnn/landit-iac/blob/6e85e5f70b61919fb89fc777c10699eb9549a9a5/scripts/capture-prod-images.py), [Terraform workflow](https://github.com/Aragornnnnnn/landit-iac/blob/6e85e5f70b61919fb89fc777c10699eb9549a9a5/.github/workflows/terraform.yml).

## 변경 유형별 검증

| 변경 유형 | Apply 뒤 확인 |
| --- | --- |
| ECS task definition과 service | PRIMARY `COMPLETED`, desired/running 일치, 새 revision의 image와 설정 |
| develop EC2 배포 문서 | SSM 문서 버전, 실제 배포 시 env·Compose 동기화, image digest, loopback·외부 health |
| ALB, listener와 target group | listener rule, target `healthy`, BE·AI public health |
| SSM 주입 | parameter 이름·타입·version, task definition mapping, 새 deployment, 실제 사용 경로 |
| Queue, DLQ와 Scheduler | queue attribute, redrive, Scheduler state, Alarm 상태 |
| SES와 체험 종료 알림 | identity·DKIM, configuration set·IAM, 실행 API 설정, BE 코드·DB 채널, 접수·실제 수신 각각 확인 |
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

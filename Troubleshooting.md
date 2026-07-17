# Troubleshooting

이 페이지는 자주 생기는 인프라 문제의 확인 순서를 정리합니다. 증상만으로 원인을 단정하지 않고, 각 단계의 실제 출력으로 다음 조치를 결정합니다.

## Backend initialization required

**증상.** Terraform이 backend initialization required 오류로 중단됩니다.

**먼저 확인.** 선택한 root와 state bucket 준비 상태를 확인합니다.

```bash
terraform -chdir=environments/dev init -reconfigure
```

**정상 기준.** 선택한 root의 backend initialization이 성공하고 backend 정보를 다시 사용합니다.

**다음 조치.** bootstrap 전 단계라면 `bootstrap/state-backend`를 `init -backend=false`로 확인합니다. state bucket이나 권한 문제라면 AWS profile과 backend 설정을 검토하고, 일반 dev·prod root에서 bootstrap resource를 만들지 않습니다.

## AWS 인증 또는 OIDC 오류

**증상.** AWS CLI가 인증 오류를 반환하거나 GitHub Actions가 role assume에 실패합니다.

**먼저 확인.** 로컬은 profile, CI는 workflow environment와 OIDC trust subject를 분리해 확인합니다.

```bash
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 aws sts get-caller-identity
aws configure list-profiles
```

**정상 기준.** 로컬 명령은 예상한 Landit account의 identity를 반환합니다. CI는 선택한 `terraform-plan-*` 또는 `terraform-apply-*` environment와 맞는 role을 사용합니다.

**다음 조치.** access key나 role credential을 문서·log·issue에 붙이지 않습니다. profile 이름, GitHub Environment, role trust subject, `AWS_ROLE_ARN` 설정 존재 여부만 확인합니다.

## Plan에 예상하지 않은 변경이 있음

**증상.** plan에 요청 범위 밖 resource replacement, deletion, IAM 변경이 보입니다.

**먼저 확인.** state drift, provider 변경, 변수 값, target root를 확인합니다.

```bash
AWS_PROFILE=landit terraform -chdir=environments/dev plan
terraform -chdir=environments/dev show
```

**정상 기준.** plan은 요청한 변경과 직접 연결된 resource만 포함합니다.

**다음 조치.** 예상하지 않은 변경은 apply하지 않습니다. plan 전체와 관련 Terraform source를 읽어 원인을 확인하고, 원인이 확실하지 않으면 사용자에게 변경 범위를 보고합니다.

## ECS task가 시작되지 않음

**증상.** ECS service의 desired count보다 running count가 적거나 새 deployment가 실패합니다.

**먼저 확인.** image 존재, stopped task reason, service deployment 순서로 확인합니다.

```bash
AWS_PROFILE=landit aws ecs describe-services --cluster <cluster> --services <service>
AWS_PROFILE=landit aws ecs list-tasks --cluster <cluster> --service-name <service> --desired-status STOPPED
AWS_PROFILE=landit aws ecs describe-tasks --cluster <cluster> --tasks <task-arn>
```

**정상 기준.** service는 PRIMARY deployment가 완료 상태이고 desired count와 running count가 일치합니다.

**다음 조치.** `CannotPullContainerError`는 ECR image와 tag를, application start error는 CloudWatch log stream과 container configuration을, 권한 오류는 task execution role과 SSM·Secrets Manager permission을 확인합니다.

## ALB target이 unhealthy임

**증상.** ECS task는 실행 중이지만 target group이 unhealthy이거나 public health endpoint가 실패합니다.

**먼저 확인.** target health, task definition port, health check path, application startup log를 확인합니다.

```bash
AWS_PROFILE=landit aws elbv2 describe-target-health --target-group-arn <target-group-arn>
AWS_PROFILE=landit aws ecs describe-task-definition --task-definition <task-definition>
```

**정상 기준.** target은 `healthy`이고 service의 PRIMARY deployment가 완료 상태입니다.

**다음 조치.** API는 `/actuator/health`, AI worker는 `/health` path와 task port가 맞는지 확인합니다. application startup이 오래 걸리면 health check grace period와 실제 기동 시간을 함께 봅니다.

## SSM 변경이 Container에 반영되지 않음

**증상.** SSM parameter를 추가하거나 값을 바꿨지만 application 동작이 바뀌지 않습니다.

**먼저 확인.** parameter 존재, task definition `secrets`, 새 deployment 순서로 확인합니다.

```bash
AWS_PROFILE=landit aws ssm get-parameters-by-path \
  --path /landit \
  --recursive \
  --query 'Parameters[].{Name:Name,Type:Type,Version:Version}' \
  --output table
AWS_PROFILE=landit aws ecs describe-task-definition --task-definition <task-definition>
```

**정상 기준.** parameter 이름이 해당 container `secrets`에 있고, 변경 뒤 새 task definition revision과 ECS deployment가 생성됩니다.

**다음 조치.** SSM 생성만으로는 주입되지 않습니다. `modules/app-platform/main.tf`의 `secrets` mapping, Terraform plan·apply, 새 ECS deployment, 실제 endpoint 또는 smoke test를 차례로 확인합니다.

## CORS 또는 인증 설정이 누락됨

**증상.** browser preflight가 실패하거나 인증 API가 예상과 다른 CORS header를 반환합니다.

**먼저 확인.** 해당 API task definition에 CORS와 auth parameter 이름이 주입됐는지 확인합니다.

```bash
AWS_PROFILE=landit aws ecs describe-task-definition --task-definition <task-definition>
curl -i -X OPTIONS \
  -H 'Origin: <frontend-origin>' \
  -H 'Access-Control-Request-Method: POST' \
  https://<api-host>/api/v1/auth/social-login
```

**정상 기준.** task definition에 필요한 `LANDIT_CORS_ALLOWED_ORIGINS`, auth token, OIDC audience mapping이 있고, 허용 origin의 preflight가 성공합니다.

**다음 조치.** SSM path, task definition mapping, 새 deployment, API 응답 header 순으로 확인합니다. 운영 origin은 입력 예시를 실제 값으로 문서에 고정하지 않습니다.

## Grafana에 메트릭이 없음

**증상.** Grafana dashboard나 Explore에서 BE·AI metrics series가 보이지 않습니다.

**먼저 확인.** ECS container의 OTLP configuration, SSM header 주입, application export log, Grafana query label을 확인합니다.

**정상 기준.** BE는 HTTP·JVM, AI는 HTTP·process·CPython GC metrics를 환경별 label로 조회할 수 있습니다.

**다음 조치.** API와 worker가 모두 OTLP endpoint와 header를 받았는지, 새 deployment가 SSM 변경 뒤 실행됐는지, `service_name`과 환경 label·시간 범위가 dashboard 변수와 맞는지 확인합니다. token 값은 어떤 단계에서도 출력하지 않습니다.

## Grafana에 로그가 없음

**증상.** CloudWatch에는 로그가 있지만 Grafana Loki에서 로그가 조회되지 않습니다.

**먼저 확인.** CloudWatch log group, subscription filter, Firehose delivery, Loki label을 순서대로 확인합니다.

**정상 기준.** environment별 API·worker log group이 Firehose에 연결되고, Firehose delivery 성공이 발생하며, Loki에서 `project`, `environment`, `aws_log_group` label로 조회됩니다.

**다음 조치.** Firehose delivery error와 `grafana-logs-failed/` backup prefix를 확인합니다. 인증 오류가 있으면 Secrets Manager secret의 존재와 Firehose IAM permission만 확인하고 API key는 조회하거나 출력하지 않습니다.

## CloudFront 콘텐츠가 갱신되지 않음

**증상.** 새 파일을 올렸거나 DB URL을 바꿨는데 이전 이미지가 보입니다.

**먼저 확인.** object key, CloudFront URL, DB 참조 URL, browser cache를 확인합니다.

**정상 기준.** 새 UUID key의 CloudFront URL이 `200`이고, API와 frontend가 새 URL을 사용합니다.

**다음 조치.** 같은 key를 덮어쓰지 않습니다. 새 UUID key로 게시하고 DB reference를 바꾼 뒤 cache TTL을 고려합니다. 이전 object는 모든 참조가 사라지고 최대 cache TTL이 지난 뒤에만 삭제합니다.

## 문서와 코드가 다름

**증상.** Wiki의 경로, workflow 입력, 환경변수, 운영 절차가 저장소와 맞지 않습니다.

**먼저 확인.** 최신 `origin/main`, Terraform module, workflow, 기준 `docs/` 파일을 읽습니다.

```bash
git fetch origin
git log -1 --oneline origin/main
rg -n 'shared|develop|production|plan-only|plan-and-apply' .github/workflows/terraform.yml
```

**정상 기준.** Wiki의 설명과 최신 코드·문서가 일치합니다.

**다음 조치.** Wiki를 최신 source 기준으로 고칩니다. 실제 운영 상태가 필요하면 Git history가 아니라 AWS API, Terraform state, endpoint 응답으로 별도 확인합니다.

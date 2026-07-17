# Getting Started

이 문서는 Landit IaC에서 처음 Terraform 검증과 plan을 실행하는 절차를 설명합니다. apply는 하지 않습니다.

## 준비할 도구

- Terraform.
- AWS CLI.
- Git.

Terraform과 AWS CLI의 설치 방식은 팀 환경을 따릅니다. 저장소에는 provider와 Terraform version 제약이 있으므로, 설치 뒤에는 먼저 `terraform fmt -recursive -check`를 실행합니다.

## 저장소와 기준 문서

작업 전에 다음 파일을 읽습니다.

1. `AGENTS.md`.
2. `checklist.md`.
3. `context-notes.md`.
4. 변경 대상 Terraform root와 module.
5. 관련 운영 문서.

일반 작업은 issue number와 `feat/{issue number}` 브랜치를 사용합니다. issue 없이 진행하는 예외는 작업 기록에 남깁니다.

## AWS 인증 확인

Landit의 기본 profile은 `landit`, 기본 region은 `ap-northeast-2`입니다.

```bash
AWS_PROFILE=landit AWS_REGION=ap-northeast-2 aws sts get-caller-identity
```

이 명령은 현재 인증 주체를 읽기 전용으로 확인합니다. access key, session token, secret 값은 terminal 출력 공유나 문서에 남기지 않습니다.

## Terraform root 선택

| 변경 대상 | 사용할 root |
| --- | --- |
| state bucket 또는 backend 정책 | `bootstrap/state-backend` |
| 공통 콘텐츠 S3와 CloudFront | `environments/shared` |
| develop application platform | `environments/dev` |
| production application platform | `environments/prod` |

`bootstrap/state-backend`는 state bucket 자체를 다루는 관리자 root입니다. 일반 application 변경에는 `shared`, `dev`, `prod` root 중 하나를 선택합니다.

## 첫 검증

먼저 formatting과 root 초기화·검증을 실행합니다.

```bash
terraform fmt -recursive -check
AWS_PROFILE=landit terraform -chdir=environments/dev init -reconfigure
terraform -chdir=environments/dev validate
```

shared 또는 production을 변경한다면 같은 명령에서 root만 바꿉니다. backend가 아직 준비되지 않은 bootstrap 전 단계에서는 bootstrap root만 `init -backend=false`로 확인합니다.

## 첫 plan

develop root의 plan 예시입니다.

```bash
AWS_PROFILE=landit terraform -chdir=environments/dev plan
```

plan은 예상한 resource만 바꾸는지 확인하는 절차입니다. task definition 교체, ECS service 갱신, IAM 변경, 삭제 항목은 특히 이유를 확인합니다.

## 작업 전 확인

- `git status --short`로 기존 변경이 없는지 확인합니다.
- `git diff`로 변경 파일이 요청 범위와 맞는지 확인합니다.
- `*.tfvars`, `*.tfplan`, Terraform state, secret 값은 커밋하지 않습니다.
- 새 SSM parameter를 추가한다면 [Secrets and Configuration](Secrets-and-Configuration)의 ECS 주입 절차를 함께 확인합니다.

## 자주 막히는 지점

### Backend initialization required

선택한 root에서 `terraform init`을 먼저 실행합니다. state bucket이나 권한 문제가 있으면 backend 설정, AWS profile, root 선택을 순서대로 확인합니다.

### AWS profile을 찾을 수 없음

`aws configure list-profiles`에서 `landit` profile이 있는지 확인합니다. 다른 profile이나 임시 credential을 무단으로 만들지 않습니다.

### Provider plugin 오류

로컬 sandbox 또는 네트워크 제약으로 provider가 실행되지 않을 수 있습니다. 오류 전문을 확인하고, 같은 검증을 권한이 있는 환경에서 재실행한 사실과 결과를 기록합니다.

### apply가 필요한 경우

`terraform apply`와 AWS 리소스 변경은 plan 검토와 사용자 확인 뒤에만 실행합니다. 승인된 plan과 다른 변경을 apply하지 않습니다.

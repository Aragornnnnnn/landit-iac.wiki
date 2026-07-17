# Architecture Decisions

이 페이지는 Landit IaC의 아키텍처 수준 결정을 코드 기준으로 요약합니다. 아직 결정되지 않은 항목은 현재 동작처럼 쓰지 않습니다.

## 문서 목적

- 새 작업자가 현재 구조의 이유와 경계를 빠르게 이해합니다.
- Pull Request의 코드 변경과 장기 아키텍처 결정을 구분합니다.
- 보류 중인 선택지를 명시해 임의의 인프라 결정을 막습니다.

## 확정된 결정

| 결정 | 현재 기준 | 근거 |
| --- | --- | --- |
| Terraform state 분리 | bootstrap, shared, dev, prod root가 별도 state를 사용합니다. | 변경 범위와 blast radius를 분리합니다. |
| 공통 콘텐츠 소유 | shared root가 공통 콘텐츠 S3와 CloudFront를 소유합니다. | 환경별 root에 같은 CDN 리소스를 중복하지 않습니다. |
| application platform | develop과 production은 ECS Fargate application platform module을 사용합니다. | API와 worker의 실행·배포 단위를 분리합니다. |
| runtime 설정 | secret 값은 Terraform 밖의 SSM Parameter Store에서 관리합니다. | secret 값을 Terraform state에 남기지 않습니다. |
| Terraform 실행 | GitHub Actions는 수동 plan과 environment 승인 뒤 apply를 사용합니다. | 자동 apply를 피하고 검토 가능한 plan을 사용합니다. |
| DNS 경계 | DNS record는 Vercel이 관리합니다. | Terraform은 Route53 record를 만들지 않습니다. |
| 콘텐츠 제공 | 공통 콘텐츠는 private S3와 CloudFront OAC를 통해 제공합니다. | S3 public access 없이 읽기 경로를 분리합니다. |
| 관측성 | application metrics는 OTLP, application logs는 CloudWatch Logs와 Firehose를 통해 Grafana Cloud로 전달합니다. | metrics와 logs의 수집 경로를 분리합니다. |

## 보류 중인 결정

아래 항목은 `docs/architecture-questions.md`에 남아 있으며, 현재 코드만으로 확정할 수 없습니다.

- dev와 prod root를 장기적으로 계속 분리할지와 module 공유 범위.
- backend, frontend, AI의 장기 서비스 경계와 인증 방식.
- domain, DNS provider, TLS 종료 위치의 장기 운영 방식.
- public·private subnet, NAT, security group 기본 정책.
- secret rotation, 접근 권한, 감사 절차.
- preview 또는 staging 환경, 비용 상한, backup과 disaster recovery 기준.

## ADR 작성 형식

새 아키텍처 결정은 아래 형식으로 작성합니다.

```markdown
## ADR-NNN 제목

### 배경

### 결정

### 대안

### 영향

### 검증
```

`결정`에는 현재 선택한 방식을, `대안`에는 검토했지만 선택하지 않은 방식을 기록합니다. `영향`에는 state, 보안, 비용, 운영 절차에 미치는 변화를 적고, `검증`에는 plan·apply·runtime 확인 기준을 적습니다.

## 변경 기록 위치

- 코드, Terraform, workflow 변경은 Pull Request에 이유와 검증 결과를 남깁니다.
- 사용자 승인 전후의 실제 AWS 변경은 `context-notes.md`에 근거와 결과를 남깁니다.
- 새 시스템 경계나 장기 운영 원칙은 이 페이지의 ADR로 연결합니다.

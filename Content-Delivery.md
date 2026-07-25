# Content Delivery

시나리오 썸네일과 연습 예문 이미지는 환경 공통 private S3 bucket에 저장하고 CloudFront로 조회합니다. 사용자 콘텐츠와 Grafana 실패 backup은 환경별 application bucket에 남습니다.

## 책임 범위

`environments/shared`가 content bucket, public access block, OAC와 CloudFront distribution을 관리합니다. object 업로드 권한, DB URL 변경과 콘텐츠 생성은 이 Terraform root가 관리하지 않습니다.

2026-07-25 AWS read-only 확인에서 shared CloudFront distribution은 `Deployed`, `Enabled` 상태였습니다. 현재 상태가 필요하면 AWS API와 실제 콘텐츠 URL을 다시 확인합니다.

## 저장 경로

공통 콘텐츠 key에는 환경명과 사용자 원본 파일명을 넣지 않습니다. `assetId`는 UUID를 사용합니다.

```text
content/scenarios/{scenarioId}/thumbnail/{assetId}.{ext}
content/scenarios/{scenarioId}/expressions/{expressionId}/practice-examples/{assetId}.{ext}
```

다른 데이터는 환경별 application bucket에 저장합니다.

```text
user-content/{userId}/sessions/{sessionId}/messages/{messageId}/audio/{assetId}.{ext}
grafana-logs-failed/
```

## 조회 흐름

```mermaid
flowchart LR
    Operator["Approved operator"] --> S3["Private shared S3"]
    S3 --> OAC["CloudFront OAC"]
    OAC --> CF["CloudFront"]
    CF --> Client["Web or App"]
    DB["Environment DB URL"] --> API["Backend API"]
    API --> Client
```

S3 public access는 차단합니다. CloudFront OAC만 `content/*`를 읽습니다. Backend는 이미지를 proxy하지 않고 DB에 저장된 CloudFront URL을 응답합니다.

## Cache 정책

새 object에는 다음 header를 사용합니다.

```text
Cache-Control: public, max-age=31536000, immutable
```

파일을 바꿀 때 같은 key를 덮어쓰지 않습니다. 새 UUID key를 사용하면 CloudFront invalidation 없이 새 URL로 전환할 수 있습니다.

## 새 파일 게시

1. 새 UUID `assetId`와 정해진 key를 만듭니다.
2. 운영자 전용 권한으로 shared content bucket에 업로드합니다.
3. 올바른 `Content-Type`과 immutable cache header를 설정합니다.
4. 새 CloudFront URL이 `HTTP 200`을 반환하는지 확인합니다.
5. develop과 production DB의 참조 URL을 필요한 범위만 갱신합니다.
6. API와 frontend에서 새 이미지가 보이는지 확인합니다.

실제 bucket 이름과 CloudFront domain은 Terraform output 또는 AWS API로 확인합니다. Wiki에 일회성 값을 고정하지 않습니다.

## 기존 파일 교체

1. 기존 참조 URL과 영향 범위를 확인합니다.
2. 새 UUID key로 파일을 게시합니다.
3. 새 URL의 응답과 콘텐츠를 확인합니다.
4. DB 참조를 새 URL로 바꿉니다.
5. develop과 production에서 이전 URL 참조가 사라졌는지 확인합니다.
6. 최대 cache TTL이 지난 뒤 이전 object 삭제를 별도 승인받습니다.

## 삭제 조건

다음 조건을 모두 확인하기 전에는 이전 object를 삭제하지 않습니다.

- develop과 production DB가 이전 URL을 참조하지 않습니다.
- 배포된 Backend와 frontend가 새 URL을 사용합니다.
- 이전 URL의 최대 cache TTL이 지났습니다.
- 삭제 대상이 shared content이며 사용자 콘텐츠와 Grafana 실패 backup이 아닙니다.
- 정확한 bucket과 key, 복구 가능 여부를 확인하고 사용자 승인을 받았습니다.

이 페이지는 실제 삭제 명령을 제공하지 않습니다.

## Application Bucket과의 구분

| 데이터 | 저장 위치 | CloudFront 공개 |
| --- | --- | --- |
| 시나리오 썸네일과 연습 예문 이미지 | shared content bucket | `content/*`만 가능 |
| 사용자 음성 | 환경별 application bucket | 사용하지 않음 |
| Firehose 실패 backup | 환경별 application bucket | 사용하지 않음 |
| production ALB access log | 전용 log bucket | 사용하지 않음 |

현재 구성은 CloudFront 기본 domain을 사용합니다. custom domain과 TLS 최소 버전 정책이 필요하면 별도 설계와 승인을 거칩니다.

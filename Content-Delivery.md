# Content Delivery

시나리오 썸네일과 연습 예문 이미지는 환경과 무관한 공통 콘텐츠 S3 bucket에 저장하고 CloudFront로 조회합니다. 사용자 음성과 Grafana 실패 로그는 환경별 application bucket에 남습니다.

## 책임 범위

`environments/shared` root가 공통 콘텐츠 S3, CloudFront origin access control, distribution, bucket policy를 관리합니다. develop과 production root에는 같은 CDN resource를 중복 선언하지 않습니다.

콘텐츠 업로드 API는 이 저장소의 범위가 아닙니다. 운영자가 승인된 권한으로 파일을 올리고, backend와 database가 CloudFront URL을 사용하도록 반영합니다.

## 저장 구조

콘텐츠 key에는 환경 이름과 원본 파일명을 넣지 않습니다. `assetId`에는 UUID를 사용합니다.

```text
content/scenarios/{scenarioId}/thumbnail/{assetId}.{ext}
content/scenarios/{scenarioId}/expressions/{expressionId}/practice-examples/{assetId}.{ext}
```

사용자 음성은 환경별 application bucket의 `user-content/` 아래에 저장합니다. Firehose 실패 backup은 `grafana-logs-failed/` prefix를 사용합니다.

## 조회 흐름

1. 공통 콘텐츠 bucket은 public access를 차단합니다.
2. CloudFront OAC만 `content/*` object를 읽습니다.
3. frontend는 API가 내려준 CloudFront URL을 직접 요청합니다.
4. backend는 콘텐츠 이미지를 S3에서 받아 프록시하지 않습니다.

CloudFront는 GET과 HEAD만 허용하고 HTTP 요청을 HTTPS로 redirect합니다.

## Cache 정책

새 콘텐츠 object에는 아래 cache policy를 사용합니다.

```text
Cache-Control: public, max-age=31536000, immutable
```

같은 key를 덮어쓰지 않고 UUID 기반 새 key를 사용합니다. 따라서 파일 교체에 CloudFront invalidation은 필요하지 않습니다.

## 새 파일 게시

1. 새 UUID `assetId`와 지정된 콘텐츠 key를 만듭니다.
2. 운영자 전용 권한으로 공통 콘텐츠 bucket에 파일을 업로드합니다.
3. 올바른 `Content-Type`과 cache policy를 설정합니다.
4. CloudFront URL이 `200`으로 조회되는지 확인합니다.
5. 시나리오 썸네일은 `scenario.thumbnail_url`에, 연습 예문 이미지는 `practice_examples_payload[].imageUrl`에 새 URL을 반영합니다.
6. develop과 production에서 새 URL이 노출되는지 확인합니다.

## 기존 파일 교체

기존 URL을 바꾸려면 새 object를 먼저 게시합니다. DB 참조를 새 CloudFront URL로 바꾼 뒤, 모든 환경의 참조가 전환된 것을 확인합니다. 이전 object는 최대 cache TTL이 지난 뒤 삭제합니다.

삭제는 되돌리기 어려운 작업입니다. 대상 key, DB 참조, cache 기간을 확인하고 사용자 승인을 받은 경우에만 수행합니다.

## 삭제 조건

- develop과 production의 DB가 더 이상 이전 URL을 참조하지 않습니다.
- 배포된 application과 frontend에서 새 URL을 사용합니다.
- 이전 URL의 최대 cache TTL이 지났습니다.
- 삭제 대상 key가 공통 콘텐츠인지, 사용자 콘텐츠나 Grafana 실패 backup이 아닌지 확인했습니다.

## Application Bucket과의 구분

| 데이터 | 저장 위치 |
| --- | --- |
| 시나리오 썸네일과 연습 예문 이미지 | shared content bucket의 `content/` |
| 사용자 음성 | 환경별 application bucket의 `user-content/` |
| Firehose 실패 backup | 환경별 application bucket의 `grafana-logs-failed/` |

공통 콘텐츠 CloudFront는 기본 domain을 사용합니다. custom CDN domain과 TLS 정책 변경은 별도 인프라 결정으로 다룹니다.

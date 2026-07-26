# Push Notifications

Push 알림 인프라는 환경별 SQS Queue·DLQ, EventBridge Scheduler와 CloudWatch Alarm으로 구성됩니다. 별도 Push worker를 만들지 않고 기존 Backend API service의 Consumer가 main Queue를 처리합니다.

## 책임 범위

| 구성 | 책임 |
| --- | --- |
| Push main Queue와 DLQ | Terraform |
| Queue 소비 권한과 API 환경변수 | Terraform |
| Review reminder Scheduler | Terraform |
| Backlog·DLQ Alarm 상태 | Terraform |
| 최신 DB 기준 대상 계산, 멱등 처리와 Push 발송 | Landit Backend |
| Scheduler 활성화 결정 | dev E2E 뒤 별도 plan과 승인 |

기존 AI jobs Queue·DLQ와 AI worker는 Push 흐름에 참여하지 않습니다.

## 메시지 흐름

```mermaid
flowchart LR
    Scheduler["Daily review Scheduler"] -->|SCHEDULED_NOTIFICATION_BATCH| Queue["Push main Queue"]
    Queue --> Consumer["Backend API Consumer"]
    Consumer -->|"userProfileId 기준 500명씩 조회"| Database["Backend DB"]
    Consumer -->|"최대 100건씩 직접 발송"| Expo["Expo Push Service"]
    Consumer -->|PUSH_RECEIPT_CHECK, 900초 지연| Queue
    Queue -->|3회 처리 실패| DLQ["Push DLQ"]
    Queue --> BacklogAlarm["Backlog Alarm"]
    DLQ --> DLQAlarm["DLQ Alarm"]
```

Scheduler는 사용자별 대상이나 Push token을 알지 않습니다. Backend가 SQS에서 소비하는 메시지 유형은 `SCHEDULED_NOTIFICATION_BATCH`와 `PUSH_RECEIPT_CHECK`뿐입니다. 예약 배치를 받으면 `occurredAt`과 `userProfileId` Keyset Pagination을 기준으로 사용자 500명씩 최신 대상을 계산하고, Expo API에 최대 100건씩 직접 발송합니다. `PUSH_SEND` 메시지와 별도 대상 배치 Queue는 사용하지 않습니다.

SQS Standard Queue의 중복 전달과 순서 변경을 전제로 처리합니다. 실제 알림 멱등성은 Backend의 `push_delivery`가 예정 시각의 한국 날짜, 사용자, 기기와 알림 유형을 기준으로 보장합니다.

## Queue와 DLQ

| 항목 | Main Queue | DLQ |
| --- | --- | --- |
| 이름 | `{prefix}-push-notifications` | `{prefix}-push-notifications-dlq` |
| 보관 기간 | 4일 | 14일 |
| Visibility timeout | 300초 | 해당 없음 |
| Redrive | 3회 처리 실패 뒤 DLQ | 해당 없음 |

API Task Role만 main Queue의 수신, 삭제, visibility 변경, attribute 조회와 발행 권한을 가집니다.

## Scheduler 메시지 계약

Scheduler는 다음 JSON 메시지 1건을 발행합니다.

```json
{
  "version": 1,
  "messageId": "<aws.scheduler.execution-id>",
  "messageType": "SCHEDULED_NOTIFICATION_BATCH",
  "occurredAt": "<aws.scheduler.scheduled-time>",
  "payload": {}
}
```

| 필드 | 타입 | 계약 |
| --- | --- | --- |
| `version` | number | 반드시 `1` |
| `messageId` | string | Scheduler 실행 시도 식별자 |
| `messageType` | string | 반드시 `SCHEDULED_NOTIFICATION_BATCH` |
| `occurredAt` | string | ISO-8601 UTC 시각이며 Backend에서 `Instant`로 처리 |
| `payload` | object | 현재 빈 객체이며 기준 날짜는 `occurredAt`을 `Asia/Seoul`로 변환해 계산 |

`execution-id`는 실행 시도별 식별자이므로 최종 발송 멱등성 키로 사용하지 않습니다.

Terraform에서는 context token을 `jsonencode`로 만들지 않고 raw JSON heredoc을 사용합니다. `jsonencode`가 `<`와 `>`를 Unicode escape로 바꾸면 AWS의 정확한 context token 치환 여부가 불명확해지기 때문입니다. Plan 결과와 실제 Scheduler `Target.Input`에서 두 token이 꺾쇠를 포함한 원문으로 유지되는지 확인합니다.

## Scheduler 상태와 활성화 조건

| 환경 | Prefix | 일정 | 2026-07-26 확인 상태 |
| --- | --- | --- | --- |
| develop | `develop-landit` | 매일 20시, `Asia/Seoul` | `DISABLED` |
| production | `prod-landit` | 매일 20시, `Asia/Seoul` | `DISABLED` |

Scheduler는 `cron(0 20 * * ? *)`을 사용합니다. 20시는 배치 시작 시각이며 대상 계산과 Queue 처리로 실제 발송은 수 분에 걸쳐 진행될 수 있습니다. 2026-07-26 기준 dev와 production 모두 최종 메시지 계약이 적용됐고 post-apply plan은 `No changes`였지만, 두 Scheduler는 계속 비활성 상태입니다.

활성화 전에 다음 조건을 모두 확인합니다.

1. `SCHEDULED_NOTIFICATION_BATCH`, `PUSH_RECEIPT_CHECK` Handler와 visibility 연장이 포함된 Backend를 dev에 배포합니다.
2. 500명 단위 대상 계산과 Expo 최대 100건 단위 발송 시간을 측정하고 300초 visibility 안에서 연장이 정상 동작하는지 확인합니다.
3. 두 메시지 유형을 각각 수동 발행하고, 900초 지연 Receipt, 중복 처리와 DLQ 이동 E2E를 완료합니다.
4. dev Scheduler enable plan의 변경 범위를 별도로 검토하고 승인받은 뒤 예약 실행과 실기기 E2E를 완료합니다.
5. dev 검증이 끝난 뒤 production Scheduler enable plan을 별도로 검토하고 승인받습니다.

main Queue visibility timeout은 현재 300초로 유지합니다. Consumer는 Handler가 정상 반환한 뒤 메시지를 삭제하고 예외가 발생하면 재전달받습니다. 전체 배치 시간은 `ceil(대상 사용자 수 / 500) × (페이지 일괄 조회 + 후보 계산 + Expo 최대 100건 단위 발송 시간)`입니다. 한 배치의 전체 처리 시간이 300초를 넘을 수 있으므로 Backend가 배치 시작과 각 페이지 처리 전후에 현재 메시지의 visibility를 연장하는 것이 Scheduler 활성화의 선행 조건입니다.

## API 환경변수

| 환경변수 | develop | production | 관리 방식 |
| --- | --- | --- | --- |
| `LANDIT_NOTIFICATION_CONSUMER_ENABLED` | `true` | `true` | ECS 일반 환경변수 |
| `SQS_PUSH_NOTIFICATIONS_QUEUE_URL` | Queue URL | Queue URL | Terraform output을 ECS에 주입 |
| `LANDIT_NOTIFICATION_TEST_API_ENABLED` | `true` | 주입하지 않음 | dev 전용 ECS 일반 환경변수 |
| `LANDIT_NOTIFICATION_EXPO_BASE_URL` | Backend 기본값 | Backend 기본값 | 별도 주입 불필요 |
| `LANDIT_NOTIFICATION_CONNECT_TIMEOUT` | Backend 기본값 `5s` | Backend 기본값 `5s` | 별도 주입 불필요 |
| `LANDIT_NOTIFICATION_REQUEST_TIMEOUT` | Backend 기본값 `10s` | Backend 기본값 `10s` | 별도 주입 불필요 |
| `LANDIT_NOTIFICATION_RECEIPT_DELAY_SECONDS` | Backend 기본값 `900` | Backend 기본값 `900` | 별도 주입 불필요 |
| `LANDIT_NOTIFICATION_EXPO_ACCESS_TOKEN` | 선택 | 선택 | 사용할 때만 SSM SecureString |

`LANDIT_NOTIFICATION_EXPO_ACCESS_TOKEN`은 Expo의 추가 보안을 활성화할 때만 필요합니다. 기본 Expo Push Service 호출에는 없어도 되며, 사용하기로 결정하면 일반 Terraform 변수나 문서에 값을 남기지 않고 SSM SecureString으로 주입합니다. 수신 기기별 `ExpoPushToken`은 이 서버 환경변수와 별개이며 실제 알림 발송에 필요합니다. 자세한 내용은 [Expo Push Service 추가 보안](https://docs.expo.dev/push-notifications/sending-notifications/#additional-security)을 참고합니다.

## 배포 순서

1. Queue, IAM, API task definition, Scheduler, Alarm과 최종 payload를 Scheduler 비활성 상태로 적용합니다.
2. ECS API service가 새 task definition으로 안정화됐는지 확인합니다.
3. 호환 Backend Consumer를 dev에 배포하고 두 메시지 유형의 수동·부하·실기기 E2E를 진행합니다.
4. dev Scheduler 활성화만 담긴 narrow plan을 검토하고 별도 승인 뒤 적용합니다.
5. dev 예약 실행을 검증한 뒤 production Scheduler 활성화만 담긴 narrow plan을 별도로 검토합니다.

ECS Service delete·replace, 별도 Push worker 생성, AI worker 변경과 기존 jobs Queue·DLQ 변경이 plan에 있으면 적용을 중단합니다.

## Live 검증

Queue URL은 해당 root의 Terraform output으로 확인합니다.

```bash
LAN184_ROOT=environments/prod
LAN184_PREFIX=prod-landit

AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws sqs get-queue-attributes \
  --queue-url "$(terraform -chdir=$LAN184_ROOT output -raw push_notifications_queue_url)" \
  --attribute-names VisibilityTimeout MessageRetentionPeriod RedrivePolicy ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible

AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws scheduler get-schedule \
  --name "$LAN184_PREFIX-review-reminder" \
  --query '{State:State,ScheduleExpression:ScheduleExpression,Timezone:ScheduleExpressionTimezone,Input:Target.Input}' \
  --output json

AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws cloudwatch describe-alarms \
  --alarm-names "$LAN184_PREFIX-push-notifications-backlog" "$LAN184_PREFIX-push-notifications-dlq" \
  --query 'MetricAlarms[].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold}' \
  --output table
```

running task definition에는 `SQS_PUSH_NOTIFICATIONS_QUEUE_URL`과 `LANDIT_NOTIFICATION_CONSUMER_ENABLED=true`가 있어야 합니다. develop에만 `LANDIT_NOTIFICATION_TEST_API_ENABLED=true`가 있어야 하며 production에는 없어야 합니다. `LANDIT_NOTIFICATION_EXPO_ACCESS_TOKEN`은 추가 보안을 사용하기로 한 경우에만 secret으로 주입합니다. 값 전체를 복사하지 말고 필요한 환경변수 이름과 주입 여부만 확인합니다.

## 적체와 DLQ 대응

main Queue 적체나 DLQ 메시지가 생기면 [Incident Response Runbook](Incident-Response-Runbook)에서 영향과 담당을 먼저 정합니다. 그 다음 [Troubleshooting](Troubleshooting#push-queue-적체와-dlq-발생)의 조사 순서를 따릅니다.

Queue purge, DLQ redrive, 메시지 삭제와 재처리는 상태 변경입니다. 정확한 Queue, 메시지 범위, 중복 처리 영향과 복구 방법을 확인하고 사용자 승인을 받은 뒤에만 실행합니다.

## 민감 데이터와 금지 사항

- Push token, 사용자 식별자와 message body를 문서, issue와 공용 로그에 남기지 않습니다.
- DLQ 조사는 message count, receive count, timestamp와 오류 분류부터 시작합니다.
- message body가 꼭 필요하면 승인된 제한 경로에서 최소 인원만 확인합니다.
- Queue URL과 Scheduler ARN은 secret이 아니지만 credential과 함께 출력하지 않습니다.
- 현재 Alarm에는 외부 action이 없습니다. Alarm 존재만으로 Discord나 SNS 알림이 전송된다고 가정하지 않습니다.

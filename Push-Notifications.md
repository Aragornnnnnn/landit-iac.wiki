# Push Notifications

Push 알림 인프라는 환경별 SQS Queue·DLQ, EventBridge Scheduler와 CloudWatch Alarm으로 구성됩니다. 별도 Push worker를 만들지 않고 기존 Backend API service의 Consumer가 main Queue를 처리합니다.

## 책임 범위

| 구성 | 책임 |
| --- | --- |
| Push main Queue와 DLQ | Terraform |
| Queue 소비 권한과 API 환경변수 | Terraform |
| Review reminder Scheduler | Terraform |
| Backlog·DLQ Alarm 상태 | Terraform |
| 메시지 생성, 멱등 처리와 Push 발송 | Landit Backend |
| Scheduler 활성화 결정 | dev E2E 뒤 별도 plan과 승인 |

기존 AI jobs Queue·DLQ와 AI worker는 Push 흐름에 참여하지 않습니다.

## 메시지 흐름

```mermaid
flowchart LR
    Scheduler["Daily review Scheduler"] -->|REVIEW_REMINDER_BATCH| Queue["Push main Queue"]
    API["Backend API"] -->|PUSH_RECEIPT_CHECK, 15분 지연| Queue
    Queue --> Consumer["Backend API Consumer"]
    Queue -->|3회 처리 실패| DLQ["Push DLQ"]
    Queue --> BacklogAlarm["Backlog Alarm"]
    DLQ --> DLQAlarm["DLQ Alarm"]
```

SQS Standard Queue의 중복 전달과 순서 변경을 전제로 처리합니다. Scheduler execution ID는 UUID로 가정하지 않고 문자열로 다룹니다.

## Queue와 DLQ

| 항목 | Main Queue | DLQ |
| --- | --- | --- |
| 이름 | `{prefix}-push-notifications` | `{prefix}-push-notifications-dlq` |
| 보관 기간 | 4일 | 14일 |
| Visibility timeout | 300초 | 해당 없음 |
| Redrive | 3회 처리 실패 뒤 DLQ | 해당 없음 |

API Task Role만 main Queue의 수신, 삭제, visibility 변경, attribute 조회와 발행 권한을 가집니다.

## Scheduler와 활성화 조건

| 환경 | Prefix | 일정 | 2026-07-25 확인 상태 |
| --- | --- | --- | --- |
| develop | `develop-landit` | 매일 20시, `Asia/Seoul` | `DISABLED` |
| production | `prod-landit` | 매일 20시, `Asia/Seoul` | `DISABLED` |

Scheduler는 `cron(0 20 * * ? *)`을 사용합니다. 기본값을 바꾸지 않고 환경별 enable plan으로만 활성화합니다.

활성화 전에 다음 조건을 모두 확인합니다.

1. Push Consumer가 포함된 Backend를 dev에 배포했습니다.
2. dev 수동 메시지, 15분 지연 메시지, 중복 처리와 DLQ 이동 E2E가 성공했습니다.
3. dev Scheduler enable plan의 변경 범위를 검토하고 승인받았습니다.
4. dev 예약 실행 E2E가 성공했습니다.
5. production Scheduler enable plan을 별도로 검토하고 승인받았습니다.

## 배포 순서

1. dev와 production plan에서 Queue, IAM, API task definition, Scheduler와 Alarm 변경만 포함되는지 확인합니다.
2. ECS Service delete·replace, Worker 변경과 기존 jobs Queue·DLQ 변경이 있으면 중단합니다.
3. 사용자 승인 뒤 비활성 Scheduler 상태로 인프라를 apply합니다.
4. ECS API service가 새 task definition으로 안정화됐는지 확인합니다.
5. Backend Consumer를 dev에 배포하고 E2E를 진행합니다.
6. dev와 production Scheduler는 각각 별도 enable plan과 승인을 거칩니다.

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
  --query '{State:State,ScheduleExpression:ScheduleExpression,Timezone:ScheduleExpressionTimezone}' \
  --output json

AWS_PROFILE=landit AWS_REGION=ap-northeast-2 \
  aws cloudwatch describe-alarms \
  --alarm-names "$LAN184_PREFIX-push-notifications-backlog" "$LAN184_PREFIX-push-notifications-dlq" \
  --query 'MetricAlarms[].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold}' \
  --output table
```

running task definition에는 `SQS_PUSH_NOTIFICATIONS_QUEUE_URL`과 `LANDIT_NOTIFICATION_CONSUMER_ENABLED=true`가 있어야 합니다. 값 전체를 복사하지 말고 필요한 환경변수 이름만 확인합니다.

## 적체와 DLQ 대응

main Queue 적체나 DLQ 메시지가 생기면 [Incident Response Runbook](Incident-Response-Runbook)에서 영향과 담당을 먼저 정합니다. 그 다음 [Troubleshooting](Troubleshooting#push-queue-적체와-dlq-발생)의 조사 순서를 따릅니다.

Queue purge, DLQ redrive, 메시지 삭제와 재처리는 상태 변경입니다. 정확한 Queue, 메시지 범위, 중복 처리 영향과 복구 방법을 확인하고 사용자 승인을 받은 뒤에만 실행합니다.

## 민감 데이터와 금지 사항

- Push token, 사용자 식별자와 message body를 문서, issue와 공용 로그에 남기지 않습니다.
- DLQ 조사는 message count, receive count, timestamp와 오류 분류부터 시작합니다.
- message body가 꼭 필요하면 승인된 제한 경로에서 최소 인원만 확인합니다.
- Queue URL과 Scheduler ARN은 secret이 아니지만 credential과 함께 출력하지 않습니다.
- 현재 Alarm에는 외부 action이 없습니다. Alarm 존재만으로 Discord나 SNS 알림이 전송된다고 가정하지 않습니다.

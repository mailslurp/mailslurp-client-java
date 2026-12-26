

# WebhookNewSmsPayload

NEW_SMS webhook payload. Sent to your webhook url endpoint via HTTP POST when an sms is received by the phone number that your webhook is attached to. Use the SMS ID to fetch the full SMS details.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**messageId** | **String** | Idempotent message ID. Store this ID locally or in a database to prevent message duplication. |  |
|**webhookId** | **UUID** | ID of webhook entity being triggered |  |
|**eventName** | [**EventNameEnum**](#EventNameEnum) | Name of the event type webhook is being triggered for. |  |
|**webhookName** | **String** | Name of the webhook being triggered |  [optional] |
|**smsId** | **UUID** | ID of SMS message |  |
|**userId** | **UUID** | User ID of event |  |
|**phoneNumber** | **UUID** | ID of phone number receiving SMS |  |
|**toNumber** | **String** | Recipient phone number |  |
|**fromNumber** | **String** | Sender phone number |  |
|**body** | **String** | SMS message body |  |
|**read** | **Boolean** | SMS has been read |  |
|**media** | [**List&lt;SmsMessageMediaDto&gt;**](SmsMessageMediaDto) | Media attachments for inbound MMS messages |  |



## Enum: EventNameEnum

| Name | Value |
|---- | -----|
| EMAIL_RECEIVED | &quot;EMAIL_RECEIVED&quot; |
| NEW_AI_TRANSFORM_RESULT | &quot;NEW_AI_TRANSFORM_RESULT&quot; |
| NEW_EMAIL | &quot;NEW_EMAIL&quot; |
| NEW_CONTACT | &quot;NEW_CONTACT&quot; |
| NEW_ATTACHMENT | &quot;NEW_ATTACHMENT&quot; |
| EMAIL_OPENED | &quot;EMAIL_OPENED&quot; |
| EMAIL_READ | &quot;EMAIL_READ&quot; |
| DELIVERY_STATUS | &quot;DELIVERY_STATUS&quot; |
| BOUNCE | &quot;BOUNCE&quot; |
| BOUNCE_RECIPIENT | &quot;BOUNCE_RECIPIENT&quot; |
| NEW_SMS | &quot;NEW_SMS&quot; |
| NEW_GUEST_USER | &quot;NEW_GUEST_USER&quot; |
| TRACKED_EMAIL_OPENED | &quot;TRACKED_EMAIL_OPENED&quot; |
| TRACKED_LINK_CLICKED | &quot;TRACKED_LINK_CLICKED&quot; |
| TRACKED_EMAIL_REPLIED | &quot;TRACKED_EMAIL_REPLIED&quot; |
| DEVICE_PREVIEW_COMPLETED | &quot;DEVICE_PREVIEW_COMPLETED&quot; |
| DEVICE_PREVIEW_REVIEWED | &quot;DEVICE_PREVIEW_REVIEWED&quot; |
| INBOX_PLACEMENT_COMPLETED | &quot;INBOX_PLACEMENT_COMPLETED&quot; |




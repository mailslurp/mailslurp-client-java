

# WebhookProjection

Representation of a webhook

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**eventName** | [**EventNameEnum**](#EventNameEnum) |  |  [optional] |
|**password** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**url** | **String** |  |  |
|**username** | **String** |  |  [optional] |
|**userId** | **UUID** |  |  |
|**inboxId** | **UUID** |  |  [optional] |
|**enabled** | **Boolean** |  |  [optional] |
|**updatedAt** | **OffsetDateTime** |  |  |
|**aiTransformerId** | **UUID** |  |  [optional] |
|**phoneNumberId** | **UUID** |  |  [optional] |
|**aiTransformId** | **UUID** |  |  [optional] |
|**healthStatus** | [**HealthStatusEnum**](#HealthStatusEnum) |  |  [optional] |
|**name** | **String** |  |  [optional] |
|**id** | **UUID** |  |  |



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



## Enum: HealthStatusEnum

| Name | Value |
|---- | -----|
| HEALTHY | &quot;HEALTHY&quot; |
| UNHEALTHY | &quot;UNHEALTHY&quot; |




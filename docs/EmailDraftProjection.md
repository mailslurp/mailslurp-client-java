

# EmailDraftProjection

Compact email draft representation for list endpoints.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**from** | **String** |  |  [optional] |
|**recipients** | [**EmailRecipients**](EmailRecipients) |  |  [optional] |
|**attachments** | **List&lt;String&gt;** |  |  [optional] |
|**subject** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**userId** | **UUID** |  |  |
|**inboxId** | **UUID** |  |  |
|**to** | **List&lt;String&gt;** |  |  [optional] |
|**textExcerpt** | **String** |  |  [optional] |
|**bodyExcerpt** | **String** |  |  [optional] |
|**cc** | **List&lt;String&gt;** |  |  [optional] |
|**bcc** | **List&lt;String&gt;** |  |  [optional] |
|**updatedAt** | **OffsetDateTime** |  |  |
|**sender** | [**Sender**](Sender) |  |  [optional] |
|**id** | **UUID** |  |  |




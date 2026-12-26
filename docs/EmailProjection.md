

# EmailProjection

A compact representation of a full email. Used in list endpoints to keep response sizes low. Body and attachments are not included. To get all fields of the email use the `getEmail` method with the email projection's ID. See `EmailDto` for documentation on projection properties.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**from** | **String** |  |  |
|**threadId** | **UUID** |  |  [optional] |
|**recipients** | [**EmailRecipients**](EmailRecipients) |  |  [optional] |
|**attachments** | **List&lt;String&gt;** |  |  [optional] |
|**read** | **Boolean** |  |  |
|**subject** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**inboxId** | **UUID** |  |  |
|**to** | **List&lt;String&gt;** |  |  |
|**favourite** | **Boolean** |  |  [optional] |
|**domainId** | **UUID** |  |  [optional] |
|**textExcerpt** | **String** |  |  [optional] |
|**bodyExcerpt** | **String** |  |  [optional] |
|**cc** | **List&lt;String&gt;** |  |  [optional] |
|**bcc** | **List&lt;String&gt;** |  |  [optional] |
|**messageId** | **String** |  |  [optional] |
|**inReplyTo** | **String** |  |  [optional] |
|**sizeBytes** | **Long** |  |  [optional] |
|**sender** | [**Sender**](Sender) |  |  [optional] |
|**bodyPartContentTypes** | **List&lt;String&gt;** |  |  [optional] |
|**bodyMD5Hash** | **String** |  |  [optional] |
|**plusAddress** | **UUID** |  |  [optional] |
|**imapUid** | **Long** |  |  [optional] |
|**teamAccess** | **Boolean** |  |  |
|**id** | **UUID** |  |  |




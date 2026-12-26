

# EmailThreadProjection

An email thread is a message thread created for a email based on Message-ID, In-Reply-To, and References headers

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**from** | **String** | From sender |  [optional] |
|**recipients** | [**EmailRecipientsProjection**](EmailRecipientsProjection) |  |  [optional] |
|**subject** | **String** | Thread topic subject |  [optional] |
|**createdAt** | **OffsetDateTime** | Created at DateTime |  |
|**userId** | **UUID** | User ID |  |
|**inboxId** | **UUID** | Inbox ID |  [optional] |
|**to** | **List&lt;String&gt;** | To recipients |  |
|**cc** | **List&lt;String&gt;** | CC recipients |  [optional] |
|**bcc** | **List&lt;String&gt;** | BCC recipients |  [optional] |
|**updatedAt** | **OffsetDateTime** | Updated at DateTime |  |
|**sender** | [**SenderProjection**](SenderProjection) |  |  [optional] |
|**lastCreatedAt** | **OffsetDateTime** | Last email created time |  [optional] |
|**hasAttachments** | **Boolean** | Has attachments |  |
|**unread** | **Boolean** | Has unread |  |
|**lastSender** | [**SenderProjection**](SenderProjection) |  |  [optional] |
|**lastFrom** | **String** | Last sender |  [optional] |
|**messageCount** | **Integer** | Number of messages in the thread |  |
|**lastBodyExcerpt** | **String** | Last body excerpt |  [optional] |
|**lastTextExcerpt** | **String** | Last text excerpt |  [optional] |
|**id** | **UUID** | ID of email thread |  |




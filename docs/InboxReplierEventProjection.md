

# InboxReplierEventProjection

Inbox replier event

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**recipients** | **List&lt;String&gt;** |  |  [optional] |
|**emailId** | **UUID** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**userId** | **UUID** |  |  [optional] |
|**inboxId** | **UUID** |  |  [optional] |
|**sentId** | **UUID** |  |  [optional] |
|**replierId** | **UUID** |  |  [optional] |
|**message** | **String** |  |  [optional] |
|**id** | **UUID** |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| SUCCESS | &quot;SUCCESS&quot; |
| FAILURE | &quot;FAILURE&quot; |




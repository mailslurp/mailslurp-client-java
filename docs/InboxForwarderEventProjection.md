

# InboxForwarderEventProjection

Inbox forwarder event

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**emailId** | **UUID** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**userId** | **UUID** |  |  [optional] |
|**inboxId** | **UUID** |  |  [optional] |
|**sentId** | **UUID** |  |  [optional] |
|**forwarderId** | **UUID** |  |  [optional] |
|**message** | **String** |  |  [optional] |
|**id** | **UUID** |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| SUCCESS | &quot;SUCCESS&quot; |
| FAILURE | &quot;FAILURE&quot; |






# TrackedEmailDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **UUID** |  |  |
|**batchId** | **UUID** |  |  |
|**recipient** | **String** |  |  |
|**externalId** | **String** |  |  [optional] |
|**campaign** | **String** |  |  [optional] |
|**tags** | **List&lt;String&gt;** |  |  |
|**metadata** | **Map&lt;String, String&gt;** |  |  |
|**inboxId** | **UUID** |  |  [optional] |
|**trackOpens** | **Boolean** |  |  |
|**trackClicks** | **Boolean** |  |  |
|**state** | [**StateEnum**](#StateEnum) | Highest engagement reached by a tracked email |  |
|**openCount** | **Long** |  |  |
|**humanOpenCount** | **Long** |  |  |
|**clickCount** | **Long** |  |  |
|**firstOpenAt** | **OffsetDateTime** |  |  [optional] |
|**firstHumanOpenAt** | **OffsetDateTime** |  |  [optional] |
|**lastOpenAt** | **OffsetDateTime** |  |  [optional] |
|**firstClickAt** | **OffsetDateTime** |  |  [optional] |
|**repliedAt** | **OffsetDateTime** |  |  [optional] |
|**stoppedAt** | **OffsetDateTime** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |



## Enum: StateEnum

| Name | Value |
|---- | -----|
| NOT_OPENED | &quot;NOT_OPENED&quot; |
| MACHINE_OPENED | &quot;MACHINE_OPENED&quot; |
| OPENED | &quot;OPENED&quot; |
| CLICKED | &quot;CLICKED&quot; |
| REPLIED | &quot;REPLIED&quot; |




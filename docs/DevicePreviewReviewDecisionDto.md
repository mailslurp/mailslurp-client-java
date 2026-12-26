

# DevicePreviewReviewDecisionDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **UUID** |  |  |
|**runId** | **UUID** |  |  |
|**decision** | [**DecisionEnum**](#DecisionEnum) |  |  |
|**actorSource** | [**ActorSourceEnum**](#ActorSourceEnum) |  |  |
|**actorDisplayName** | **String** |  |  [optional] |
|**actorUserId** | **UUID** |  |  [optional] |
|**comment** | **String** |  |  [optional] |
|**targetId** | **UUID** |  |  [optional] |
|**targetLabel** | **String** |  |  [optional] |
|**feedbackId** | **UUID** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |



## Enum: DecisionEnum

| Name | Value |
|---- | -----|
| APPROVED | &quot;APPROVED&quot; |
| CHANGES_REQUESTED | &quot;CHANGES_REQUESTED&quot; |



## Enum: ActorSourceEnum

| Name | Value |
|---- | -----|
| APP | &quot;APP&quot; |
| SLACK | &quot;SLACK&quot; |
| TEAMS | &quot;TEAMS&quot; |
| SHARE_LINK | &quot;SHARE_LINK&quot; |




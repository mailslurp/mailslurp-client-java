

# DevicePreviewReviewSummaryDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**runId** | **UUID** |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**latest** | [**DevicePreviewReviewDecisionDto**](DevicePreviewReviewDecisionDto) |  |  [optional] |
|**history** | [**List&lt;DevicePreviewReviewDecisionDto&gt;**](DevicePreviewReviewDecisionDto) |  |  |
|**resolvedIds** | **List&lt;UUID&gt;** | Requests marked resolved by the team |  |
|**dismissedIds** | **List&lt;UUID&gt;** | Requests dismissed only by the current caller |  |
|**slackUpdated** | **Boolean** | False if the review was saved but Slack needs a retry |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;PENDING&quot; |
| APPROVED | &quot;APPROVED&quot; |
| CHANGES_REQUESTED | &quot;CHANGES_REQUESTED&quot; |






# TrackingBatchDto

One create call: its shared links, template and engagement so far

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **UUID** |  |  |
|**campaign** | **String** |  |  [optional] |
|**tags** | **List&lt;String&gt;** |  |  |
|**metadata** | **Map&lt;String, String&gt;** |  |  |
|**subject** | **String** |  |  [optional] |
|**output** | [**OutputEnum**](#OutputEnum) | How tracked HTML is returned |  |
|**trackOpens** | **Boolean** |  |  |
|**trackClicks** | **Boolean** |  |  |
|**trackingHost** | **String** |  |  |
|**recipientCount** | **Integer** | Recipients when the batch was created, including any since deleted |  |
|**links** | [**List&lt;TrackedLinkDto&gt;**](TrackedLinkDto) |  |  |
|**htmlTemplate** | **String** | Instrumented HTML containing {{mailslurp_tracking_token}}, when HTML was given |  [optional] |
|**textTemplate** | **String** |  |  [optional] |
|**engagement** | [**TrackingSummaryRowDto**](TrackingSummaryRowDto) |  |  |
|**createdAt** | **OffsetDateTime** |  |  |



## Enum: OutputEnum

| Name | Value |
|---- | -----|
| PER_RECIPIENT | &quot;PER_RECIPIENT&quot; |
| TEMPLATE | &quot;TEMPLATE&quot; |
| URLS_ONLY | &quot;URLS_ONLY&quot; |






# CreateTrackedEmailsResult


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**batchId** | **UUID** |  |  |
|**trackingHost** | **String** |  |  |
|**links** | [**List&lt;TrackedLinkDto&gt;**](TrackedLinkDto) |  |  |
|**untrackedLinks** | [**List&lt;UntrackedLinkDto&gt;**](UntrackedLinkDto) |  |  |
|**htmlTemplate** | **String** | Template output only: HTML containing {{mailslurp_tracking_token}} |  [optional] |
|**textTemplate** | **String** |  |  [optional] |
|**emails** | [**List&lt;CreatedTrackedEmailDto&gt;**](CreatedTrackedEmailDto) |  |  |
|**usage** | [**EmailTrackingUsageDto**](EmailTrackingUsageDto) |  |  [optional] |




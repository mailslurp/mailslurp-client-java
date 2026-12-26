

# TrackingSummaryRowDto

Engagement for one group of tracked emails

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**key** | **String** | Campaign, tag, batch id or UTC day; null for emails without a campaign |  [optional] |
|**tracked** | **Long** |  |  |
|**anyOpened** | **Long** | Opened by anything, including Apple privacy preloads and scanners |  |
|**humanOpened** | **Long** | Opened in a way that looks like a person |  |
|**clicked** | **Long** | Clicked by something other than a security scanner |  |
|**replied** | **Long** |  |  |
|**humanOpenRate** | **Double** |  |  |
|**clickRate** | **Double** |  |  |
|**replyRate** | **Double** |  |  |






# TrackingClientReportDto

Observed image fetch and click-device signals on a sample of a campaign's tracked messages.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**campaign** | **String** |  |  |
|**since** | **OffsetDateTime** |  |  |
|**before** | **OffsetDateTime** |  |  |
|**sampledMessages** | **Integer** |  |  |
|**truncated** | **Boolean** |  |  |
|**images** | [**TrackingSignalCountsDto**](TrackingSignalCountsDto) |  |  |
|**clicks** | [**TrackingSignalCountsDto**](TrackingSignalCountsDto) |  |  |




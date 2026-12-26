

# EmailTrackingUsageDto

Tracked emails used against this period's allowance

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**periodStart** | **OffsetDateTime** |  |  [optional] |
|**periodEnd** | **OffsetDateTime** |  |  [optional] |
|**included** | **Long** |  |  |
|**used** | **Long** |  |  |
|**remainingIncluded** | **Long** |  |  |
|**overageEnabled** | **Boolean** | Whether tracked emails beyond the allowance are billed rather than refused |  |
|**overageThisPeriod** | **Long** |  |  |
|**warning** | **String** | A warning at 80% and 100% of the allowance, and at 90% of a spend cap |  [optional] |
|**spendCap** | [**TrackingSpendCapDto**](TrackingSpendCapDto) |  |  [optional] |




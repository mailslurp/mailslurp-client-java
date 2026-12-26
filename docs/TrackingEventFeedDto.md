

# TrackingEventFeedDto

A page of an account's tracking events in time order. Persist nextCursor and pass it back to continue.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**events** | [**List&lt;TrackingEventDto&gt;**](TrackingEventDto) |  |  |
|**nextCursor** | **String** | Opaque position to continue from. Always returned, even when no events were found. |  |




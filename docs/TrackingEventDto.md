

# TrackingEventDto

One open or click on a tracked email

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**eventId** | **String** |  |  |
|**trackedEmailId** | **UUID** |  |  |
|**type** | **String** | OPEN or CLICK |  |
|**linkIndex** | **Integer** |  |  [optional] |
|**linkUrl** | **String** |  |  [optional] |
|**occurredAt** | **OffsetDateTime** |  |  |
|**classification** | **String** | HUMAN, APPLE_PRIVACY_PREFETCH, SECURITY_SCANNER, PREFETCH or UNKNOWN |  |
|**client** | **String** | GMAIL, APPLE_MAIL, OUTLOOK, YAHOO or OTHER |  |
|**humanLikely** | **Boolean** | Opens are signals, not proof: true when the event looks like a person |  |




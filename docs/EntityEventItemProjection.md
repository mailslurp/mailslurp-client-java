

# EntityEventItemProjection


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**severity** | [**SeverityEnum**](#SeverityEnum) |  |  |
|**eventType** | [**EventTypeEnum**](#EventTypeEnum) |  |  |
|**inboxId** | **UUID** |  |  [optional] |
|**phoneId** | **UUID** |  |  [optional] |
|**id** | **UUID** |  |  |



## Enum: SeverityEnum

| Name | Value |
|---- | -----|
| INFO | &quot;INFO&quot; |
| SUCCESS | &quot;SUCCESS&quot; |
| WARNING | &quot;WARNING&quot; |
| DANGER | &quot;DANGER&quot; |



## Enum: EventTypeEnum

| Name | Value |
|---- | -----|
| WEBHOOK_EVENT | &quot;WEBHOOK_EVENT&quot; |
| INBOX_FORWARDER_EVENT | &quot;INBOX_FORWARDER_EVENT&quot; |
| INBOX_REPLIER_EVENT | &quot;INBOX_REPLIER_EVENT&quot; |
| INBOX_RULESET_EVENT | &quot;INBOX_RULESET_EVENT&quot; |
| ALIAS_EVENT | &quot;ALIAS_EVENT&quot; |




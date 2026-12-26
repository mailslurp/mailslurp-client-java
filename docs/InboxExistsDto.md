

# InboxExistsDto

Result of email exists query

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**exists** | **Boolean** |  |  |
|**softBounce** | **Boolean** | Inbox is full or simulating a soft bounce via inbox replier or rulesets |  [optional] |
|**hardBounce** | **Boolean** | Inbox is blocking receiving emails or simulating a hard bounce via inbox replier or rulesets |  [optional] |
|**simulationAction** | [**SimulationActionEnum**](#SimulationActionEnum) | Selected SMTP bounce simulation action, if any |  [optional] |



## Enum: SimulationActionEnum

| Name | Value |
|---- | -----|
| BLOCK | &quot;BLOCK&quot; |
| ALLOW | &quot;ALLOW&quot; |
| FILTER_REMOVE | &quot;FILTER_REMOVE&quot; |
| BOUNCE_SOFT | &quot;BOUNCE_SOFT&quot; |
| BOUNCE_HARD | &quot;BOUNCE_HARD&quot; |
| BOUNCE_MAILBOX_FULL | &quot;BOUNCE_MAILBOX_FULL&quot; |
| BOUNCE_POLICY_REJECTED | &quot;BOUNCE_POLICY_REJECTED&quot; |
| BOUNCE_MESSAGE_TOO_LARGE | &quot;BOUNCE_MESSAGE_TOO_LARGE&quot; |
| BOUNCE_TEMPORARILY_UNAVAILABLE | &quot;BOUNCE_TEMPORARILY_UNAVAILABLE&quot; |




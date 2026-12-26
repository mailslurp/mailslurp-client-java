

# EmailAuditUrlIssue

A single URL issue discovered during email audit checks

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **String** |  |  |
|**statusCode** | **Integer** | HTTP status the server returned. Null when no request was made or no response arrived. |  [optional] |
|**message** | **String** |  |  |
|**kind** | [**KindEnum**](#KindEnum) | What an email audit found for a link or image address |  [optional] |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| BROKEN | &quot;BROKEN&quot; |
| PLACEHOLDER | &quot;PLACEHOLDER&quot; |
| NOT_CHECKED | &quot;NOT_CHECKED&quot; |
| NOT_VERIFIED | &quot;NOT_VERIFIED&quot; |




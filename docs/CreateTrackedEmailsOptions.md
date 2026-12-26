

# CreateTrackedEmailsOptions

Instrument an email for open and click tracking. MailSlurp does not send it: send the returned HTML with any email service.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**html** | **String** | Email HTML to instrument. Omit to receive tracking URLs only. |  [optional] |
|**text** | **String** | Optional plain-text part; its URLs are rewritten too |  [optional] |
|**subject** | **String** |  |  [optional] |
|**recipients** | [**List&lt;TrackedEmailRecipientOptions&gt;**](TrackedEmailRecipientOptions) |  |  |
|**campaign** | **String** |  |  [optional] |
|**tags** | **List&lt;String&gt;** |  |  [optional] |
|**metadata** | **Map&lt;String, String&gt;** | Metadata returned on every event for every recipient |  [optional] |
|**trackOpens** | **Boolean** |  |  [optional] |
|**trackClicks** | **Boolean** |  |  [optional] |
|**excludeUrlPatterns** | **List&lt;String&gt;** | Glob patterns of URLs to leave untracked, for example *unsubscribe* |  [optional] |
|**output** | [**OutputEnum**](#OutputEnum) | How tracked HTML is returned |  [optional] |
|**inboxId** | **UUID** | MailSlurp inbox that sends this email, for reply matching |  [optional] |
|**messageId** | **String** | RFC Message-ID the sender will use, for reply matching |  [optional] |



## Enum: OutputEnum

| Name | Value |
|---- | -----|
| PER_RECIPIENT | &quot;PER_RECIPIENT&quot; |
| TEMPLATE | &quot;TEMPLATE&quot; |
| URLS_ONLY | &quot;URLS_ONLY&quot; |




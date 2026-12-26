

# MessageMime

MIME leaves in wire order. Envelope is present only for recorded SMTP submissions.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**parts** | [**List&lt;MessageMimePart&gt;**](MessageMimePart) |  |  |
|**envelope** | [**MessageEnvelope**](MessageEnvelope) |  |  [optional] |
|**visibleRecipients** | **List&lt;String&gt;** | Addresses in the original To and Cc headers |  |




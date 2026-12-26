

# EmailAuditAnalysisResult

Combined email audit analysis across validation, client support, links, and images

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**contentReview** | [**List&lt;EmailAuditCheck&gt;**](EmailAuditCheck) | Versioned static accessibility, unresolved template, and compliance review checks. Null on historical audits that did not run these checks. |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | Health status for a one-shot email audit |  |
|**healthScore** | **Integer** |  |  |
|**totalChecks** | **Integer** |  |  |
|**passingChecks** | **Integer** |  |  |
|**failingChecks** | **Integer** |  |  |
|**detectedLinks** | **Integer** |  |  |
|**checkedLinks** | **Integer** |  |  |
|**detectedImages** | **Integer** |  |  |
|**checkedImages** | **Integer** |  |  |
|**linkIssueCount** | **Integer** |  |  |
|**imageIssueCount** | **Integer** |  |  |
|**spellingIssueCount** | **Integer** |  |  |
|**brokenLinks** | [**List&lt;EmailAuditUrlIssue&gt;**](EmailAuditUrlIssue) | Links a reader can&#39;t open, including placeholder links that go nowhere. Each occurrence is listed. |  |
|**brokenImages** | [**List&lt;EmailAuditUrlIssue&gt;**](EmailAuditUrlIssue) | Images that won&#39;t load. Each occurrence is listed. |  |
|**spellingIssues** | [**List&lt;EmailAuditSpellingIssue&gt;**](EmailAuditSpellingIssue) |  |  |
|**uncheckedLinks** | [**List&lt;EmailAuditUrlIssue&gt;**](EmailAuditUrlIssue) | Links that weren&#39;t requested, or whose site refused or didn&#39;t answer the check, with the reason. They are not counted as broken. Each occurrence is listed. |  |
|**uncheckedImages** | [**List&lt;EmailAuditUrlIssue&gt;**](EmailAuditUrlIssue) | Images that weren&#39;t requested, or whose server refused or didn&#39;t answer the check, with the reason. They are not counted as broken. |  |
|**compatibilityWarningCount** | **Integer** |  |  |
|**compatibilityNotSupportedCount** | **Integer** |  |  |
|**compatibilityUnknownCount** | **Integer** |  |  |
|**featureSupport** | [**EmailFeatureSupportResult**](EmailFeatureSupportResult) |  |  [optional] |
|**htmlErrorCount** | **Integer** |  |  |
|**htmlWarningCount** | **Integer** |  |  |
|**htmlInfoCount** | **Integer** |  |  |
|**htmlValidation** | [**HTMLValidationResult**](HTMLValidationResult) |  |  [optional] |
|**reputationFailureCount** | **Integer** |  |  |
|**attachmentMentionIssueCount** | **Integer** |  |  |
|**externalCheckSkippedCount** | **Integer** |  |  |
|**insights** | **List&lt;String&gt;** |  |  |
|**errorMessage** | **String** |  |  [optional] |
|**spamVerdict** | **String** | Spam verdict supplied by the source mail receiver |  [optional] |
|**virusVerdict** | **String** | Virus verdict supplied by the source mail receiver |  [optional] |
|**spfVerdict** | **String** | SPF verdict supplied by the source mail receiver |  [optional] |
|**dkimVerdict** | **String** | DKIM verdict supplied by the source mail receiver |  [optional] |
|**dmarcVerdict** | **String** | DMARC verdict supplied by the source mail receiver |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| HEALTHY | &quot;HEALTHY&quot; |
| WARNING | &quot;WARNING&quot; |
| FAILED | &quot;FAILED&quot; |




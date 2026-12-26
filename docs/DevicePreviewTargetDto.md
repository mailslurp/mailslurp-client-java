

# DevicePreviewTargetDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **UUID** |  |  |
|**runId** | **UUID** |  |  |
|**creditCost** | **Long** |  |  |
|**provider** | **String** |  |  [optional] |
|**clientProfile** | **String** |  |  [optional] |
|**deviceType** | **String** |  |  [optional] |
|**browserFamily** | **String** |  |  [optional] |
|**platform** | **String** |  |  [optional] |
|**colorScheme** | **String** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**failureCode** | **String** |  |  [optional] |
|**primaryScreenshotId** | **UUID** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**updatedAt** | **OffsetDateTime** |  |  |
|**captures** | [**List&lt;DevicePreviewTargetCaptureDto&gt;**](DevicePreviewTargetCaptureDto) | Extra captures for this target, such as the inbox list. Null when the run did not request any. The target status and primary screenshot always describe the opened email. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| WAITING | &quot;WAITING&quot; |
| READY_TO_CAPTURE | &quot;READY_TO_CAPTURE&quot; |
| CAPTURING | &quot;CAPTURING&quot; |
| READY | &quot;READY&quot; |
| FAILED | &quot;FAILED&quot; |
| NEEDS_INTERVENTION | &quot;NEEDS_INTERVENTION&quot; |
| TIMED_OUT | &quot;TIMED_OUT&quot; |
| SKIPPED_OFFLINE | &quot;SKIPPED_OFFLINE&quot; |
| SETUP_REQUIRED | &quot;SETUP_REQUIRED&quot; |






# DevicePreviewTargetCaptureDto

Extra captures for this target, such as the inbox list. Null when the run did not request any. The target status and primary screenshot always describe the opened email.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**variant** | **String** | Capture variant, for example inbox_list. |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**failureCode** | **String** |  |  [optional] |
|**screenshotId** | **UUID** | Screenshot for this capture once it is READY. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;PENDING&quot; |
| READY | &quot;READY&quot; |
| FAILED | &quot;FAILED&quot; |
| UNSUPPORTED | &quot;UNSUPPORTED&quot; |
| SKIPPED | &quot;SKIPPED&quot; |




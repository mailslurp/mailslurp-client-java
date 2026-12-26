

# DevicePreviewScreenshotObservationsDto

What the capture recorded, for inbox list screenshots.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**surface** | **String** | Captured surface, for example INBOX_LIST. |  [optional] |
|**identityVerified** | **Boolean** | True when the captured row was matched to the test email before capture. |  [optional] |
|**identityMatchedBy** | **String** |  |  [optional] |
|**capturedBeforeOpen** | **Boolean** |  |  [optional] |
|**otherRowsMasked** | **Boolean** | True when other messages in the list were masked. |  [optional] |
|**targetRow** | [**DevicePreviewRectDto**](DevicePreviewRectDto) |  |  [optional] |
|**rowText** | **String** | Text read from the email&#39;s row. |  [optional] |
|**textSource** | **String** | How rowText was read, for example ACCESSIBILITY. |  [optional] |
|**subjectVisibleCharacters** | **Integer** |  |  [optional] |
|**previewVisibleCharacters** | **Integer** |  |  [optional] |




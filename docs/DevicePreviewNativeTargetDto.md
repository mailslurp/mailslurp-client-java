

# DevicePreviewNativeTargetDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**target** | **String** |  |  |
|**baseTarget** | **String** |  |  |
|**provider** | **String** |  |  [optional] |
|**client** | **String** |  |  |
|**surface** | **String** |  |  |
|**platform** | **String** |  |  |
|**formFactor** | **String** |  |  |
|**engine** | **String** |  |  |
|**appearance** | **String** |  |  |
|**creditCost** | **Long** |  |  |
|**tier** | [**TierEnum**](#TierEnum) |  |  |
|**timeoutSeconds** | **Long** |  |  |
|**supportedCaptures** | **List&lt;String&gt;** | Captures this target supports, for example message_open and inbox_list. |  [optional] |



## Enum: TierEnum

| Name | Value |
|---- | -----|
| STANDARD | &quot;STANDARD&quot; |
| PREMIUM | &quot;PREMIUM&quot; |




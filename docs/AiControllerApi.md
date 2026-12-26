# AiControllerApi

All URIs are relative to *https://java.api.mailslurp.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**assertAIMessage**](AiControllerApi#assertAIMessage) | **POST** /ai/messages/assert | Check named natural-language assertions against an existing email or SMS |
| [**createTransformer**](AiControllerApi#createTransformer) | **POST** /ai/transformer | Create a transformer for reuse in automations |
| [**createTransformerMappings**](AiControllerApi#createTransformerMappings) | **POST** /ai/transformer/mappings | Create transformer mapping |
| [**deleteAllTransformerMappings**](AiControllerApi#deleteAllTransformerMappings) | **DELETE** /ai/transformer/mappings | Delete all transformer mapping |
| [**deleteTransformer**](AiControllerApi#deleteTransformer) | **DELETE** /ai/transformer/{id} | Delete a transformer |
| [**deleteTransformerMapping**](AiControllerApi#deleteTransformerMapping) | **DELETE** /ai/transformer/mappings/{id} | Delete transformer mapping |
| [**deleteTransformerResult**](AiControllerApi#deleteTransformerResult) | **DELETE** /ai/transformer/results/{id} | Delete a transformer result |
| [**deleteTransformerResults**](AiControllerApi#deleteTransformerResults) | **DELETE** /ai/transformer/results | Delete transformer results |
| [**deleteTransformers**](AiControllerApi#deleteTransformers) | **DELETE** /ai/transformer | Delete all transformers |
| [**exportTransformerResults**](AiControllerApi#exportTransformerResults) | **POST** /ai/transformer/results/export | Export transformer results |
| [**extractAIMessage**](AiControllerApi#extractAIMessage) | **POST** /ai/messages/extract | Extract schema-validated data from an existing email or SMS with verified source evidence |
| [**generateStructuredContentFromAttachment**](AiControllerApi#generateStructuredContentFromAttachment) | **POST** /ai/structured-content/attachment | Generate structured content for an attachment |
| [**generateStructuredContentFromEmail**](AiControllerApi#generateStructuredContentFromEmail) | **POST** /ai/structured-content/email | Generate structured content for an email |
| [**generateStructuredContentFromSms**](AiControllerApi#generateStructuredContentFromSms) | **POST** /ai/structured-content/sms | Generate structured content for a TXT message |
| [**getAIMessageModels**](AiControllerApi#getAIMessageModels) | **GET** /ai/models | List supported message-testing AI models |
| [**getExportTransformerResultsJob**](AiControllerApi#getExportTransformerResultsJob) | **POST** /ai/transformer/results/export/{id} | Get export transformer results job |
| [**getTransformer**](AiControllerApi#getTransformer) | **GET** /ai/transformer/{id} | Get a transformer |
| [**getTransformerMapping**](AiControllerApi#getTransformerMapping) | **GET** /ai/transformer/mappings/{id} | Get transformer mapping |
| [**getTransformerMappings**](AiControllerApi#getTransformerMappings) | **GET** /ai/transformer/mappings | Get transformer mappings |
| [**getTransformerResult**](AiControllerApi#getTransformerResult) | **GET** /ai/transformer/results/{id} | Get transformer result |
| [**getTransformerResults**](AiControllerApi#getTransformerResults) | **GET** /ai/transformer/results | Get transformer results |
| [**getTransformerResultsTable**](AiControllerApi#getTransformerResultsTable) | **GET** /ai/transformer/results/table | Get transformer results table |
| [**getTransformers**](AiControllerApi#getTransformers) | **GET** /ai/transformer | List transformers |
| [**invokeTransformer**](AiControllerApi#invokeTransformer) | **POST** /ai/transformer/invoke | Invoke a transformer |
| [**testTransformerMappingMatch**](AiControllerApi#testTransformerMappingMatch) | **POST** /ai/transformer/mappings/{id}/match | Test transformer mapping match result |
| [**updateTransformer**](AiControllerApi#updateTransformer) | **PUT** /ai/transformer/{id} | Replace a saved transformer definition |
| [**validateStructuredOutputSchema**](AiControllerApi#validateStructuredOutputSchema) | **POST** /ai/structured-content/validate | Validate structured content schema |
| [**waitForAIMessage**](AiControllerApi#waitForAIMessage) | **POST** /ai/messages/wait | Find a message across explicit inboxes or phones, then assert and extract from that same message |
| [**waitForAIMessages**](AiControllerApi#waitForAIMessages) | **POST** /ai/messages/wait-all | Wait for all named email and SMS expectations under one shared deadline and AI token budget |


<a id="assertAIMessage"></a>
# **assertAIMessage**
> AIMessageResult assertAIMessage(assertAIMessageOptions).idempotencyKey(idempotencyKey).execute();

Check named natural-language assertions against an existing email or SMS

Check named natural-language assertions against an existing email or SMS. Returns PASS, FAIL, INCONCLUSIVE or a distinct operational status. Idempotency-Key enables 15-minute retry deduplication; reuse it only for an identical logical request.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    AssertAIMessageOptions assertAIMessageOptions = new AssertAIMessageOptions(); // AssertAIMessageOptions | 
    String idempotencyKey = "idempotencyKey_example"; // String | 
    try {
      AIMessageResult result = apiInstance.assertAIMessage(assertAIMessageOptions)
            .idempotencyKey(idempotencyKey)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#assertAIMessage");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **assertAIMessageOptions** | [**AssertAIMessageOptions**](AssertAIMessageOptions)|  | |
| **idempotencyKey** | **String**|  | [optional] |

### Return type

[**AIMessageResult**](AIMessageResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="createTransformer"></a>
# **createTransformer**
> AITransformDto createTransformer(aiTransformCreateOptions).execute();

Create a transformer for reuse in automations

Save an AI transform instructions and schema for use with webhooks and automations

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    AITransformCreateOptions aiTransformCreateOptions = new AITransformCreateOptions(); // AITransformCreateOptions | 
    try {
      AITransformDto result = apiInstance.createTransformer(aiTransformCreateOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#createTransformer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **aiTransformCreateOptions** | [**AITransformCreateOptions**](AITransformCreateOptions)|  | |

### Return type

[**AITransformDto**](AITransformDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="createTransformerMappings"></a>
# **createTransformerMappings**
> AITransformMappingDto createTransformerMappings(createAITransformerMappingOptions).execute();

Create transformer mapping

Create AI transformer mappings to other entities

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    CreateAITransformerMappingOptions createAITransformerMappingOptions = new CreateAITransformerMappingOptions(); // CreateAITransformerMappingOptions | 
    try {
      AITransformMappingDto result = apiInstance.createTransformerMappings(createAITransformerMappingOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#createTransformerMappings");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **createAITransformerMappingOptions** | [**CreateAITransformerMappingOptions**](CreateAITransformerMappingOptions)|  | |

### Return type

[**AITransformMappingDto**](AITransformMappingDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="deleteAllTransformerMappings"></a>
# **deleteAllTransformerMappings**
> deleteAllTransformerMappings().execute();

Delete all transformer mapping

Delete all AI transformer mappings

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    try {
      apiInstance.deleteAllTransformerMappings()
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#deleteAllTransformerMappings");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |

<a id="deleteTransformer"></a>
# **deleteTransformer**
> deleteTransformer(id).execute();

Delete a transformer

Delete an AI transformer and schemas by ID

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      apiInstance.deleteTransformer(id)
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#deleteTransformer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**|  | |

### Return type

null (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |

<a id="deleteTransformerMapping"></a>
# **deleteTransformerMapping**
> deleteTransformerMapping(id).execute();

Delete transformer mapping

Delete an AI transformer mapping

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | ID of transform mapping
    try {
      apiInstance.deleteTransformerMapping(id)
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#deleteTransformerMapping");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**| ID of transform mapping | |

### Return type

null (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |

<a id="deleteTransformerResult"></a>
# **deleteTransformerResult**
> deleteTransformerResult(id).execute();

Delete a transformer result

Delete a saved AI transformer result owned by your account.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      apiInstance.deleteTransformerResult(id)
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#deleteTransformerResult");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**|  | |

### Return type

null (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |

<a id="deleteTransformerResults"></a>
# **deleteTransformerResults**
> deleteTransformerResults().aiTransformId(aiTransformId).execute();

Delete transformer results

Delete your account&#39;s saved AI results, optionally for one transformer.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID aiTransformId = UUID.randomUUID(); // UUID | 
    try {
      apiInstance.deleteTransformerResults()
            .aiTransformId(aiTransformId)
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#deleteTransformerResults");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **aiTransformId** | **UUID**|  | [optional] |

### Return type

null (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |

<a id="deleteTransformers"></a>
# **deleteTransformers**
> deleteTransformers().execute();

Delete all transformers

Delete all AI transformers and schemas

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    try {
      apiInstance.deleteTransformers()
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#deleteTransformers");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |

<a id="exportTransformerResults"></a>
# **exportTransformerResults**
> ExportTransformerResponse exportTransformerResults(exportTransformerOptions).execute();

Export transformer results

Export AI transformer results in formats such as Excel, CSV, XML etc.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    ExportTransformerOptions exportTransformerOptions = new ExportTransformerOptions(); // ExportTransformerOptions | 
    try {
      ExportTransformerResponse result = apiInstance.exportTransformerResults(exportTransformerOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#exportTransformerResults");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **exportTransformerOptions** | [**ExportTransformerOptions**](ExportTransformerOptions)|  | |

### Return type

[**ExportTransformerResponse**](ExportTransformerResponse)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="extractAIMessage"></a>
# **extractAIMessage**
> AIMessageResult extractAIMessage(extractAIMessageOptions).idempotencyKey(idempotencyKey).execute();

Extract schema-validated data from an existing email or SMS with verified source evidence

Extract schema-validated data from an existing email or SMS with verified source evidence. Missing or ambiguous data is not invented. Idempotency-Key enables 15-minute retry deduplication; reuse it only for an identical logical request.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    ExtractAIMessageOptions extractAIMessageOptions = new ExtractAIMessageOptions(); // ExtractAIMessageOptions | 
    String idempotencyKey = "idempotencyKey_example"; // String | 
    try {
      AIMessageResult result = apiInstance.extractAIMessage(extractAIMessageOptions)
            .idempotencyKey(idempotencyKey)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#extractAIMessage");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **extractAIMessageOptions** | [**ExtractAIMessageOptions**](ExtractAIMessageOptions)|  | |
| **idempotencyKey** | **String**|  | [optional] |

### Return type

[**AIMessageResult**](AIMessageResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="generateStructuredContentFromAttachment"></a>
# **generateStructuredContentFromAttachment**
> StructuredContentResultDto generateStructuredContentFromAttachment(generateStructuredContentAttachmentOptions).execute();

Generate structured content for an attachment

Use output schemas to extract data from an attachment using AI

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    GenerateStructuredContentAttachmentOptions generateStructuredContentAttachmentOptions = new GenerateStructuredContentAttachmentOptions(); // GenerateStructuredContentAttachmentOptions | 
    try {
      StructuredContentResultDto result = apiInstance.generateStructuredContentFromAttachment(generateStructuredContentAttachmentOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#generateStructuredContentFromAttachment");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **generateStructuredContentAttachmentOptions** | [**GenerateStructuredContentAttachmentOptions**](GenerateStructuredContentAttachmentOptions)|  | |

### Return type

[**StructuredContentResultDto**](StructuredContentResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="generateStructuredContentFromEmail"></a>
# **generateStructuredContentFromEmail**
> StructuredContentResultDto generateStructuredContentFromEmail(generateStructuredContentEmailOptions).execute();

Generate structured content for an email

Use output schemas to extract data from an email using AI

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    GenerateStructuredContentEmailOptions generateStructuredContentEmailOptions = new GenerateStructuredContentEmailOptions(); // GenerateStructuredContentEmailOptions | 
    try {
      StructuredContentResultDto result = apiInstance.generateStructuredContentFromEmail(generateStructuredContentEmailOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#generateStructuredContentFromEmail");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **generateStructuredContentEmailOptions** | [**GenerateStructuredContentEmailOptions**](GenerateStructuredContentEmailOptions)|  | |

### Return type

[**StructuredContentResultDto**](StructuredContentResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="generateStructuredContentFromSms"></a>
# **generateStructuredContentFromSms**
> StructuredContentResultDto generateStructuredContentFromSms(generateStructuredContentSmsOptions).execute();

Generate structured content for a TXT message

Use output schemas to extract data from an SMS using AI

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    GenerateStructuredContentSmsOptions generateStructuredContentSmsOptions = new GenerateStructuredContentSmsOptions(); // GenerateStructuredContentSmsOptions | 
    try {
      StructuredContentResultDto result = apiInstance.generateStructuredContentFromSms(generateStructuredContentSmsOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#generateStructuredContentFromSms");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **generateStructuredContentSmsOptions** | [**GenerateStructuredContentSmsOptions**](GenerateStructuredContentSmsOptions)|  | |

### Return type

[**StructuredContentResultDto**](StructuredContentResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getAIMessageModels"></a>
# **getAIMessageModels**
> List&lt;AIMessageModelDto&gt; getAIMessageModels().execute();

List supported message-testing AI models

Discover enum model selectors, resolved provider models, evaluator versions and token multipliers. Pinned models never silently fall back.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    try {
      List<AIMessageModelDto> result = apiInstance.getAIMessageModels()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getAIMessageModels");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**List&lt;AIMessageModelDto&gt;**](AIMessageModelDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getExportTransformerResultsJob"></a>
# **getExportTransformerResultsJob**
> ExportTransformerResultJobDto getExportTransformerResultsJob(id).execute();

Get export transformer results job

Get the job status for an export

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      ExportTransformerResultJobDto result = apiInstance.getExportTransformerResultsJob(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getExportTransformerResultsJob");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**|  | |

### Return type

[**ExportTransformerResultJobDto**](ExportTransformerResultJobDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTransformer"></a>
# **getTransformer**
> AITransformDto getTransformer(id).execute();

Get a transformer

Get AI transformer and schemas by ID

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      AITransformDto result = apiInstance.getTransformer(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getTransformer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**|  | |

### Return type

[**AITransformDto**](AITransformDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTransformerMapping"></a>
# **getTransformerMapping**
> AITransformMappingDto getTransformerMapping(id).execute();

Get transformer mapping

Get an AI transformer mapping

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | ID of transform mapping
    try {
      AITransformMappingDto result = apiInstance.getTransformerMapping(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getTransformerMapping");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**| ID of transform mapping | |

### Return type

[**AITransformMappingDto**](AITransformMappingDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTransformerMappings"></a>
# **getTransformerMappings**
> PageAITransformMappingProjection getTransformerMappings().aiTransformId(aiTransformId).entityId(entityId).entityType(entityType).page(page).size(size).sort(sort).execute();

Get transformer mappings

Get AI transformer mappings to other entities

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID aiTransformId = UUID.randomUUID(); // UUID | 
    UUID entityId = UUID.randomUUID(); // UUID | 
    String entityType = "INBOX"; // String | 
    Integer page = 0; // Integer | 
    Integer size = 20; // Integer | Optional page size. Maximum size is 100. Use page index and sort to page through larger results
    String sort = "ASC"; // String | Optional createdAt sort direction ASC or DESC
    try {
      PageAITransformMappingProjection result = apiInstance.getTransformerMappings()
            .aiTransformId(aiTransformId)
            .entityId(entityId)
            .entityType(entityType)
            .page(page)
            .size(size)
            .sort(sort)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getTransformerMappings");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **aiTransformId** | **UUID**|  | [optional] |
| **entityId** | **UUID**|  | [optional] |
| **entityType** | **String**|  | [optional] [enum: INBOX, PHONE] |
| **page** | **Integer**|  | [optional] [default to 0] |
| **size** | **Integer**| Optional page size. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20] |
| **sort** | **String**| Optional createdAt sort direction ASC or DESC | [optional] [default to ASC] [enum: ASC, DESC] |

### Return type

[**PageAITransformMappingProjection**](PageAITransformMappingProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTransformerResult"></a>
# **getTransformerResult**
> AITransformResultDto getTransformerResult(id).execute();

Get transformer result

Get AI transformer result

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | ID of transform result
    try {
      AITransformResultDto result = apiInstance.getTransformerResult(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getTransformerResult");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**| ID of transform result | |

### Return type

[**AITransformResultDto**](AITransformResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTransformerResults"></a>
# **getTransformerResults**
> PageAITransformResultProjection getTransformerResults().emailId(emailId).smsId(smsId).attachmentId(attachmentId).aiTransformId(aiTransformId).aiTransformMappingId(aiTransformMappingId).entityId(entityId).entityType(entityType).page(page).size(size).sort(sort).execute();

Get transformer results

Get AI transformer results

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID emailId = UUID.randomUUID(); // UUID | 
    UUID smsId = UUID.randomUUID(); // UUID | 
    String attachmentId = "attachmentId_example"; // String | 
    UUID aiTransformId = UUID.randomUUID(); // UUID | 
    UUID aiTransformMappingId = UUID.randomUUID(); // UUID | 
    UUID entityId = UUID.randomUUID(); // UUID | 
    String entityType = "INBOX"; // String | 
    Integer page = 0; // Integer | 
    Integer size = 20; // Integer | Optional page size. Maximum size is 100. Use page index and sort to page through larger results
    String sort = "ASC"; // String | Optional createdAt sort direction ASC or DESC
    try {
      PageAITransformResultProjection result = apiInstance.getTransformerResults()
            .emailId(emailId)
            .smsId(smsId)
            .attachmentId(attachmentId)
            .aiTransformId(aiTransformId)
            .aiTransformMappingId(aiTransformMappingId)
            .entityId(entityId)
            .entityType(entityType)
            .page(page)
            .size(size)
            .sort(sort)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getTransformerResults");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **emailId** | **UUID**|  | [optional] |
| **smsId** | **UUID**|  | [optional] |
| **attachmentId** | **String**|  | [optional] |
| **aiTransformId** | **UUID**|  | [optional] |
| **aiTransformMappingId** | **UUID**|  | [optional] |
| **entityId** | **UUID**|  | [optional] |
| **entityType** | **String**|  | [optional] [enum: INBOX, PHONE] |
| **page** | **Integer**|  | [optional] [default to 0] |
| **size** | **Integer**| Optional page size. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20] |
| **sort** | **String**| Optional createdAt sort direction ASC or DESC | [optional] [default to ASC] [enum: ASC, DESC] |

### Return type

[**PageAITransformResultProjection**](PageAITransformResultProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTransformerResultsTable"></a>
# **getTransformerResultsTable**
> PageTableData getTransformerResultsTable(includeMetaData, flattenArraysToRows).emailId(emailId).smsId(smsId).attachmentId(attachmentId).aiTransformId(aiTransformId).aiTransformMappingId(aiTransformMappingId).entityId(entityId).entityType(entityType).page(page).size(size).sort(sort).execute();

Get transformer results table

Get AI transformer results in table format

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    Boolean includeMetaData = true; // Boolean | 
    Boolean flattenArraysToRows = true; // Boolean | 
    UUID emailId = UUID.randomUUID(); // UUID | 
    UUID smsId = UUID.randomUUID(); // UUID | 
    String attachmentId = "attachmentId_example"; // String | 
    UUID aiTransformId = UUID.randomUUID(); // UUID | 
    UUID aiTransformMappingId = UUID.randomUUID(); // UUID | 
    UUID entityId = UUID.randomUUID(); // UUID | 
    String entityType = "INBOX"; // String | 
    Integer page = 0; // Integer | 
    Integer size = 20; // Integer | Optional page size. Maximum size is 100. Use page index and sort to page through larger results
    String sort = "ASC"; // String | Optional createdAt sort direction ASC or DESC
    try {
      PageTableData result = apiInstance.getTransformerResultsTable(includeMetaData, flattenArraysToRows)
            .emailId(emailId)
            .smsId(smsId)
            .attachmentId(attachmentId)
            .aiTransformId(aiTransformId)
            .aiTransformMappingId(aiTransformMappingId)
            .entityId(entityId)
            .entityType(entityType)
            .page(page)
            .size(size)
            .sort(sort)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getTransformerResultsTable");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **includeMetaData** | **Boolean**|  | |
| **flattenArraysToRows** | **Boolean**|  | |
| **emailId** | **UUID**|  | [optional] |
| **smsId** | **UUID**|  | [optional] |
| **attachmentId** | **String**|  | [optional] |
| **aiTransformId** | **UUID**|  | [optional] |
| **aiTransformMappingId** | **UUID**|  | [optional] |
| **entityId** | **UUID**|  | [optional] |
| **entityType** | **String**|  | [optional] [enum: INBOX, PHONE] |
| **page** | **Integer**|  | [optional] [default to 0] |
| **size** | **Integer**| Optional page size. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20] |
| **sort** | **String**| Optional createdAt sort direction ASC or DESC | [optional] [default to ASC] [enum: ASC, DESC] |

### Return type

[**PageTableData**](PageTableData)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTransformers"></a>
# **getTransformers**
> PageAITransformProjection getTransformers().page(page).size(size).sort(sort).include(include).execute();

List transformers

List all AI transforms

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    Integer page = 0; // Integer | 
    Integer size = 20; // Integer | Optional page size in SMS list pagination. Maximum size is 100. Use page index and sort to page through larger results
    String sort = "ASC"; // String | Optional createdAt sort direction ASC or DESC
    List<UUID> include = Arrays.asList(); // List<UUID> | Optional list of IDs to include in result
    try {
      PageAITransformProjection result = apiInstance.getTransformers()
            .page(page)
            .size(size)
            .sort(sort)
            .include(include)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#getTransformers");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **page** | **Integer**|  | [optional] [default to 0] |
| **size** | **Integer**| Optional page size in SMS list pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20] |
| **sort** | **String**| Optional createdAt sort direction ASC or DESC | [optional] [default to ASC] [enum: ASC, DESC] |
| **include** | [**List&lt;UUID&gt;**](UUID)| Optional list of IDs to include in result | [optional] |

### Return type

[**PageAITransformProjection**](PageAITransformProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="invokeTransformer"></a>
# **invokeTransformer**
> ConditionalStructuredContentResult invokeTransformer(invokeTransformerOptions).execute();

Invoke a transformer

Execute an AI transformer to generate structured content

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    InvokeTransformerOptions invokeTransformerOptions = new InvokeTransformerOptions(); // InvokeTransformerOptions | 
    try {
      ConditionalStructuredContentResult result = apiInstance.invokeTransformer(invokeTransformerOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#invokeTransformer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **invokeTransformerOptions** | [**InvokeTransformerOptions**](InvokeTransformerOptions)|  | |

### Return type

[**ConditionalStructuredContentResult**](ConditionalStructuredContentResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="testTransformerMappingMatch"></a>
# **testTransformerMappingMatch**
> AITransformMappingMatchResult testTransformerMappingMatch(id).emailId(emailId).smsId(smsId).attachmentId(attachmentId).execute();

Test transformer mapping match result

Evaluate transform mapping match conditions for given email, sms, or attachment

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | ID of transform mapping
    UUID emailId = UUID.randomUUID(); // UUID | 
    UUID smsId = UUID.randomUUID(); // UUID | 
    String attachmentId = "attachmentId_example"; // String | 
    try {
      AITransformMappingMatchResult result = apiInstance.testTransformerMappingMatch(id)
            .emailId(emailId)
            .smsId(smsId)
            .attachmentId(attachmentId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#testTransformerMappingMatch");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**| ID of transform mapping | |
| **emailId** | **UUID**|  | [optional] |
| **smsId** | **UUID**|  | [optional] |
| **attachmentId** | **String**|  | [optional] |

### Return type

[**AITransformMappingMatchResult**](AITransformMappingMatchResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="updateTransformer"></a>
# **updateTransformer**
> AITransformDto updateTransformer(id, aiTransformCreateOptions).execute();

Replace a saved transformer definition

Keep the transformer ID and input mappings. Future runs use the replacement definition. Omitted optional fields are cleared.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    AITransformCreateOptions aiTransformCreateOptions = new AITransformCreateOptions(); // AITransformCreateOptions | 
    try {
      AITransformDto result = apiInstance.updateTransformer(id, aiTransformCreateOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#updateTransformer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**|  | |
| **aiTransformCreateOptions** | [**AITransformCreateOptions**](AITransformCreateOptions)|  | |

### Return type

[**AITransformDto**](AITransformDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="validateStructuredOutputSchema"></a>
# **validateStructuredOutputSchema**
> StructuredOutputSchemaValidation validateStructuredOutputSchema(structuredOutputSchema).execute();

Validate structured content schema

Check if a schema is valid and can be used to extract data using AI

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    StructuredOutputSchema structuredOutputSchema = new StructuredOutputSchema(); // StructuredOutputSchema | 
    try {
      StructuredOutputSchemaValidation result = apiInstance.validateStructuredOutputSchema(structuredOutputSchema)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#validateStructuredOutputSchema");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **structuredOutputSchema** | [**StructuredOutputSchema**](StructuredOutputSchema)|  | |

### Return type

[**StructuredOutputSchemaValidation**](StructuredOutputSchemaValidation)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="waitForAIMessage"></a>
# **waitForAIMessage**
> AIMessageResult waitForAIMessage(waitForAIMessageOptions).idempotencyKey(idempotencyKey).execute();

Find a message across explicit inboxes or phones, then assert and extract from that same message

Find a message across explicit inboxes or phones, then assert and extract from that same message. Checks never select a replacement message after failure. Idempotency-Key enables 15-minute retry deduplication; reuse it only for an identical logical request.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    WaitForAIMessageOptions waitForAIMessageOptions = new WaitForAIMessageOptions(); // WaitForAIMessageOptions | 
    String idempotencyKey = "idempotencyKey_example"; // String | 
    try {
      AIMessageResult result = apiInstance.waitForAIMessage(waitForAIMessageOptions)
            .idempotencyKey(idempotencyKey)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#waitForAIMessage");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **waitForAIMessageOptions** | [**WaitForAIMessageOptions**](WaitForAIMessageOptions)|  | |
| **idempotencyKey** | **String**|  | [optional] |

### Return type

[**AIMessageResult**](AIMessageResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="waitForAIMessages"></a>
# **waitForAIMessages**
> AIMessagesResult waitForAIMessages(waitForAIMessagesOptions).idempotencyKey(idempotencyKey).execute();

Wait for all named email and SMS expectations under one shared deadline and AI token budget

Wait for all named email and SMS expectations under one shared deadline and AI token budget. Idempotency-Key enables 15-minute retry deduplication; reuse it only for an identical logical request.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.AiControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    AiControllerApi apiInstance = new AiControllerApi(defaultClient);
    WaitForAIMessagesOptions waitForAIMessagesOptions = new WaitForAIMessagesOptions(); // WaitForAIMessagesOptions | 
    String idempotencyKey = "idempotencyKey_example"; // String | 
    try {
      AIMessagesResult result = apiInstance.waitForAIMessages(waitForAIMessagesOptions)
            .idempotencyKey(idempotencyKey)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AiControllerApi#waitForAIMessages");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **waitForAIMessagesOptions** | [**WaitForAIMessagesOptions**](WaitForAIMessagesOptions)|  | |
| **idempotencyKey** | **String**|  | [optional] |

### Return type

[**AIMessagesResult**](AIMessagesResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |


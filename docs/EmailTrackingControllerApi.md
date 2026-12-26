# EmailTrackingControllerApi

All URIs are relative to *https://java.api.mailslurp.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createTrackedEmails**](EmailTrackingControllerApi#createTrackedEmails) | **POST** /email-tracking/emails | Create tracked emails |
| [**deleteTrackedEmail**](EmailTrackingControllerApi#deleteTrackedEmail) | **DELETE** /email-tracking/emails/{id} | Delete a tracked email |
| [**getTrackedEmail**](EmailTrackingControllerApi#getTrackedEmail) | **GET** /email-tracking/emails/{id} | Get a tracked email |
| [**getTrackedEmailEvents**](EmailTrackingControllerApi#getTrackedEmailEvents) | **GET** /email-tracking/emails/{id}/events | List a tracked email&#39;s events |
| [**getTrackedEmails**](EmailTrackingControllerApi#getTrackedEmails) | **GET** /email-tracking/emails | List tracked emails |
| [**getTrackingBatch**](EmailTrackingControllerApi#getTrackingBatch) | **GET** /email-tracking/batches/{batchId} | Get a tracking batch |
| [**getTrackingClientReport**](EmailTrackingControllerApi#getTrackingClientReport) | **GET** /email-tracking/client-report | Get a campaign client report |
| [**getTrackingEvents**](EmailTrackingControllerApi#getTrackingEvents) | **GET** /email-tracking/events | List tracking events for the account |
| [**getTrackingRecipients**](EmailTrackingControllerApi#getTrackingRecipients) | **GET** /email-tracking/recipients | List recipients by engagement |
| [**getTrackingSummary**](EmailTrackingControllerApi#getTrackingSummary) | **GET** /email-tracking/summary | Summarize tracking engagement |
| [**getTrackingUsage**](EmailTrackingControllerApi#getTrackingUsage) | **GET** /email-tracking/usage | Get tracked email usage |
| [**setTrackingSpendCap**](EmailTrackingControllerApi#setTrackingSpendCap) | **PUT** /email-tracking/usage/cap | Set the tracking spend cap |
| [**updateTrackedEmail**](EmailTrackingControllerApi#updateTrackedEmail) | **PATCH** /email-tracking/emails/{id} | Update a tracked email |


<a id="createTrackedEmails"></a>
# **createTrackedEmails**
> CreateTrackedEmailsResult createTrackedEmails(createTrackedEmailsOptions).execute();

Create tracked emails

Instrument email HTML for open and click tracking for each recipient. Returns the HTML to send, or a template and tokens, or tracking URLs only. MailSlurp does not send the email.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    CreateTrackedEmailsOptions createTrackedEmailsOptions = new CreateTrackedEmailsOptions(); // CreateTrackedEmailsOptions | 
    try {
      CreateTrackedEmailsResult result = apiInstance.createTrackedEmails(createTrackedEmailsOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#createTrackedEmails");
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
| **createTrackedEmailsOptions** | [**CreateTrackedEmailsOptions**](CreateTrackedEmailsOptions)|  | |

### Return type

[**CreateTrackedEmailsResult**](CreateTrackedEmailsResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |

<a id="deleteTrackedEmail"></a>
# **deleteTrackedEmail**
> deleteTrackedEmail(id).execute();

Delete a tracked email

Erase a tracked email and its events. Links in emails already delivered keep redirecting. Usage is not refunded.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      apiInstance.deleteTrackedEmail(id)
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#deleteTrackedEmail");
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

<a id="getTrackedEmail"></a>
# **getTrackedEmail**
> TrackedEmailDto getTrackedEmail(id).execute();

Get a tracked email

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      TrackedEmailDto result = apiInstance.getTrackedEmail(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackedEmail");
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

[**TrackedEmailDto**](TrackedEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTrackedEmailEvents"></a>
# **getTrackedEmailEvents**
> List&lt;TrackingEventDto&gt; getTrackedEmailEvents(id).limit(limit).execute();

List a tracked email&#39;s events

Opens and clicks for one tracked email, newest first, with how each was classified.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    Integer limit = 50; // Integer | Maximum events to return, up to 100
    try {
      List<TrackingEventDto> result = apiInstance.getTrackedEmailEvents(id)
            .limit(limit)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackedEmailEvents");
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
| **limit** | **Integer**| Maximum events to return, up to 100 | [optional] [default to 50] |

### Return type

[**List&lt;TrackingEventDto&gt;**](TrackingEventDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTrackedEmails"></a>
# **getTrackedEmails**
> PageTrackedEmail getTrackedEmails().campaign(campaign).tag(tag).recipient(recipient).externalId(externalId).batchId(batchId).inboxId(inboxId).state(state).since(since).before(before).page(page).size(size).sort(sort).execute();

List tracked emails

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    String campaign = "campaign_example"; // String | Optional campaign filter
    List<String> tag = Arrays.asList(); // List<String> | Optional tag filter; repeat to require every tag
    String recipient = "recipient_example"; // String | Optional recipient email filter
    String externalId = "externalId_example"; // String | Optional external id filter
    UUID batchId = UUID.randomUUID(); // UUID | Optional batch filter
    UUID inboxId = UUID.randomUUID(); // UUID | Optional sending inbox filter
    String state = "NOT_OPENED"; // String | Optional engagement state filter
    OffsetDateTime since = OffsetDateTime.now(); // OffsetDateTime | Filter by created at after the given timestamp
    OffsetDateTime before = OffsetDateTime.now(); // OffsetDateTime | Filter by created at before the given timestamp
    Integer page = 0; // Integer | Optional page index
    Integer size = 20; // Integer | Optional page size
    String sort = "ASC"; // String | Optional createdAt sort direction ASC or DESC
    try {
      PageTrackedEmail result = apiInstance.getTrackedEmails()
            .campaign(campaign)
            .tag(tag)
            .recipient(recipient)
            .externalId(externalId)
            .batchId(batchId)
            .inboxId(inboxId)
            .state(state)
            .since(since)
            .before(before)
            .page(page)
            .size(size)
            .sort(sort)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackedEmails");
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
| **campaign** | **String**| Optional campaign filter | [optional] |
| **tag** | [**List&lt;String&gt;**](String)| Optional tag filter; repeat to require every tag | [optional] |
| **recipient** | **String**| Optional recipient email filter | [optional] |
| **externalId** | **String**| Optional external id filter | [optional] |
| **batchId** | **UUID**| Optional batch filter | [optional] |
| **inboxId** | **UUID**| Optional sending inbox filter | [optional] |
| **state** | **String**| Optional engagement state filter | [optional] [enum: NOT_OPENED, MACHINE_OPENED, OPENED, CLICKED, REPLIED] |
| **since** | **OffsetDateTime**| Filter by created at after the given timestamp | [optional] |
| **before** | **OffsetDateTime**| Filter by created at before the given timestamp | [optional] |
| **page** | **Integer**| Optional page index | [optional] [default to 0] |
| **size** | **Integer**| Optional page size | [optional] [default to 20] |
| **sort** | **String**| Optional createdAt sort direction ASC or DESC | [optional] [default to DESC] [enum: ASC, DESC] |

### Return type

[**PageTrackedEmail**](PageTrackedEmail)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTrackingBatch"></a>
# **getTrackingBatch**
> TrackingBatchDto getTrackingBatch(batchId).execute();

Get a tracking batch

The links, template and engagement counts of one create call.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    UUID batchId = UUID.randomUUID(); // UUID | 
    try {
      TrackingBatchDto result = apiInstance.getTrackingBatch(batchId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackingBatch");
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
| **batchId** | **UUID**|  | |

### Return type

[**TrackingBatchDto**](TrackingBatchDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTrackingClientReport"></a>
# **getTrackingClientReport**
> TrackingClientReportDto getTrackingClientReport(campaign).since(since).before(before).execute();

Get a campaign client report

Count image fetch and click device signals on up to 5,000 tracked messages created in a campaign. Counts are per message and can overlap. Defaults to the last 30 days. Image proxy signals leave the device unknown.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    String campaign = "campaign_example"; // String | 
    OffsetDateTime since = OffsetDateTime.now(); // OffsetDateTime | 
    OffsetDateTime before = OffsetDateTime.now(); // OffsetDateTime | 
    try {
      TrackingClientReportDto result = apiInstance.getTrackingClientReport(campaign)
            .since(since)
            .before(before)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackingClientReport");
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
| **campaign** | **String**|  | |
| **since** | **OffsetDateTime**|  | [optional] |
| **before** | **OffsetDateTime**|  | [optional] |

### Return type

[**TrackingClientReportDto**](TrackingClientReportDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTrackingEvents"></a>
# **getTrackingEvents**
> TrackingEventFeedDto getTrackingEvents().cursor(cursor).since(since).limit(limit).type(type).humanOnly(humanOnly).execute();

List tracking events for the account

Opens and clicks across all tracked emails in time order. Persist nextCursor and pass it back to read only new events; the polling alternative to webhooks.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    String cursor = "cursor_example"; // String | Cursor from the previous call
    OffsetDateTime since = OffsetDateTime.now(); // OffsetDateTime | Where to start without a cursor; default 24 hours ago, at most 30 days
    Integer limit = 100; // Integer | Maximum events, up to 200
    List<String> type = Arrays.asList(); // List<String> | OPEN or CLICK; repeat for both
    Boolean humanOnly = false; // Boolean | Only events that look like a person
    try {
      TrackingEventFeedDto result = apiInstance.getTrackingEvents()
            .cursor(cursor)
            .since(since)
            .limit(limit)
            .type(type)
            .humanOnly(humanOnly)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackingEvents");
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
| **cursor** | **String**| Cursor from the previous call | [optional] |
| **since** | **OffsetDateTime**| Where to start without a cursor; default 24 hours ago, at most 30 days | [optional] |
| **limit** | **Integer**| Maximum events, up to 200 | [optional] [default to 100] |
| **type** | [**List&lt;String&gt;**](String)| OPEN or CLICK; repeat for both | [optional] |
| **humanOnly** | **Boolean**| Only events that look like a person | [optional] [default to false] |

### Return type

[**TrackingEventFeedDto**](TrackingEventFeedDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTrackingRecipients"></a>
# **getTrackingRecipients**
> PageTrackedEmail getTrackingRecipients().state(state).notState(notState).campaign(campaign).tag(tag).batchId(batchId).since(since).before(before).page(page).size(size).sort(sort).execute();

List recipients by engagement

Recipients who reached at least &#x60;state&#x60; and have not reached &#x60;notState&#x60;. For example state&#x3D;CLICKED&amp;notState&#x3D;REPLIED lists people to follow up with.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    String state = "NOT_OPENED"; // String | Minimum stage reached
    String notState = "NOT_OPENED"; // String | Stage not yet reached
    String campaign = "campaign_example"; // String | 
    List<String> tag = Arrays.asList(); // List<String> | 
    UUID batchId = UUID.randomUUID(); // UUID | 
    OffsetDateTime since = OffsetDateTime.now(); // OffsetDateTime | 
    OffsetDateTime before = OffsetDateTime.now(); // OffsetDateTime | 
    Integer page = 0; // Integer | 
    Integer size = 20; // Integer | 
    String sort = "ASC"; // String | 
    try {
      PageTrackedEmail result = apiInstance.getTrackingRecipients()
            .state(state)
            .notState(notState)
            .campaign(campaign)
            .tag(tag)
            .batchId(batchId)
            .since(since)
            .before(before)
            .page(page)
            .size(size)
            .sort(sort)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackingRecipients");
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
| **state** | **String**| Minimum stage reached | [optional] [enum: NOT_OPENED, MACHINE_OPENED, OPENED, CLICKED, REPLIED] |
| **notState** | **String**| Stage not yet reached | [optional] [enum: NOT_OPENED, MACHINE_OPENED, OPENED, CLICKED, REPLIED] |
| **campaign** | **String**|  | [optional] |
| **tag** | [**List&lt;String&gt;**](String)|  | [optional] |
| **batchId** | **UUID**|  | [optional] |
| **since** | **OffsetDateTime**|  | [optional] |
| **before** | **OffsetDateTime**|  | [optional] |
| **page** | **Integer**|  | [optional] [default to 0] |
| **size** | **Integer**|  | [optional] [default to 20] |
| **sort** | **String**|  | [optional] [default to DESC] [enum: ASC, DESC] |

### Return type

[**PageTrackedEmail**](PageTrackedEmail)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTrackingSummary"></a>
# **getTrackingSummary**
> TrackingSummaryDto getTrackingSummary().groupBy(groupBy).campaign(campaign).tag(tag).batchId(batchId).since(since).before(before).execute();

Summarize tracking engagement

Tracked, opened, clicked and replied counts and rates, grouped by campaign, tag, batch or day.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    String groupBy = "CAMPAIGN"; // String | 
    String campaign = "campaign_example"; // String | 
    String tag = "tag_example"; // String | 
    UUID batchId = UUID.randomUUID(); // UUID | 
    OffsetDateTime since = OffsetDateTime.now(); // OffsetDateTime | 
    OffsetDateTime before = OffsetDateTime.now(); // OffsetDateTime | 
    try {
      TrackingSummaryDto result = apiInstance.getTrackingSummary()
            .groupBy(groupBy)
            .campaign(campaign)
            .tag(tag)
            .batchId(batchId)
            .since(since)
            .before(before)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackingSummary");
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
| **groupBy** | **String**|  | [optional] [default to CAMPAIGN] [enum: CAMPAIGN, TAG, BATCH, DAY] |
| **campaign** | **String**|  | [optional] |
| **tag** | **String**|  | [optional] |
| **batchId** | **UUID**|  | [optional] |
| **since** | **OffsetDateTime**|  | [optional] |
| **before** | **OffsetDateTime**|  | [optional] |

### Return type

[**TrackingSummaryDto**](TrackingSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getTrackingUsage"></a>
# **getTrackingUsage**
> EmailTrackingUsageDto getTrackingUsage().execute();

Get tracked email usage

Tracked emails included in this billing period, how many are used and how many remain. Call it before a large batch.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    try {
      EmailTrackingUsageDto result = apiInstance.getTrackingUsage()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#getTrackingUsage");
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

[**EmailTrackingUsageDto**](EmailTrackingUsageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="setTrackingSpendCap"></a>
# **setTrackingSpendCap**
> EmailTrackingUsageDto setTrackingSpendCap(setTrackingSpendCapOptions).execute();

Set the tracking spend cap

Set or clear the account&#39;s monthly maximum number of tracked emails, including the allowance. A call that would pass it is refused with W_426_TRACKING_SPEND_CAP_REACHED. Needs an account admin or the MANAGE_BILLING permission.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    SetTrackingSpendCapOptions setTrackingSpendCapOptions = new SetTrackingSpendCapOptions(); // SetTrackingSpendCapOptions | 
    try {
      EmailTrackingUsageDto result = apiInstance.setTrackingSpendCap(setTrackingSpendCapOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#setTrackingSpendCap");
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
| **setTrackingSpendCapOptions** | [**SetTrackingSpendCapOptions**](SetTrackingSpendCapOptions)|  | |

### Return type

[**EmailTrackingUsageDto**](EmailTrackingUsageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="updateTrackedEmail"></a>
# **updateTrackedEmail**
> TrackedEmailDto updateTrackedEmail(id, updateTrackedEmailOptions).execute();

Update a tracked email

Change tags, metadata or campaign, or stop recording events. Links keep redirecting.

### Example
```java
// Import classes:
import com.mailslurp.clients.ApiClient;
import com.mailslurp.clients.ApiException;
import com.mailslurp.clients.Configuration;
import com.mailslurp.clients.auth.*;
import com.mailslurp.clients.models.*;
import com.mailslurp.apis.EmailTrackingControllerApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://java.api.mailslurp.com");
    
    // Configure API key authorization: API_KEY
    ApiKeyAuth API_KEY = (ApiKeyAuth) defaultClient.getAuthentication("API_KEY");
    API_KEY.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //API_KEY.setApiKeyPrefix("Token");

    EmailTrackingControllerApi apiInstance = new EmailTrackingControllerApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    UpdateTrackedEmailOptions updateTrackedEmailOptions = new UpdateTrackedEmailOptions(); // UpdateTrackedEmailOptions | 
    try {
      TrackedEmailDto result = apiInstance.updateTrackedEmail(id, updateTrackedEmailOptions)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling EmailTrackingControllerApi#updateTrackedEmail");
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
| **updateTrackedEmailOptions** | [**UpdateTrackedEmailOptions**](UpdateTrackedEmailOptions)|  | |

### Return type

[**TrackedEmailDto**](TrackedEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |


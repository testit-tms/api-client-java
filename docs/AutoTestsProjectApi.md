# AutoTestsProjectApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**apiV2ProjectsProjectIdAutoTestsImportPost**](AutoTestsProjectApi.md#apiV2ProjectsProjectIdAutoTestsImportPost) | **POST** /api/v2/projects/{projectId}/auto-tests/import | Schedules import of auto tests JUnit XML report. |



## apiV2ProjectsProjectIdAutoTestsImportPost

> apiV2ProjectsProjectIdAutoTestsImportPost(projectId, scheduleAutoTestsReportImportsApiModel)

Schedules import of auto tests JUnit XML report.

### Example

```java
import java.util.UUID;
// Import classes:
import ru.testit.client.invoker.ApiClient;
import ru.testit.client.invoker.ApiException;
import ru.testit.client.invoker.Configuration;
import ru.testit.client.invoker.auth.*;
import ru.testit.client.invoker.model.*;
import ru.testit.client.api.AutoTestsProjectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("http://localhost");
        
        // Configure API key authorization: PrivateToken
        ApiKeyAuth PrivateToken = (ApiKeyAuth) defaultClient.getAuthentication("PrivateToken");
        PrivateToken.setApiKey("YOUR API KEY");
        // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
        //PrivateToken.setApiKeyPrefix("Token");

        // Configure API key authorization: Identity.Application
        ApiKeyAuth Identity.Application = (ApiKeyAuth) defaultClient.getAuthentication("Identity.Application");
        Identity.Application.setApiKey("YOUR API KEY");
        // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
        //Identity.Application.setApiKeyPrefix("Token");

        AutoTestsProjectApi apiInstance = new AutoTestsProjectApi(defaultClient);
        UUID projectId = UUID.randomUUID(); // UUID | Project ID
        ScheduleAutoTestsReportImportsApiModel scheduleAutoTestsReportImportsApiModel = new ScheduleAutoTestsReportImportsApiModel(); // ScheduleAutoTestsReportImportsApiModel | The request model with collection of reports to import.
        try {
            apiInstance.apiV2ProjectsProjectIdAutoTestsImportPost(projectId, scheduleAutoTestsReportImportsApiModel);
        } catch (ApiException e) {
            System.err.println("Exception when calling AutoTestsProjectApi#apiV2ProjectsProjectIdAutoTestsImportPost");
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
| **projectId** | **UUID**| Project ID | |
| **scheduleAutoTestsReportImportsApiModel** | [**ScheduleAutoTestsReportImportsApiModel**](ScheduleAutoTestsReportImportsApiModel.md)| The request model with collection of reports to import. | [optional] |

### Return type

null (empty response body)

### Authorization

[PrivateToken](../README.md#PrivateToken), [Identity.Application](../README.md#Identity.Application)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **409** | Conflict |  -  |
| **422** | Unprocessable Entity |  -  |


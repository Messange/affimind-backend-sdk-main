# AIAnalysisApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**aiControllerAnalyzeVideo**](#aicontrolleranalyzevideo) | **POST** /v1/ai/analyze-video | Analyze video content using AI with optional transcript file|
|[**aiControllerGenerateProductScript**](#aicontrollergenerateproductscript) | **POST** /v1/ai/generate-product-script | Generate a TikTok script for a specific Amazon or TikTok Shop product|
|[**aiControllerGetScriptById**](#aicontrollergetscriptbyid) | **GET** /v1/ai/script/{id} | Get a single script by ID|
|[**aiControllerGetUserScripts**](#aicontrollergetuserscripts) | **GET** /v1/ai/user-scripts | Get paginated user scripts|
|[**aiControllerUpdateScript**](#aicontrollerupdatescript) | **PUT** /v1/ai/script/{id} | Update an existing AI-generated script|

# **aiControllerAnalyzeVideo**
> VideoAnalysisResponseDto aiControllerAnalyzeVideo()


### Example

```typescript
import {
    AIAnalysisApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new AIAnalysisApi(configuration);

let videoId: string; //Video ID for tracking and logging (optional) (default to undefined)
let customPrompt: string; //Custom prompt for video analysis (optional) (default to undefined)
let transcript: string; //Video transcript for enhanced analysis (txt or vtt) (optional) (default to undefined)

const { status, data } = await apiInstance.aiControllerAnalyzeVideo(
    videoId,
    customPrompt,
    transcript
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **videoId** | [**string**] | Video ID for tracking and logging | (optional) defaults to undefined|
| **customPrompt** | [**string**] | Custom prompt for video analysis | (optional) defaults to undefined|
| **transcript** | [**string**] | Video transcript for enhanced analysis (txt or vtt) | (optional) defaults to undefined|


### Return type

**VideoAnalysisResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Video analysis completed successfully |  -  |
|**400** | Invalid file or analysis failed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **aiControllerGenerateProductScript**
> GenerateProductScriptResponseDto aiControllerGenerateProductScript(generateProductScriptRequestDto)

Generates an AI-powered TikTok script for a specific product from Amazon or TikTok Shop.     Simply paste the product URL or product ID - the system will automatically detect the platform.     Supports Amazon URLs (amazon.com/dp/ASIN), TikTok Shop URLs (tiktok.com/shop/pdp/ID), or just the product IDs directly.

### Example

```typescript
import {
    AIAnalysisApi,
    Configuration,
    GenerateProductScriptRequestDto
} from './api';

const configuration = new Configuration();
const apiInstance = new AIAnalysisApi(configuration);

let generateProductScriptRequestDto: GenerateProductScriptRequestDto; //

const { status, data } = await apiInstance.aiControllerGenerateProductScript(
    generateProductScriptRequestDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **generateProductScriptRequestDto** | **GenerateProductScriptRequestDto**|  | |


### Return type

**GenerateProductScriptResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Product script generated successfully |  -  |
|**400** | Invalid product ID or script generation failed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **aiControllerGetScriptById**
> aiControllerGetScriptById()

Retrieve a specific script by ID. Only the script owner can access their scripts.

### Example

```typescript
import {
    AIAnalysisApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new AIAnalysisApi(configuration);

let id: string; //Script ID to retrieve (default to undefined)

const { status, data } = await apiInstance.aiControllerGetScriptById(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | Script ID to retrieve | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Script retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **aiControllerGetUserScripts**
> UserScriptsResponseDto aiControllerGetUserScripts()

Retrieve paginated list of scripts generated by the authenticated user

### Example

```typescript
import {
    AIAnalysisApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new AIAnalysisApi(configuration);

let page: number; //Page number for pagination (default: 1) (optional) (default to undefined)
let limit: number; //Number of items per page (default: 10, max: 50) (optional) (default to undefined)

const { status, data } = await apiInstance.aiControllerGetUserScripts(
    page,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] | Page number for pagination (default: 1) | (optional) defaults to undefined|
| **limit** | [**number**] | Number of items per page (default: 10, max: 50) | (optional) defaults to undefined|


### Return type

**UserScriptsResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | User scripts retrieved successfully |  -  |
|**400** | Invalid pagination parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **aiControllerUpdateScript**
> aiControllerUpdateScript(updateScriptDto)

Updates the data dump of an existing AI-generated script. Only the script owner can update their scripts.

### Example

```typescript
import {
    AIAnalysisApi,
    Configuration,
    UpdateScriptDto
} from './api';

const configuration = new Configuration();
const apiInstance = new AIAnalysisApi(configuration);

let id: string; //Script ID to update (default to undefined)
let updateScriptDto: UpdateScriptDto; //

const { status, data } = await apiInstance.aiControllerUpdateScript(
    id,
    updateScriptDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateScriptDto** | **UpdateScriptDto**|  | |
| **id** | [**string**] | Script ID to update | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Script updated successfully |  -  |
|**404** | Script not found or access denied |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# UserApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**userControllerCreateProfile**](#usercontrollercreateprofile) | **POST** /v1/api/user/create-profile | Create user profile|
|[**userControllerGetProfile**](#usercontrollergetprofile) | **GET** /v1/api/user/profile | Get user profile|
|[**userControllerGetSavedProducts**](#usercontrollergetsavedproducts) | **GET** /v1/api/user/saved-products | Get user\&#39;s saved products with pagination|
|[**userControllerGetSavedVideos**](#usercontrollergetsavedvideos) | **GET** /v1/api/user/saved-videos | Get user\&#39;s saved videos with pagination|
|[**userControllerGetScriptById**](#usercontrollergetscriptbyid) | **GET** /v1/api/user/scripts/{id} | Get a single script by ID|
|[**userControllerGetSubscription**](#usercontrollergetsubscription) | **GET** /v1/api/user/subscription | Get user subscription details|
|[**userControllerGetSubscriptionStatus**](#usercontrollergetsubscriptionstatus) | **GET** /v1/api/user/subscription-status | Check if user has an active subscription|
|[**userControllerGetTikTokStats**](#usercontrollergettiktokstats) | **GET** /v1/api/user/tiktok-stats | Get user\&#39;s TikTok stats (followers, following, likes, videos, avatar)|
|[**userControllerGetUsage**](#usercontrollergetusage) | **GET** /v1/api/user/usage | Get user\&#39;s tier limits and current usage for all limit types|
|[**userControllerGetUserScriptCount**](#usercontrollergetuserscriptcount) | **GET** /v1/api/user/scripts/count | Get count of scripts created by user|
|[**userControllerGetUserScripts**](#usercontrollergetuserscripts) | **GET** /v1/api/user/scripts | Get paginated user scripts|
|[**userControllerRemoveSavedProduct**](#usercontrollerremovesavedproduct) | **DELETE** /v1/api/user/saved-products/{productId} | Remove a product from user\&#39;s saved products|
|[**userControllerRemoveSavedVideo**](#usercontrollerremovesavedvideo) | **DELETE** /v1/api/user/saved-videos/{videoId} | Remove a video from user\&#39;s saved videos|
|[**userControllerSaveProduct**](#usercontrollersaveproduct) | **POST** /v1/api/user/saved-products | Save a product to user\&#39;s saved products|
|[**userControllerSaveVideo**](#usercontrollersavevideo) | **POST** /v1/api/user/saved-videos | Save a video to user\&#39;s saved videos|
|[**userControllerUpdateProfile**](#usercontrollerupdateprofile) | **PUT** /v1/api/user/profile | Update user profile|
|[**userControllerUpdateScript**](#usercontrollerupdatescript) | **PUT** /v1/api/user/scripts/{id} | Update an existing AI-generated script|
|[**userControllerUpdateToltPartnerCustomerId**](#usercontrollerupdatetoltpartnercustomerid) | **PUT** /v1/api/user/tolt-partner/customer-id | Update Tolt partner customer ID and referral info|
|[**userControllerUpgradePlan**](#usercontrollerupgradeplan) | **POST** /v1/api/user/upgrade | Upgrade user plan|

# **userControllerCreateProfile**
> UserProfileResponseDto userControllerCreateProfile(createProfileDto)


### Example

```typescript
import {
    UserApi,
    Configuration,
    CreateProfileDto
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let createProfileDto: CreateProfileDto; //

const { status, data } = await apiInstance.userControllerCreateProfile(
    createProfileDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createProfileDto** | **CreateProfileDto**|  | |


### Return type

**UserProfileResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | User profile created successfully |  -  |
|**400** | Bad request - Invalid input data |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetProfile**
> UserProfileResponseDto userControllerGetProfile()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

const { status, data } = await apiInstance.userControllerGetProfile();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**UserProfileResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | User profile retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetSavedProducts**
> PaginatedSavedProductsResponseDto userControllerGetSavedProducts()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let page: number; //Page number for pagination (optional) (default to undefined)
let limit: number; //Number of items per page (optional) (default to undefined)

const { status, data } = await apiInstance.userControllerGetSavedProducts(
    page,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] | Page number for pagination | (optional) defaults to undefined|
| **limit** | [**number**] | Number of items per page | (optional) defaults to undefined|


### Return type

**PaginatedSavedProductsResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Saved products retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetSavedVideos**
> PaginatedSavedVideosResponseDto userControllerGetSavedVideos()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let page: number; //Page number for pagination (optional) (default to undefined)
let limit: number; //Number of items per page (optional) (default to undefined)

const { status, data } = await apiInstance.userControllerGetSavedVideos(
    page,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] | Page number for pagination | (optional) defaults to undefined|
| **limit** | [**number**] | Number of items per page | (optional) defaults to undefined|


### Return type

**PaginatedSavedVideosResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Saved videos retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetScriptById**
> userControllerGetScriptById()

Retrieve a specific script by ID. Only the script owner can access their scripts.

### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let id: string; //Script ID to retrieve (default to undefined)

const { status, data } = await apiInstance.userControllerGetScriptById(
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

# **userControllerGetSubscription**
> SubscriptionResponseDto userControllerGetSubscription()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

const { status, data } = await apiInstance.userControllerGetSubscription();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**SubscriptionResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | User subscription details retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetSubscriptionStatus**
> SubscriptionStatusResponseDto userControllerGetSubscriptionStatus()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

const { status, data } = await apiInstance.userControllerGetSubscriptionStatus();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**SubscriptionStatusResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Subscription status checked successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetTikTokStats**
> TikTokStatsResponseDto userControllerGetTikTokStats()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

const { status, data } = await apiInstance.userControllerGetTikTokStats();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**TikTokStatsResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | TikTok stats retrieved successfully |  -  |
|**404** | TikTok account not connected or stats unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetUsage**
> UsageResponseDto userControllerGetUsage()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

const { status, data } = await apiInstance.userControllerGetUsage();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**UsageResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | User usage retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetUserScriptCount**
> ScriptCountResponseDto userControllerGetUserScriptCount()

Retrieve the total number of scripts created by the authenticated user. Optionally filter by timeframe.

### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let timeFrame: 1 | 7 | 30 | 90 | 180; //Filter by time frame (1, 7, 30, 90, 180 days). If not provided, returns total count of all scripts. (optional) (default to undefined)

const { status, data } = await apiInstance.userControllerGetUserScriptCount(
    timeFrame
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **timeFrame** | [**1 | 7 | 30 | 90 | 180**]**Array<1 &#124; 7 &#124; 30 &#124; 90 &#124; 180>** | Filter by time frame (1, 7, 30, 90, 180 days). If not provided, returns total count of all scripts. | (optional) defaults to undefined|


### Return type

**ScriptCountResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Script count retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerGetUserScripts**
> UserScriptsResponseDto userControllerGetUserScripts()

Retrieve paginated list of scripts generated by the authenticated user

### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let page: number; //Page number for pagination (default: 1) (optional) (default to undefined)
let limit: number; //Number of items per page (default: 10, max: 50) (optional) (default to undefined)

const { status, data } = await apiInstance.userControllerGetUserScripts(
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

# **userControllerRemoveSavedProduct**
> userControllerRemoveSavedProduct()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let productId: string; //Product ID to remove from saved products (default to undefined)

const { status, data } = await apiInstance.userControllerRemoveSavedProduct(
    productId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **productId** | [**string**] | Product ID to remove from saved products | defaults to undefined|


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
|**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerRemoveSavedVideo**
> userControllerRemoveSavedVideo()


### Example

```typescript
import {
    UserApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let videoId: string; //Video ID to remove from saved videos (default to undefined)

const { status, data } = await apiInstance.userControllerRemoveSavedVideo(
    videoId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **videoId** | [**string**] | Video ID to remove from saved videos | defaults to undefined|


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
|**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerSaveProduct**
> ProductResponseDto userControllerSaveProduct(saveProductDto)


### Example

```typescript
import {
    UserApi,
    Configuration,
    SaveProductDto
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let saveProductDto: SaveProductDto; //

const { status, data } = await apiInstance.userControllerSaveProduct(
    saveProductDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **saveProductDto** | **SaveProductDto**|  | |


### Return type

**ProductResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Product saved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerSaveVideo**
> VideoResponseDto userControllerSaveVideo(saveVideoDto)


### Example

```typescript
import {
    UserApi,
    Configuration,
    SaveVideoDto
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let saveVideoDto: SaveVideoDto; //

const { status, data } = await apiInstance.userControllerSaveVideo(
    saveVideoDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **saveVideoDto** | **SaveVideoDto**|  | |


### Return type

**VideoResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Video saved successfully |  -  |
|**404** | User profile not found - please create profile first |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerUpdateProfile**
> UserProfileResponseDto userControllerUpdateProfile(updateProfileDto)


### Example

```typescript
import {
    UserApi,
    Configuration,
    UpdateProfileDto
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let updateProfileDto: UpdateProfileDto; //

const { status, data } = await apiInstance.userControllerUpdateProfile(
    updateProfileDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateProfileDto** | **UpdateProfileDto**|  | |


### Return type

**UserProfileResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | User profile updated successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerUpdateScript**
> userControllerUpdateScript(updateScriptDto)

Updates the data dump of an existing AI-generated script. Only the script owner can update their scripts.

### Example

```typescript
import {
    UserApi,
    Configuration,
    UpdateScriptDto
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let id: string; //Script ID to update (default to undefined)
let updateScriptDto: UpdateScriptDto; //

const { status, data } = await apiInstance.userControllerUpdateScript(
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

# **userControllerUpdateToltPartnerCustomerId**
> userControllerUpdateToltPartnerCustomerId(userControllerUpdateToltPartnerCustomerIdRequest)

Links a Tolt customer ID and referral partner ID to an existing Tolt partner after window.tolt.signup() is called

### Example

```typescript
import {
    UserApi,
    Configuration,
    UserControllerUpdateToltPartnerCustomerIdRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let userControllerUpdateToltPartnerCustomerIdRequest: UserControllerUpdateToltPartnerCustomerIdRequest; //

const { status, data } = await apiInstance.userControllerUpdateToltPartnerCustomerId(
    userControllerUpdateToltPartnerCustomerIdRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **userControllerUpdateToltPartnerCustomerIdRequest** | **UserControllerUpdateToltPartnerCustomerIdRequest**|  | |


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
|**200** | Tolt partner customer ID updated successfully |  -  |
|**404** | User or Tolt partner not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **userControllerUpgradePlan**
> UserProfileResponseDto userControllerUpgradePlan(upgradePlanDto)


### Example

```typescript
import {
    UserApi,
    Configuration,
    UpgradePlanDto
} from './api';

const configuration = new Configuration();
const apiInstance = new UserApi(configuration);

let upgradePlanDto: UpgradePlanDto; //

const { status, data } = await apiInstance.userControllerUpgradePlan(
    upgradePlanDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **upgradePlanDto** | **UpgradePlanDto**|  | |


### Return type

**UserProfileResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | User plan upgraded successfully |  -  |
|**400** | Bad request - Invalid plan or input data |  -  |
|**401** | Unauthorized - Invalid or missing JWT token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# AuthenticationApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**authControllerDisconnectTikTok**](#authcontrollerdisconnecttiktok) | **DELETE** /v1/auth/tiktok | Disconnect TikTok account|
|[**authControllerGetProfile**](#authcontrollergetprofile) | **GET** /v1/auth/profile | Get user profile|
|[**authControllerHandleTikTokCallback**](#authcontrollerhandletiktokcallback) | **GET** /v1/auth/tiktok/callback | Handle TikTok OAuth callback|
|[**authControllerInitiateTikTokAuth**](#authcontrollerinitiatetiktokauth) | **GET** /v1/auth/tiktok | Initiate TikTok OAuth flow|
|[**authControllerRefreshToken**](#authcontrollerrefreshtoken) | **POST** /v1/auth/refresh | Refresh access token|
|[**authControllerRequestOtp**](#authcontrollerrequestotp) | **POST** /v1/auth/request-otp | Request OTP for authentication|
|[**authControllerSignOut**](#authcontrollersignout) | **POST** /v1/auth/signout | Sign out user|
|[**authControllerVerifyOtp**](#authcontrollerverifyotp) | **POST** /v1/auth/verify-otp | Verify OTP and authenticate user|

# **authControllerDisconnectTikTok**
> AuthControllerDisconnectTikTok200Response authControllerDisconnectTikTok()


### Example

```typescript
import {
    AuthenticationApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new AuthenticationApi(configuration);

const { status, data } = await apiInstance.authControllerDisconnectTikTok();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**AuthControllerDisconnectTikTok200Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | TikTok account disconnected successfully |  -  |
|**400** | Bad request - TikTok account not connected or user not found |  -  |
|**401** | Unauthorized - JWT token required |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **authControllerGetProfile**
> UserResponseDto authControllerGetProfile()


### Example

```typescript
import {
    AuthenticationApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new AuthenticationApi(configuration);

const { status, data } = await apiInstance.authControllerGetProfile();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**UserResponseDto**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | User profile retrieved successfully |  -  |
|**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **authControllerHandleTikTokCallback**
> authControllerHandleTikTokCallback()


### Example

```typescript
import {
    AuthenticationApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new AuthenticationApi(configuration);

let state: string; //Supabase user ID (always present) (default to undefined)
let code: string; //Authorization code (present on success only) (optional) (default to undefined)
let error: string; //Error code (present on failure only) (optional) (default to undefined)
let errorDescription: string; //Error description (present on failure only) (optional) (default to undefined)

const { status, data } = await apiInstance.authControllerHandleTikTokCallback(
    state,
    code,
    error,
    errorDescription
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **state** | [**string**] | Supabase user ID (always present) | defaults to undefined|
| **code** | [**string**] | Authorization code (present on success only) | (optional) defaults to undefined|
| **error** | [**string**] | Error code (present on failure only) | (optional) defaults to undefined|
| **errorDescription** | [**string**] | Error description (present on failure only) | (optional) defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**302** | Redirects to frontend with auth result |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **authControllerInitiateTikTokAuth**
> AuthControllerInitiateTikTokAuth200Response authControllerInitiateTikTokAuth()


### Example

```typescript
import {
    AuthenticationApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new AuthenticationApi(configuration);

let redirectPath: string; //Path to redirect to after OAuth (defaults to /onboarding) (optional) (default to undefined)

const { status, data } = await apiInstance.authControllerInitiateTikTokAuth(
    redirectPath
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **redirectPath** | [**string**] | Path to redirect to after OAuth (defaults to /onboarding) | (optional) defaults to undefined|


### Return type

**AuthControllerInitiateTikTokAuth200Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Returns TikTok OAuth URL |  -  |
|**401** | Unauthorized - JWT token required |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **authControllerRefreshToken**
> AuthResponseDto authControllerRefreshToken(refreshTokenDto)


### Example

```typescript
import {
    AuthenticationApi,
    Configuration,
    RefreshTokenDto
} from './api';

const configuration = new Configuration();
const apiInstance = new AuthenticationApi(configuration);

let refreshTokenDto: RefreshTokenDto; //

const { status, data } = await apiInstance.authControllerRefreshToken(
    refreshTokenDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **refreshTokenDto** | **RefreshTokenDto**|  | |


### Return type

**AuthResponseDto**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Token refreshed successfully |  -  |
|**401** | Invalid refresh token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **authControllerRequestOtp**
> authControllerRequestOtp(requestOtpDto)


### Example

```typescript
import {
    AuthenticationApi,
    Configuration,
    RequestOtpDto
} from './api';

const configuration = new Configuration();
const apiInstance = new AuthenticationApi(configuration);

let requestOtpDto: RequestOtpDto; //

const { status, data } = await apiInstance.authControllerRequestOtp(
    requestOtpDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **requestOtpDto** | **RequestOtpDto**|  | |


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OTP sent successfully |  -  |
|**400** | Bad request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **authControllerSignOut**
> authControllerSignOut()


### Example

```typescript
import {
    AuthenticationApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new AuthenticationApi(configuration);

const { status, data } = await apiInstance.authControllerSignOut();
```

### Parameters
This endpoint does not have any parameters.


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Signed out successfully |  -  |
|**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **authControllerVerifyOtp**
> AuthResponseDto authControllerVerifyOtp(verifyOtpDto)


### Example

```typescript
import {
    AuthenticationApi,
    Configuration,
    VerifyOtpDto
} from './api';

const configuration = new Configuration();
const apiInstance = new AuthenticationApi(configuration);

let verifyOtpDto: VerifyOtpDto; //

const { status, data } = await apiInstance.authControllerVerifyOtp(
    verifyOtpDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **verifyOtpDto** | **VerifyOtpDto**|  | |


### Return type

**AuthResponseDto**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OTP verified successfully |  -  |
|**401** | Invalid OTP code |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# StripeApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**stripeControllerCreateBillingPortalSession**](#stripecontrollercreatebillingportalsession) | **POST** /v1/stripe/create-billing-portal-session | Create Stripe billing portal session|
|[**stripeControllerCreateCheckoutSession**](#stripecontrollercreatecheckoutsession) | **POST** /v1/stripe/create-checkout-session | Create Stripe checkout session for subscription|
|[**stripeControllerGetBillingOverview**](#stripecontrollergetbillingoverview) | **GET** /v1/stripe/billing-overview | Get billing overview for current user|
|[**stripeControllerGetPricing**](#stripecontrollergetpricing) | **GET** /v1/stripe/pricing | Get Stripe pricing information|
|[**stripeControllerVerifyCheckoutSession**](#stripecontrollerverifycheckoutsession) | **POST** /v1/stripe/verify-checkout-session | Verify Stripe checkout session|
|[**webhooksControllerStripeWebhook**](#webhookscontrollerstripewebhook) | **POST** /v1/webhooks/stripe | Stripe webhook endpoint|

# **stripeControllerCreateBillingPortalSession**
> BillingPortalResponseDto stripeControllerCreateBillingPortalSession()


### Example

```typescript
import {
    StripeApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StripeApi(configuration);

const { status, data } = await apiInstance.stripeControllerCreateBillingPortalSession();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**BillingPortalResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Billing portal session created successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stripeControllerCreateCheckoutSession**
> CheckoutSessionResponseDto stripeControllerCreateCheckoutSession(createCheckoutSessionDto)


### Example

```typescript
import {
    StripeApi,
    Configuration,
    CreateCheckoutSessionDto
} from './api';

const configuration = new Configuration();
const apiInstance = new StripeApi(configuration);

let createCheckoutSessionDto: CreateCheckoutSessionDto; //

const { status, data } = await apiInstance.stripeControllerCreateCheckoutSession(
    createCheckoutSessionDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createCheckoutSessionDto** | **CreateCheckoutSessionDto**|  | |


### Return type

**CheckoutSessionResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Checkout session created successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stripeControllerGetBillingOverview**
> BillingOverviewResponseDto stripeControllerGetBillingOverview()


### Example

```typescript
import {
    StripeApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StripeApi(configuration);

const { status, data } = await apiInstance.stripeControllerGetBillingOverview();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**BillingOverviewResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Billing overview retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stripeControllerGetPricing**
> PricingResponseDto stripeControllerGetPricing()


### Example

```typescript
import {
    StripeApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StripeApi(configuration);

const { status, data } = await apiInstance.stripeControllerGetPricing();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**PricingResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Pricing information retrieved successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stripeControllerVerifyCheckoutSession**
> VerifyCheckoutSessionResponseDto stripeControllerVerifyCheckoutSession(verifyCheckoutSessionDto)


### Example

```typescript
import {
    StripeApi,
    Configuration,
    VerifyCheckoutSessionDto
} from './api';

const configuration = new Configuration();
const apiInstance = new StripeApi(configuration);

let verifyCheckoutSessionDto: VerifyCheckoutSessionDto; //

const { status, data } = await apiInstance.stripeControllerVerifyCheckoutSession(
    verifyCheckoutSessionDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **verifyCheckoutSessionDto** | **VerifyCheckoutSessionDto**|  | |


### Return type

**VerifyCheckoutSessionResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Checkout session verification result |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **webhooksControllerStripeWebhook**
> webhooksControllerStripeWebhook()


### Example

```typescript
import {
    StripeApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StripeApi(configuration);

let stripeSignature: string; // (default to undefined)

const { status, data } = await apiInstance.webhooksControllerStripeWebhook(
    stripeSignature
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **stripeSignature** | [**string**] |  | defaults to undefined|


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
|**200** | Webhook received successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


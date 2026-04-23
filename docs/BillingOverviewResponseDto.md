# BillingOverviewResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hasSubscription** | **boolean** | Whether user has an active subscription | [default to undefined]
**plan** | **string** | Plan name | [optional] [default to undefined]
**status** | **string** | Subscription status | [optional] [default to undefined]
**price** | **number** | Price in cents | [optional] [default to undefined]
**currency** | **string** | Currency code | [optional] [default to undefined]
**interval** | **string** | Billing interval (month/year) | [optional] [default to undefined]
**currentPeriodStart** | **number** | Current period start timestamp in milliseconds | [optional] [default to undefined]
**currentPeriodEnd** | **number** | Current period end timestamp in milliseconds | [optional] [default to undefined]
**nextInvoice** | [**NextInvoiceDto**](NextInvoiceDto.md) | Next invoice information | [optional] [default to undefined]
**invoices** | **Array&lt;string&gt;** | Billing history invoices | [optional] [default to undefined]
**paymentMethodLastFour** | **string** | Payment method last 4 digits | [optional] [default to undefined]
**paymentMethodType** | **string** | Payment method type | [optional] [default to undefined]

## Example

```typescript
import { BillingOverviewResponseDto } from './api';

const instance: BillingOverviewResponseDto = {
    hasSubscription,
    plan,
    status,
    price,
    currency,
    interval,
    currentPeriodStart,
    currentPeriodEnd,
    nextInvoice,
    invoices,
    paymentMethodLastFour,
    paymentMethodType,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

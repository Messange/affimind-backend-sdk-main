# CreateCheckoutSessionDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**priceId** | **string** | Price ID from Stripe for the subscription plan | [default to undefined]
**successUrl** | **string** | Success URL to redirect after successful payment | [default to undefined]
**cancelUrl** | **string** | Cancel URL to redirect if payment is cancelled | [default to undefined]
**plan** | **string** | User plan type | [default to undefined]
**toltReferralId** | **string** | Tolt referral ID for tracking | [optional] [default to undefined]

## Example

```typescript
import { CreateCheckoutSessionDto } from './api';

const instance: CreateCheckoutSessionDto = {
    priceId,
    successUrl,
    cancelUrl,
    plan,
    toltReferralId,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

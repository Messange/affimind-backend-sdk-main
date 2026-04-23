# SubscriptionStatusResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hasActiveSubscription** | **boolean** | Whether the user has an active paid subscription | [default to undefined]
**plan** | **string** | The user\&#39;s current plan | [default to undefined]
**subscriptionId** | **string** | The subscription ID if active | [optional] [default to undefined]
**status** | **string** | The subscription status | [optional] [default to undefined]

## Example

```typescript
import { SubscriptionStatusResponseDto } from './api';

const instance: SubscriptionStatusResponseDto = {
    hasActiveSubscription,
    plan,
    subscriptionId,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

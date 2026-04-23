# SubscriptionResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan** | **string** | User\&#39;s current plan | [default to undefined]
**isActive** | **boolean** | Whether the subscription is currently active | [default to undefined]
**subscriptionStartDate** | **string** | Subscription start date | [optional] [default to undefined]
**subscriptionEndDate** | **string** | Subscription end date | [optional] [default to undefined]

## Example

```typescript
import { SubscriptionResponseDto } from './api';

const instance: SubscriptionResponseDto = {
    plan,
    isActive,
    subscriptionStartDate,
    subscriptionEndDate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

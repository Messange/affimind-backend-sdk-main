# LimitUsageDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**used** | **number** | Current usage count | [default to undefined]
**remaining** | **number** | Remaining usage available | [default to undefined]
**limit** | **number** | Total limit for this time period | [default to undefined]
**isLimited** | **boolean** | Whether the limit has been exceeded | [default to undefined]
**reset** | **number** | Unix timestamp when the limit resets | [default to undefined]
**resetAt** | **string** | ISO date string when the limit resets | [default to undefined]

## Example

```typescript
import { LimitUsageDto } from './api';

const instance: LimitUsageDto = {
    used,
    remaining,
    limit,
    isLimited,
    reset,
    resetAt,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

# BatchMetricChangeRequestDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**videoIds** | **Array&lt;string&gt;** | Array of video IDs to calculate metric change for | [default to undefined]
**metric** | **string** | Metric type to calculate change for | [default to undefined]
**timeFrame** | **number** | Time frame in days for calculating metric change (default: 1 day) | [optional] [default to TimeFrameEnum_NUMBER_1]

## Example

```typescript
import { BatchMetricChangeRequestDto } from './api';

const instance: BatchMetricChangeRequestDto = {
    videoIds,
    metric,
    timeFrame,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

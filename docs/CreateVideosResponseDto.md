# CreateVideosResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**videos** | [**Array&lt;VideoResponseDto&gt;**](VideoResponseDto.md) | Successfully processed videos | [default to undefined]
**failedUrls** | **Array&lt;string&gt;** | URLs that failed to process | [default to undefined]

## Example

```typescript
import { CreateVideosResponseDto } from './api';

const instance: CreateVideosResponseDto = {
    videos,
    failedUrls,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

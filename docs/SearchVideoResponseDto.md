# SearchVideoResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**videos** | [**Array&lt;VideoResponseDto&gt;**](VideoResponseDto.md) | Array of videos with trending scores | [default to undefined]
**total** | **number** | Total number of videos matching the filter criteria | [default to undefined]
**page** | **number** | Current page number | [default to undefined]
**limit** | **number** | Number of videos per page | [default to undefined]
**totalPages** | **number** | Total number of pages | [default to undefined]

## Example

```typescript
import { SearchVideoResponseDto } from './api';

const instance: SearchVideoResponseDto = {
    videos,
    total,
    page,
    limit,
    totalPages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

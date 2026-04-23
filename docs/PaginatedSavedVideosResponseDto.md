# PaginatedSavedVideosResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **number** | Current page number | [default to undefined]
**limit** | **number** | Number of items per page | [default to undefined]
**total** | **number** | Total number of items | [default to undefined]
**totalPages** | **number** | Total number of pages | [default to undefined]
**hasNext** | **boolean** | Whether there is a next page | [default to undefined]
**hasPrev** | **boolean** | Whether there is a previous page | [default to undefined]
**data** | [**Array&lt;VideoResponseDto&gt;**](VideoResponseDto.md) | Array of saved videos | [default to undefined]

## Example

```typescript
import { PaginatedSavedVideosResponseDto } from './api';

const instance: PaginatedSavedVideosResponseDto = {
    page,
    limit,
    total,
    totalPages,
    hasNext,
    hasPrev,
    data,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

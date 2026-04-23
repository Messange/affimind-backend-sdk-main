# SearchProductsResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products** | [**Array&lt;ProductResponseDto&gt;**](ProductResponseDto.md) | Array of products | [default to undefined]
**total** | **number** | Total number of products matching the criteria | [default to undefined]
**page** | **number** | Current page number | [default to undefined]
**limit** | **number** | Number of products per page | [default to undefined]
**totalPages** | **number** | Total number of pages | [default to undefined]
**filters** | **object** | Applied filters | [default to undefined]

## Example

```typescript
import { SearchProductsResponseDto } from './api';

const instance: SearchProductsResponseDto = {
    products,
    total,
    page,
    limit,
    totalPages,
    filters,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

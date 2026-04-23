# ProductTimelineDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Timeline entry ID | [default to undefined]
**productId** | **string** | Product ID | [default to undefined]
**rating** | **number** | Rating at this point in time | [default to undefined]
**reviewCount** | **number** | Review count at this point in time | [default to undefined]
**soldCount** | **number** | Sold count at this point in time | [default to undefined]
**gmv** | **number** | GMV at this point in time | [default to undefined]
**price** | **number** | Price at this point in time | [default to undefined]
**ratingDiff** | **number** | Difference in rating from previous entry | [default to undefined]
**reviewCountDiff** | **number** | Difference in review count from previous entry | [default to undefined]
**soldCountDiff** | **number** | Difference in sold count from previous entry | [default to undefined]
**gmvDiff** | **number** | Difference in GMV from previous entry | [default to undefined]
**priceDiff** | **number** | Difference in price from previous entry | [default to undefined]
**createdAt** | **string** | Created at | [default to undefined]

## Example

```typescript
import { ProductTimelineDto } from './api';

const instance: ProductTimelineDto = {
    id,
    productId,
    rating,
    reviewCount,
    soldCount,
    gmv,
    price,
    ratingDiff,
    reviewCountDiff,
    soldCountDiff,
    gmvDiff,
    priceDiff,
    createdAt,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

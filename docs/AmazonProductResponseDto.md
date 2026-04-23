# AmazonProductResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Amazon Standard Identification Number | [default to undefined]
**name** | **string** | Product name | [default to undefined]
**brand** | **string** | Product brand | [default to undefined]
**msrp** | **number** | Product MSRP (Manufacturer\&#39;s Suggested Retail Price) | [default to undefined]
**price** | **number** | Current product price | [default to undefined]
**discount** | **number** | Product discount percentage (0-100) | [default to undefined]
**rating** | **number** | Product rating | [default to undefined]
**reviewCount** | **number** | Number of reviews | [default to undefined]
**description** | **string** | Product description | [default to undefined]
**images** | **Array&lt;string&gt;** | Product images | [default to undefined]
**isActive** | **boolean** | Whether the product is currently active | [default to undefined]
**dataDump** | **object** | Raw product data from Keepa API (not exposed in response) | [optional] [default to undefined]

## Example

```typescript
import { AmazonProductResponseDto } from './api';

const instance: AmazonProductResponseDto = {
    id,
    name,
    brand,
    msrp,
    price,
    discount,
    rating,
    reviewCount,
    description,
    images,
    isActive,
    dataDump,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

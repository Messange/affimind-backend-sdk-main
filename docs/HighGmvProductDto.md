# HighGmvProductDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Product ID | [default to undefined]
**name** | **string** | Product name | [default to undefined]
**price** | **number** | Product price | [default to undefined]
**msrp** | **number** | Product MSRP (Manufacturer\&#39;s Suggested Retail Price) | [default to undefined]
**discount** | **number** | Product discount percentage (0-100) | [default to undefined]
**rating** | **number** | Product rating | [default to undefined]
**reviewCount** | **number** | Number of reviews | [default to undefined]
**soldCount** | **number** | Number of items sold | [default to undefined]
**currentGmv** | **number** | Current Gross Merchandise Value | [default to undefined]
**gmvGrowth** | **number** | GMV Growth over the specified period | [default to undefined]
**topCreatorConcentration** | **number** | Top Creator Concentration - percentage of views owned by top 5 creators | [default to undefined]
**opportunityScore** | **number** | Opportunity Score - 0-100 score indicating product promotion opportunity | [default to undefined]
**description** | **string** | Product description | [default to undefined]
**images** | **Array&lt;string&gt;** | Product images | [default to undefined]
**brand** | [**BrandResponseDto**](BrandResponseDto.md) | Brand information | [default to undefined]
**productCategories** | [**Array&lt;ProductCategoryResponseDto&gt;**](ProductCategoryResponseDto.md) | Product categories | [default to undefined]
**createdAt** | **string** | Product created date | [default to undefined]
**updatedAt** | **string** | Product updated date | [default to undefined]
**affiliateLink** | **string** | Affiliate link for the product | [optional] [default to undefined]
**affiliateCommissionRate** | **number** | Affiliate commission rate | [optional] [default to undefined]
**affiliateLinkEarnAmount** | **number** | Affiliate link earn amount | [optional] [default to undefined]
**customAffiliateLink** | **string** | Custom affiliate link for the product | [optional] [default to undefined]
**customAffiliateCommissionRate** | **number** | Custom affiliate commission rate | [optional] [default to undefined]
**customAffiliateLinkEarnAmount** | **number** | Custom affiliate link earn amount | [optional] [default to undefined]

## Example

```typescript
import { HighGmvProductDto } from './api';

const instance: HighGmvProductDto = {
    id,
    name,
    price,
    msrp,
    discount,
    rating,
    reviewCount,
    soldCount,
    currentGmv,
    gmvGrowth,
    topCreatorConcentration,
    opportunityScore,
    description,
    images,
    brand,
    productCategories,
    createdAt,
    updatedAt,
    affiliateLink,
    affiliateCommissionRate,
    affiliateLinkEarnAmount,
    customAffiliateLink,
    customAffiliateCommissionRate,
    customAffiliateLinkEarnAmount,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

# ProductResponseDto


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
**gmv** | **number** | Gross Merchandise Value | [default to undefined]
**topCreatorConcentration** | **number** | Top Creator Concentration - percentage of views owned by top 5 creators | [default to undefined]
**opportunityScore** | **number** | Opportunity Score - 0-100 score indicating product promotion opportunity | [default to undefined]
**description** | **string** | Product description | [default to undefined]
**images** | **Array&lt;string&gt;** | Product images | [default to undefined]
**brand** | [**BrandResponseDto**](BrandResponseDto.md) | Brand information | [default to undefined]
**productCategories** | [**Array&lt;ProductCategoryResponseDto&gt;**](ProductCategoryResponseDto.md) | Product categories | [default to undefined]
**gmvChange24h** | **number** | GMV change in the last 24 hours | [optional] [default to undefined]
**gmvChange7d** | **number** | GMV change in the last 7 days | [optional] [default to undefined]
**gmvChange30d** | **number** | GMV change in the last 30 days | [optional] [default to undefined]
**gmvChange90d** | **number** | GMV change in the last 90 days | [optional] [default to undefined]
**gmvChange180d** | **number** | GMV change in the last 180 days | [optional] [default to undefined]
**gmvChangePercent24h** | **number** | GMV percent change in the last 24 hours | [optional] [default to undefined]
**gmvChangePercent7d** | **number** | GMV percent change in the last 7 days | [optional] [default to undefined]
**gmvChangePercent30d** | **number** | GMV percent change in the last 30 days | [optional] [default to undefined]
**gmvChangePercent90d** | **number** | GMV percent change in the last 90 days | [optional] [default to undefined]
**gmvChangePercent180d** | **number** | GMV percent change in the last 180 days | [optional] [default to undefined]
**totalVideos** | **number** | Total number of videos for this product | [default to undefined]
**totalCreators** | **number** | Total number of creators for this product | [default to undefined]
**timeFilteredGmv** | **number** | Product GMV within the selected time frame (based on time filter) | [optional] [default to undefined]
**timeFilteredSalesCount** | **number** | Number of product sales within the selected time frame (based on time filter) | [optional] [default to undefined]
**affiliateLink** | **string** | Affiliate link for the product | [optional] [default to undefined]
**affiliateCommissionRate** | **number** | Affiliate commission rate | [optional] [default to undefined]
**affiliateLinkEarnAmount** | **number** | Affiliate link earn amount | [optional] [default to undefined]
**customAffiliateLink** | **string** | Custom affiliate link for the product | [optional] [default to undefined]
**customAffiliateCommissionRate** | **number** | Custom affiliate commission rate | [optional] [default to undefined]
**customAffiliateLinkEarnAmount** | **number** | Custom affiliate link earn amount | [optional] [default to undefined]

## Example

```typescript
import { ProductResponseDto } from './api';

const instance: ProductResponseDto = {
    id,
    name,
    price,
    msrp,
    discount,
    rating,
    reviewCount,
    soldCount,
    gmv,
    topCreatorConcentration,
    opportunityScore,
    description,
    images,
    brand,
    productCategories,
    gmvChange24h,
    gmvChange7d,
    gmvChange30d,
    gmvChange90d,
    gmvChange180d,
    gmvChangePercent24h,
    gmvChangePercent7d,
    gmvChangePercent30d,
    gmvChangePercent90d,
    gmvChangePercent180d,
    totalVideos,
    totalCreators,
    timeFilteredGmv,
    timeFilteredSalesCount,
    affiliateLink,
    affiliateCommissionRate,
    affiliateLinkEarnAmount,
    customAffiliateLink,
    customAffiliateCommissionRate,
    customAffiliateLinkEarnAmount,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

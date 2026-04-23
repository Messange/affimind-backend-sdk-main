# ProductsApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**productsControllerGenerateScript**](#productscontrollergeneratescript) | **POST** /v1/products/script | Generate a TikTok tailored script for a product|
|[**productsControllerGetAiPromptData**](#productscontrollergetaipromptdata) | **GET** /v1/products/product/{id}/ai-prompt-data | Get AI prompt data for a product|
|[**productsControllerGetBatchProductTimelines**](#productscontrollergetbatchproducttimelines) | **POST** /v1/products/timelines/batch | Get product timelines in batch|
|[**productsControllerGetHighGmvProducts**](#productscontrollergethighgmvproducts) | **GET** /v1/products/rankings/high-gmv | Get highest GMV products for all time periods (1, 7, and 30 days)|
|[**productsControllerGetProduct**](#productscontrollergetproduct) | **GET** /v1/products/product/{id} | Get product by ID|
|[**productsControllerGetProductReviews**](#productscontrollergetproductreviews) | **GET** /v1/products/product/{id}/reviews | Get product reviews|
|[**productsControllerGetProductTimeline**](#productscontrollergetproducttimeline) | **GET** /v1/products/product/{id}/timeline | Get product timeline history|
|[**productsControllerGetTopVideosByMetric**](#productscontrollergettopvideosbymetric) | **GET** /v1/products/product/{id}/top-videos | Get top performing videos by metric for a product (up to 100)|
|[**productsControllerSearchAmazonProduct**](#productscontrollersearchamazonproduct) | **GET** /v1/products/amazon/{asin} | Search Amazon product by ASIN|
|[**productsControllerSearchProducts**](#productscontrollersearchproducts) | **GET** /v1/products/search | Search and filter products|
|[**productsControllerTestFetchProduct**](#productscontrollertestfetchproduct) | **GET** /v1/products/test-fetch/{id} | Test fetch product from TikTok API|
|[**productsControllerUpdateScript**](#productscontrollerupdatescript) | **PUT** /v1/products/script/{id} | Update an existing script\&#39;s data dump|

# **productsControllerGenerateScript**
> ScriptContentBundleResponseDto productsControllerGenerateScript(generateProductScriptDto)

Generates an AI-powered TikTok script for product marketing using different styles:             - salesy: Focuses on deals, urgency, and strong call-to-actions             - educational: Focuses on features, benefits, and problem-solving             - storytelling: Creates an emotional journey around the product             - testimonial: Shares personal experiences and results

### Example

```typescript
import {
    ProductsApi,
    Configuration,
    GenerateProductScriptDto
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let generateProductScriptDto: GenerateProductScriptDto; //

const { status, data } = await apiInstance.productsControllerGenerateScript(
    generateProductScriptDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **generateProductScriptDto** | **GenerateProductScriptDto**|  | |


### Return type

**ScriptContentBundleResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Array of 3 script variations generated successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerGetAiPromptData**
> AiPromptDataResponseDto productsControllerGetAiPromptData()

Fetches the top 5 videos for a product and returns structured data for AI prompts including transcripts, hashtags, creator info, and other video elements.

### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let id: string; //Product ID (default to undefined)

const { status, data } = await apiInstance.productsControllerGetAiPromptData(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | Product ID | defaults to undefined|


### Return type

**AiPromptDataResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | AI prompt data successfully retrieved |  -  |
|**404** | Product not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerGetBatchProductTimelines**
> BatchTimelineResponseDto productsControllerGetBatchProductTimelines(batchTimelineRequestDto)

Retrieve timelines for multiple product IDs at once. Provide an array of product IDs and get back all their timelines.

### Example

```typescript
import {
    ProductsApi,
    Configuration,
    BatchTimelineRequestDto
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let batchTimelineRequestDto: BatchTimelineRequestDto; //

const { status, data } = await apiInstance.productsControllerGetBatchProductTimelines(
    batchTimelineRequestDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **batchTimelineRequestDto** | **BatchTimelineRequestDto**|  | |


### Return type

**BatchTimelineResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Batch product timelines successfully retrieved |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerGetHighGmvProducts**
> HighGmvProductsByPeriodDto productsControllerGetHighGmvProducts()


### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

const { status, data } = await apiInstance.productsControllerGetHighGmvProducts();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**HighGmvProductsByPeriodDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | High GMV products successfully retrieved for all periods |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerGetProduct**
> ProductResponseDto productsControllerGetProduct()


### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let id: string; //Product ID (default to undefined)
let region: 'US' | 'GB' | 'ID' | 'MY' | 'TH' | 'VN' | 'PH' | 'SG' | 'JP' | 'ES' | 'IE' | 'DE' | 'FR' | 'IT' | 'MX' | 'BR'; //Region/Country code for external fetching (optional) (default to undefined)

const { status, data } = await apiInstance.productsControllerGetProduct(
    id,
    region
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | Product ID | defaults to undefined|
| **region** | [**&#39;US&#39; | &#39;GB&#39; | &#39;ID&#39; | &#39;MY&#39; | &#39;TH&#39; | &#39;VN&#39; | &#39;PH&#39; | &#39;SG&#39; | &#39;JP&#39; | &#39;ES&#39; | &#39;IE&#39; | &#39;DE&#39; | &#39;FR&#39; | &#39;IT&#39; | &#39;MX&#39; | &#39;BR&#39;**]**Array<&#39;US&#39; &#124; &#39;GB&#39; &#124; &#39;ID&#39; &#124; &#39;MY&#39; &#124; &#39;TH&#39; &#124; &#39;VN&#39; &#124; &#39;PH&#39; &#124; &#39;SG&#39; &#124; &#39;JP&#39; &#124; &#39;ES&#39; &#124; &#39;IE&#39; &#124; &#39;DE&#39; &#124; &#39;FR&#39; &#124; &#39;IT&#39; &#124; &#39;MX&#39; &#124; &#39;BR&#39;>** | Region/Country code for external fetching | (optional) defaults to undefined|


### Return type

**ProductResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Product found successfully |  -  |
|**404** | Product not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerGetProductReviews**
> Array<ProductReviewDto> productsControllerGetProductReviews()


### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let id: string; //Product ID (default to undefined)

const { status, data } = await apiInstance.productsControllerGetProductReviews(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | Product ID | defaults to undefined|


### Return type

**Array<ProductReviewDto>**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Product reviews successfully retrieved |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerGetProductTimeline**
> Array<ProductTimelineDto> productsControllerGetProductTimeline()


### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let id: string; //Product ID (default to undefined)
let timeFrame: 1 | 7 | 30 | 90 | 180; //Filter timeline by time frame (ONE_DAY, SEVEN_DAYS, THIRTY_DAYS, NINETY_DAYS, ONE_HUNDRED_EIGHTY_DAYS). If not provided, returns all timeline entries. (optional) (default to undefined)

const { status, data } = await apiInstance.productsControllerGetProductTimeline(
    id,
    timeFrame
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | Product ID | defaults to undefined|
| **timeFrame** | [**1 | 7 | 30 | 90 | 180**]**Array<1 &#124; 7 &#124; 30 &#124; 90 &#124; 180>** | Filter timeline by time frame (ONE_DAY, SEVEN_DAYS, THIRTY_DAYS, NINETY_DAYS, ONE_HUNDRED_EIGHTY_DAYS). If not provided, returns all timeline entries. | (optional) defaults to undefined|


### Return type

**Array<ProductTimelineDto>**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Product timeline successfully retrieved |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerGetTopVideosByMetric**
> Array<VideoResponseDto> productsControllerGetTopVideosByMetric()


### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let id: string; //Product ID (default to undefined)
let metric: 'likes' | 'shares' | 'views' | 'comments'; //Sort videos by metric: likes, shares, views, or comments (default: views) (optional) (default to undefined)

const { status, data } = await apiInstance.productsControllerGetTopVideosByMetric(
    id,
    metric
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | Product ID | defaults to undefined|
| **metric** | [**&#39;likes&#39; | &#39;shares&#39; | &#39;views&#39; | &#39;comments&#39;**]**Array<&#39;likes&#39; &#124; &#39;shares&#39; &#124; &#39;views&#39; &#124; &#39;comments&#39;>** | Sort videos by metric: likes, shares, views, or comments (default: views) | (optional) defaults to undefined|


### Return type

**Array<VideoResponseDto>**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Top videos successfully retrieved |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerSearchAmazonProduct**
> AmazonProductResponseDto productsControllerSearchAmazonProduct()


### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let asin: string; //Amazon Standard Identification Number (default to undefined)

const { status, data } = await apiInstance.productsControllerSearchAmazonProduct(
    asin
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **asin** | [**string**] | Amazon Standard Identification Number | defaults to undefined|


### Return type

**AmazonProductResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Amazon product found or created successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerSearchProducts**
> SearchProductsResponseDto productsControllerSearchProducts()

Search and filter products with various sorting options including Big Brand (stores with 100k+ GMV in last 30 days)

### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let page: number; //Page number for pagination (optional) (default to undefined)
let limit: number; //Number of items per page (optional) (default to undefined)
let categories: Array<'Baby & Maternity' | 'Pet Supplies' | 'Kitchenware' | 'Phones & Electronics' | 'Home Supplies' | 'Beauty & Personal Care' | 'Health' | 'Food & Beverages' | 'Sports & Outdoor' | 'Womenswear & Underwear' | 'Toys & Hobbies' | 'Fashion Accessories' | 'Automotive & Motorcycle' | 'Furniture' | 'Home Improvement' | 'Tools & Hardware' | 'Books, Magazines & Audio' | 'Household Appliances' | 'Menswear & Underwear' | 'Luggage & Bags' | 'Shoes' | 'Jewelry Accessories & Derivatives' | 'Textiles & Soft Furnishings'>; //Category filter (use category names) (optional) (default to undefined)
let search: string; //Search term - can be a TikTok Shop URL, TikTok product ID (numeric), or keyword for text search. If a product ID or TikTok Shop link is detected, it will attempt to find the product by ID first, then fall back to keyword search. (optional) (default to undefined)
let minPrice: number; //Minimum price filter (optional) (default to undefined)
let maxPrice: number; //Maximum price filter (optional) (default to undefined)
let minRating: number; //Minimum rating filter (optional) (default to undefined)
let minSoldCount: number; //Minimum sold count filter (optional) (default to undefined)
let minDiscount: number; //Minimum discount percentage filter (optional) (default to undefined)
let maxDiscount: number; //Maximum discount percentage filter (optional) (default to undefined)
let sortBy: 'createdAt' | 'price' | 'rating' | 'soldCount' | 'gmv' | 'discount' | 'trending' | 'bigBrand' | 'topCreatorConcentration' | 'opportunityScore'; //Sort by field. Options include: createdAt, price, rating, soldCount, gmv, discount, trending, bigBrand (stores with 100k+ GMV in last 30 days), topCreatorConcentration, opportunityScore (optional) (default to 'gmv')
let sortOrder: 'asc' | 'desc'; //Sort order (optional) (default to 'desc')
let timeFrame: 1 | 7 | 30 | 90 | 180; //Time frame in days for calculating metric changes (optional, only used for trending sorting) (optional) (default to undefined)

const { status, data } = await apiInstance.productsControllerSearchProducts(
    page,
    limit,
    categories,
    search,
    minPrice,
    maxPrice,
    minRating,
    minSoldCount,
    minDiscount,
    maxDiscount,
    sortBy,
    sortOrder,
    timeFrame
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] | Page number for pagination | (optional) defaults to undefined|
| **limit** | [**number**] | Number of items per page | (optional) defaults to undefined|
| **categories** | **Array<&#39;Baby &amp; Maternity&#39; &#124; &#39;Pet Supplies&#39; &#124; &#39;Kitchenware&#39; &#124; &#39;Phones &amp; Electronics&#39; &#124; &#39;Home Supplies&#39; &#124; &#39;Beauty &amp; Personal Care&#39; &#124; &#39;Health&#39; &#124; &#39;Food &amp; Beverages&#39; &#124; &#39;Sports &amp; Outdoor&#39; &#124; &#39;Womenswear &amp; Underwear&#39; &#124; &#39;Toys &amp; Hobbies&#39; &#124; &#39;Fashion Accessories&#39; &#124; &#39;Automotive &amp; Motorcycle&#39; &#124; &#39;Furniture&#39; &#124; &#39;Home Improvement&#39; &#124; &#39;Tools &amp; Hardware&#39; &#124; &#39;Books, Magazines &amp; Audio&#39; &#124; &#39;Household Appliances&#39; &#124; &#39;Menswear &amp; Underwear&#39; &#124; &#39;Luggage &amp; Bags&#39; &#124; &#39;Shoes&#39; &#124; &#39;Jewelry Accessories &amp; Derivatives&#39; &#124; &#39;Textiles &amp; Soft Furnishings&#39;>** | Category filter (use category names) | (optional) defaults to undefined|
| **search** | [**string**] | Search term - can be a TikTok Shop URL, TikTok product ID (numeric), or keyword for text search. If a product ID or TikTok Shop link is detected, it will attempt to find the product by ID first, then fall back to keyword search. | (optional) defaults to undefined|
| **minPrice** | [**number**] | Minimum price filter | (optional) defaults to undefined|
| **maxPrice** | [**number**] | Maximum price filter | (optional) defaults to undefined|
| **minRating** | [**number**] | Minimum rating filter | (optional) defaults to undefined|
| **minSoldCount** | [**number**] | Minimum sold count filter | (optional) defaults to undefined|
| **minDiscount** | [**number**] | Minimum discount percentage filter | (optional) defaults to undefined|
| **maxDiscount** | [**number**] | Maximum discount percentage filter | (optional) defaults to undefined|
| **sortBy** | [**&#39;createdAt&#39; | &#39;price&#39; | &#39;rating&#39; | &#39;soldCount&#39; | &#39;gmv&#39; | &#39;discount&#39; | &#39;trending&#39; | &#39;bigBrand&#39; | &#39;topCreatorConcentration&#39; | &#39;opportunityScore&#39;**]**Array<&#39;createdAt&#39; &#124; &#39;price&#39; &#124; &#39;rating&#39; &#124; &#39;soldCount&#39; &#124; &#39;gmv&#39; &#124; &#39;discount&#39; &#124; &#39;trending&#39; &#124; &#39;bigBrand&#39; &#124; &#39;topCreatorConcentration&#39; &#124; &#39;opportunityScore&#39;>** | Sort by field. Options include: createdAt, price, rating, soldCount, gmv, discount, trending, bigBrand (stores with 100k+ GMV in last 30 days), topCreatorConcentration, opportunityScore | (optional) defaults to 'gmv'|
| **sortOrder** | [**&#39;asc&#39; | &#39;desc&#39;**]**Array<&#39;asc&#39; &#124; &#39;desc&#39;>** | Sort order | (optional) defaults to 'desc'|
| **timeFrame** | [**1 | 7 | 30 | 90 | 180**]**Array<1 &#124; 7 &#124; 30 &#124; 90 &#124; 180>** | Time frame in days for calculating metric changes (optional, only used for trending sorting) | (optional) defaults to undefined|


### Return type

**SearchProductsResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Products search completed successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerTestFetchProduct**
> productsControllerTestFetchProduct()

Fetches a product directly from the external TikTok API and logs the response. For testing/debugging purposes.

### Example

```typescript
import {
    ProductsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let id: string; //TikTok Product ID (default to undefined)

const { status, data } = await apiInstance.productsControllerTestFetchProduct(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | TikTok Product ID | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Raw product data from TikTok API |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **productsControllerUpdateScript**
> ScriptContentBundleResponseDto productsControllerUpdateScript(updateScriptDto)

Updates the data dump of an existing script. Only the script owner can update their scripts.

### Example

```typescript
import {
    ProductsApi,
    Configuration,
    UpdateScriptDto
} from './api';

const configuration = new Configuration();
const apiInstance = new ProductsApi(configuration);

let id: string; // (default to undefined)
let updateScriptDto: UpdateScriptDto; //

const { status, data } = await apiInstance.productsControllerUpdateScript(
    id,
    updateScriptDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateScriptDto** | **UpdateScriptDto**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**ScriptContentBundleResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Script updated successfully |  -  |
|**404** | Script not found or access denied |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


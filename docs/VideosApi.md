# VideosApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**videosControllerAnalyzeVideo**](#videoscontrolleranalyzevideo) | **POST** /v1/videos/analyze | Analyze video content using AI with optional transcript file|
|[**videosControllerCreateVideos**](#videoscontrollercreatevideos) | **POST** /v1/videos/create | Create videos from URLs|
|[**videosControllerGetBatchMetricChange**](#videoscontrollergetbatchmetricchange) | **POST** /v1/videos/batch-metric-change | Get metric change for multiple videos within a time frame|
|[**videosControllerGetHookOfTheDay**](#videoscontrollergethookoftheday) | **GET** /v1/videos/hook-of-the-day | Get hook of the day - top 3 hooks from TikTok shop videos|
|[**videosControllerGetVideoById**](#videoscontrollergetvideobyid) | **GET** /v1/videos/video/{id} | Get a video by ID from database|
|[**videosControllerGetVideoTimeline**](#videoscontrollergetvideotimeline) | **GET** /v1/videos/video/{id}/timeline | Get video timeline history|
|[**videosControllerSearchVideos**](#videoscontrollersearchvideos) | **GET** /v1/videos/search | Search videos with trending scale algorithm|
|[**videosControllerTestFetchVideo**](#videoscontrollertestfetchvideo) | **GET** /v1/videos/test-fetch/{id} | Test fetch video from TikTok API|

# **videosControllerAnalyzeVideo**
> VideoAnalysisResponseDto videosControllerAnalyzeVideo()


### Example

```typescript
import {
    VideosApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new VideosApi(configuration);

let videoId: string; //Video ID for tracking and logging (optional) (default to undefined)
let customPrompt: string; //Custom prompt for video analysis (optional) (default to undefined)
let transcript: string; //Video transcript for enhanced analysis (txt or vtt) (optional) (default to undefined)

const { status, data } = await apiInstance.videosControllerAnalyzeVideo(
    videoId,
    customPrompt,
    transcript
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **videoId** | [**string**] | Video ID for tracking and logging | (optional) defaults to undefined|
| **customPrompt** | [**string**] | Custom prompt for video analysis | (optional) defaults to undefined|
| **transcript** | [**string**] | Video transcript for enhanced analysis (txt or vtt) | (optional) defaults to undefined|


### Return type

**VideoAnalysisResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Video analysis completed successfully |  -  |
|**400** | Invalid file or analysis failed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **videosControllerCreateVideos**
> CreateVideosResponseDto videosControllerCreateVideos(createVideosDto)


### Example

```typescript
import {
    VideosApi,
    Configuration,
    CreateVideosDto
} from './api';

const configuration = new Configuration();
const apiInstance = new VideosApi(configuration);

let createVideosDto: CreateVideosDto; //

const { status, data } = await apiInstance.videosControllerCreateVideos(
    createVideosDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createVideosDto** | **CreateVideosDto**|  | |


### Return type

**CreateVideosResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Videos successfully processed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **videosControllerGetBatchMetricChange**
> BatchMetricChangeResponseDto videosControllerGetBatchMetricChange(batchMetricChangeRequestDto)

Calculate the change in a specific metric (views, likes, comments, shares, bookmarks) for multiple videos

### Example

```typescript
import {
    VideosApi,
    Configuration,
    BatchMetricChangeRequestDto
} from './api';

const configuration = new Configuration();
const apiInstance = new VideosApi(configuration);

let batchMetricChangeRequestDto: BatchMetricChangeRequestDto; //

const { status, data } = await apiInstance.videosControllerGetBatchMetricChange(
    batchMetricChangeRequestDto
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **batchMetricChangeRequestDto** | **BatchMetricChangeRequestDto**|  | |


### Return type

**BatchMetricChangeResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Metric change successfully calculated |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **videosControllerGetHookOfTheDay**
> HookOfTheDayResponseDto videosControllerGetHookOfTheDay()


### Example

```typescript
import {
    VideosApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new VideosApi(configuration);

let language: string; // (default to undefined)

const { status, data } = await apiInstance.videosControllerGetHookOfTheDay(
    language
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **language** | [**string**] |  | defaults to undefined|


### Return type

**HookOfTheDayResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Hook of the day successfully retrieved |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **videosControllerGetVideoById**
> VideoResponseDto videosControllerGetVideoById()


### Example

```typescript
import {
    VideosApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new VideosApi(configuration);

let id: string; //Video ID (default to undefined)

const { status, data } = await apiInstance.videosControllerGetVideoById(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | Video ID | defaults to undefined|


### Return type

**VideoResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Video successfully retrieved |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **videosControllerGetVideoTimeline**
> Array<VideoTimelineDto> videosControllerGetVideoTimeline()


### Example

```typescript
import {
    VideosApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new VideosApi(configuration);

let id: string; //Video ID (default to undefined)
let timeFrame: 1 | 7 | 30 | 90 | 180; //Filter timeline by time frame (ONE_DAY, SEVEN_DAYS, THIRTY_DAYS, NINETY_DAYS, ONE_HUNDRED_EIGHTY_DAYS). If not provided, returns all timeline entries. (optional) (default to undefined)

const { status, data } = await apiInstance.videosControllerGetVideoTimeline(
    id,
    timeFrame
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | Video ID | defaults to undefined|
| **timeFrame** | [**1 | 7 | 30 | 90 | 180**]**Array<1 &#124; 7 &#124; 30 &#124; 90 &#124; 180>** | Filter timeline by time frame (ONE_DAY, SEVEN_DAYS, THIRTY_DAYS, NINETY_DAYS, ONE_HUNDRED_EIGHTY_DAYS). If not provided, returns all timeline entries. | (optional) defaults to undefined|


### Return type

**Array<VideoTimelineDto>**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Video timeline successfully retrieved |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **videosControllerSearchVideos**
> SearchVideoResponseDto videosControllerSearchVideos()


### Example

```typescript
import {
    VideosApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new VideosApi(configuration);

let page: number; //Page number for pagination (optional) (default to undefined)
let limit: number; //Number of items per page (optional) (default to undefined)
let categories: Array<'Baby & Maternity' | 'Pet Supplies' | 'Kitchenware' | 'Phones & Electronics' | 'Home Supplies' | 'Beauty & Personal Care' | 'Health' | 'Food & Beverages' | 'Sports & Outdoor' | 'Womenswear & Underwear' | 'Toys & Hobbies' | 'Fashion Accessories' | 'Automotive & Motorcycle' | 'Furniture' | 'Home Improvement' | 'Tools & Hardware' | 'Books, Magazines & Audio' | 'Household Appliances' | 'Menswear & Underwear' | 'Luggage & Bags' | 'Shoes' | 'Jewelry Accessories & Derivatives' | 'Textiles & Soft Furnishings'>; //Category filter (use category names) (optional) (default to undefined)
let gender: 'MALE' | 'FEMALE'; //Gender filter (optional) (default to undefined)
let language: 'en' | 'es'; //Language filter (optional) (default to undefined)
let isAd: boolean; //Filter by ads (optional) (default to undefined)
let isAiGenerated: boolean; //Filter by AI generated content (optional) (default to undefined)
let search: string; //Search term for hashtags, captions, or product names (optional) (default to undefined)
let contentStyle: Array<'TESTIMONIAL' | 'REVIEW_COMPARISON' | 'PRODUCT_DEMO' | 'HANDS_ONLY' | 'POV' | 'PRODUCT_BREAKDOWN' | 'AGE_SPECIFIC_TRANSFORMATION' | 'TREND_RECREATION' | 'SKITS' | 'STORYTELLING' | 'PROBLEM_SOLUTION' | 'PRODUCT_REVIEW' | 'PRODUCT_COMPARISON' | 'CONSPIRACY' | 'CLIPPING' | 'BOF_PRICE_BREAKDOWN' | 'OTHER'>; //Content style filter (optional) (default to undefined)
let minViews: number; //Minimum view count filter (optional) (default to 25000)
let orderBy: 'trending' | 'productRevenue' | 'likes' | 'views' | 'newest'; //Order by field (optional) (default to 'trending')
let sortOrder: 'asc' | 'desc'; //Sort order (optional) (default to 'desc')
let timeFrame: 1 | 7 | 30 | 90 | 180; //Time frame in days for calculating metric changes (optional, only used for trending sorting) (optional) (default to undefined)

const { status, data } = await apiInstance.videosControllerSearchVideos(
    page,
    limit,
    categories,
    gender,
    language,
    isAd,
    isAiGenerated,
    search,
    contentStyle,
    minViews,
    orderBy,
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
| **gender** | [**&#39;MALE&#39; | &#39;FEMALE&#39;**]**Array<&#39;MALE&#39; &#124; &#39;FEMALE&#39;>** | Gender filter | (optional) defaults to undefined|
| **language** | [**&#39;en&#39; | &#39;es&#39;**]**Array<&#39;en&#39; &#124; &#39;es&#39;>** | Language filter | (optional) defaults to undefined|
| **isAd** | [**boolean**] | Filter by ads | (optional) defaults to undefined|
| **isAiGenerated** | [**boolean**] | Filter by AI generated content | (optional) defaults to undefined|
| **search** | [**string**] | Search term for hashtags, captions, or product names | (optional) defaults to undefined|
| **contentStyle** | **Array<&#39;TESTIMONIAL&#39; &#124; &#39;REVIEW_COMPARISON&#39; &#124; &#39;PRODUCT_DEMO&#39; &#124; &#39;HANDS_ONLY&#39; &#124; &#39;POV&#39; &#124; &#39;PRODUCT_BREAKDOWN&#39; &#124; &#39;AGE_SPECIFIC_TRANSFORMATION&#39; &#124; &#39;TREND_RECREATION&#39; &#124; &#39;SKITS&#39; &#124; &#39;STORYTELLING&#39; &#124; &#39;PROBLEM_SOLUTION&#39; &#124; &#39;PRODUCT_REVIEW&#39; &#124; &#39;PRODUCT_COMPARISON&#39; &#124; &#39;CONSPIRACY&#39; &#124; &#39;CLIPPING&#39; &#124; &#39;BOF_PRICE_BREAKDOWN&#39; &#124; &#39;OTHER&#39;>** | Content style filter | (optional) defaults to undefined|
| **minViews** | [**number**] | Minimum view count filter | (optional) defaults to 25000|
| **orderBy** | [**&#39;trending&#39; | &#39;productRevenue&#39; | &#39;likes&#39; | &#39;views&#39; | &#39;newest&#39;**]**Array<&#39;trending&#39; &#124; &#39;productRevenue&#39; &#124; &#39;likes&#39; &#124; &#39;views&#39; &#124; &#39;newest&#39;>** | Order by field | (optional) defaults to 'trending'|
| **sortOrder** | [**&#39;asc&#39; | &#39;desc&#39;**]**Array<&#39;asc&#39; &#124; &#39;desc&#39;>** | Sort order | (optional) defaults to 'desc'|
| **timeFrame** | [**1 | 7 | 30 | 90 | 180**]**Array<1 &#124; 7 &#124; 30 &#124; 90 &#124; 180>** | Time frame in days for calculating metric changes (optional, only used for trending sorting) | (optional) defaults to undefined|


### Return type

**SearchVideoResponseDto**

### Authorization

[JWT-auth](../README.md#JWT-auth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Videos successfully retrieved with trending scores |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **videosControllerTestFetchVideo**
> videosControllerTestFetchVideo()

Fetches a video directly from the external TikTok API and logs the response. For testing/debugging purposes.

### Example

```typescript
import {
    VideosApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new VideosApi(configuration);

let id: string; //TikTok Video ID (default to undefined)

const { status, data } = await apiInstance.videosControllerTestFetchVideo(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | TikTok Video ID | defaults to undefined|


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
|**200** | Raw video data from TikTok API |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


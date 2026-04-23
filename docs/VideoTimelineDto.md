# VideoTimelineDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Timeline entry ID | [default to undefined]
**videoId** | **string** | Video ID | [default to undefined]
**views** | **number** | Views at this point in time | [default to undefined]
**likes** | **number** | Likes at this point in time | [default to undefined]
**comments** | **number** | Comments at this point in time | [default to undefined]
**shares** | **number** | Shares at this point in time | [default to undefined]
**bookmarks** | **number** | Bookmarks at this point in time | [default to undefined]
**gmv** | **number** | GMV at this point in time | [default to undefined]
**videoGmv** | **number** | Video GMV at this point in time | [default to undefined]
**viewsDiff** | **number** | Difference in views from previous entry | [default to undefined]
**likesDiff** | **number** | Difference in likes from previous entry | [default to undefined]
**commentsDiff** | **number** | Difference in comments from previous entry | [default to undefined]
**sharesDiff** | **number** | Difference in shares from previous entry | [default to undefined]
**bookmarksDiff** | **number** | Difference in bookmarks from previous entry | [default to undefined]
**gmvDiff** | **number** | Difference in GMV from previous entry | [default to undefined]
**videoGmvDiff** | **number** | Difference in video GMV from previous entry | [default to undefined]
**isAd** | **boolean** | Is ad at this point in time | [default to undefined]
**isAdDiff** | **boolean** | Whether isAd changed from previous entry | [default to undefined]
**createdAt** | **string** | Created at | [default to undefined]

## Example

```typescript
import { VideoTimelineDto } from './api';

const instance: VideoTimelineDto = {
    id,
    videoId,
    views,
    likes,
    comments,
    shares,
    bookmarks,
    gmv,
    videoGmv,
    viewsDiff,
    likesDiff,
    commentsDiff,
    sharesDiff,
    bookmarksDiff,
    gmvDiff,
    videoGmvDiff,
    isAd,
    isAdDiff,
    createdAt,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

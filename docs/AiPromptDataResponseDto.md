# AiPromptDataResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**productId** | **string** | Product ID | [default to undefined]
**productName** | **string** | Product name | [default to undefined]
**videos** | [**Array&lt;VideoTranscriptDto&gt;**](VideoTranscriptDto.md) | Top 5 videos with transcripts and creator data | [default to undefined]
**allHashtags** | **Array&lt;string&gt;** | All unique hashtags from the videos | [default to undefined]
**creatorUsernames** | **Array&lt;string&gt;** | All unique creator usernames | [default to undefined]
**allTranscripts** | **Array&lt;string&gt;** | All transcripts combined for inspiration | [default to undefined]
**allHooks** | **Array&lt;string&gt;** | All hooks from videos | [default to undefined]
**allCallToActions** | **Array&lt;string&gt;** | All call to actions from videos | [default to undefined]
**allSellingPoints** | **Array&lt;string&gt;** | All selling points from videos | [default to undefined]
**allSceneVisuals** | **Array&lt;string&gt;** | All scene visuals from videos | [default to undefined]
**videoTypes** | **Array&lt;string&gt;** | Video types distribution | [default to undefined]
**videoFormats** | **Array&lt;string&gt;** | Video formats distribution | [default to undefined]

## Example

```typescript
import { AiPromptDataResponseDto } from './api';

const instance: AiPromptDataResponseDto = {
    productId,
    productName,
    videos,
    allHashtags,
    creatorUsernames,
    allTranscripts,
    allHooks,
    allCallToActions,
    allSellingPoints,
    allSceneVisuals,
    videoTypes,
    videoFormats,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

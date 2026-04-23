# VideoResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Video ID | [default to undefined]
**description** | **string** | Video description | [default to undefined]
**country** | **string** | Country code | [default to undefined]
**totalViews** | **number** | Total views | [default to undefined]
**totalLikes** | **number** | Total likes | [default to undefined]
**totalComments** | **number** | Total comments | [default to undefined]
**totalShares** | **number** | Total shares | [default to undefined]
**totalBookmarks** | **number** | Total bookmarks | [default to undefined]
**totalLength** | **number** | Video length in seconds | [default to undefined]
**thumbnailUrl** | **string** | Thumbnail URL | [default to undefined]
**videoUrl** | **string** | Video URL | [default to undefined]
**transcriptUrl** | **string** | Transcript URL | [default to undefined]
**audioTrackUrl** | **string** | Audio track URL | [default to undefined]
**transcript** | **string** | Transcript URL | [default to undefined]
**sellingPoints** | **Array&lt;string&gt;** | Selling points | [default to undefined]
**sceneVisuals** | **Array&lt;string&gt;** | Scene visuals | [default to undefined]
**language** | **string** | Language | [default to undefined]
**hook** | **string** | Hook | [default to undefined]
**textOnScreenHook** | **Array&lt;string&gt;** | Text on screen hook | [default to undefined]
**callToAction** | **string** | Call to action | [default to undefined]
**wereThereCaptions** | **boolean** | Whether there were captions | [default to undefined]
**videoType** | **string** | Video type | [default to undefined]
**videoFormat** | **string** | Video format | [default to undefined]
**contentStyle** | **string** | Content style | [default to undefined]
**funnelStage** | **string** | Funnel stage | [default to undefined]
**hashtags** | **Array&lt;string&gt;** | Hashtags | [default to undefined]
**soundUsed** | **string** | Sound used | [default to undefined]
**sceneBreakdown** | [**Array&lt;SceneBreakdownDto&gt;**](SceneBreakdownDto.md) | Scene breakdown | [default to undefined]
**performanceSuccessFactors** | [**PerformanceSuccessFactorsDto**](PerformanceSuccessFactorsDto.md) | Performance Success Factors | [default to undefined]
**copyThese3Things** | [**CopyThese3ThingsDto**](CopyThese3ThingsDto.md) | Copy These 3 Things | [default to undefined]
**contentExecutionBreakdown** | [**ContentExecutionBreakdownDto**](ContentExecutionBreakdownDto.md) | Content Execution Breakdown | [default to undefined]
**sellingStrategy** | [**SellingStrategyDto**](SellingStrategyDto.md) | Selling Strategy | [default to undefined]
**psychologyEngagement** | [**PsychologyEngagementDto**](PsychologyEngagementDto.md) | Psychology &amp; Engagement | [default to undefined]
**replicationBlueprint** | [**ReplicationBlueprintDto**](ReplicationBlueprintDto.md) | Replication Blueprint | [default to undefined]
**isAd** | **boolean** | Is AD | [default to undefined]
**isAiGenerated** | **boolean** | Is AI generated | [default to undefined]
**product** | [**ProductResponseDto**](ProductResponseDto.md) | Product | [default to undefined]
**author** | [**AuthorResponseDto**](AuthorResponseDto.md) | Author | [default to undefined]
**category** | [**CategoryResponseDto**](CategoryResponseDto.md) | Category | [default to undefined]
**postedAt** | **string** | Posted at | [default to undefined]
**createdAt** | **string** | Created at | [default to undefined]
**viewChange24h** | **number** | View change in the last 24 hours | [optional] [default to undefined]
**viewChange7d** | **number** | View change in the last 7 days | [optional] [default to undefined]
**viewChange30d** | **number** | View change in the last 30 days | [optional] [default to undefined]
**viewChange90d** | **number** | View change in the last 90 days | [optional] [default to undefined]
**viewChange180d** | **number** | View change in the last 180 days | [optional] [default to undefined]
**topCreatorConcentration** | **number** | Top Creator Concentration - percentage of views owned by top 5 creators | [optional] [default to undefined]
**opportunityScore** | **number** | Opportunity Score - 0-100 score indicating product promotion opportunity | [optional] [default to undefined]

## Example

```typescript
import { VideoResponseDto } from './api';

const instance: VideoResponseDto = {
    id,
    description,
    country,
    totalViews,
    totalLikes,
    totalComments,
    totalShares,
    totalBookmarks,
    totalLength,
    thumbnailUrl,
    videoUrl,
    transcriptUrl,
    audioTrackUrl,
    transcript,
    sellingPoints,
    sceneVisuals,
    language,
    hook,
    textOnScreenHook,
    callToAction,
    wereThereCaptions,
    videoType,
    videoFormat,
    contentStyle,
    funnelStage,
    hashtags,
    soundUsed,
    sceneBreakdown,
    performanceSuccessFactors,
    copyThese3Things,
    contentExecutionBreakdown,
    sellingStrategy,
    psychologyEngagement,
    replicationBlueprint,
    isAd,
    isAiGenerated,
    product,
    author,
    category,
    postedAt,
    createdAt,
    viewChange24h,
    viewChange7d,
    viewChange30d,
    viewChange90d,
    viewChange180d,
    topCreatorConcentration,
    opportunityScore,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

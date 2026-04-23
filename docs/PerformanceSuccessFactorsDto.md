# PerformanceSuccessFactorsDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contentStyle** | **string** | Primary style + confidence + why this style works for product | [default to undefined]
**metrics** | **string** | Views, Likes (rate), Comments (rate + comparison + what this means), Shares (rate + comparison + what this means), Saves (rate + comparison + what this means) | [default to undefined]
**scores** | **string** | Engagement score, Viral potential, Purchase intent, Overall score with explanations | [default to undefined]
**keyFactors** | **string** | 3-5 factors with mechanism explanation in plain language | [default to undefined]
**viralPotential** | **number** | Viral Potential Score (0-10) | [default to undefined]
**purchaseIntent** | **number** | Purchase Intent Score (0-10) | [default to undefined]
**engagementScore** | **number** | Engagement Score (0-10) | [default to undefined]
**overallScore** | **number** | Overall Score (0-10) | [default to undefined]
**whyWinning** | **string** | Legacy field - ignored | [optional] [default to undefined]
**whyThisWentViral** | **string** | Why this content worked (content focused) | [optional] [default to undefined]
**performanceConfidenceScore** | **number** | Performance Confidence Score (0-100) | [default to undefined]
**performanceConfidenceLabel** | **string** | Performance Confidence Label (e.g., \&#39;High\&#39;, \&#39;Medium\&#39;) | [default to undefined]
**analysisInsight** | **string** | Analysis Insight (summary text) | [default to undefined]

## Example

```typescript
import { PerformanceSuccessFactorsDto } from './api';

const instance: PerformanceSuccessFactorsDto = {
    contentStyle,
    metrics,
    scores,
    keyFactors,
    viralPotential,
    purchaseIntent,
    engagementScore,
    overallScore,
    whyWinning,
    whyThisWentViral,
    performanceConfidenceScore,
    performanceConfidenceLabel,
    analysisInsight,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

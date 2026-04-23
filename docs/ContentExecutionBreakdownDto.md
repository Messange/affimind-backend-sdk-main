# ContentExecutionBreakdownDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hookAnalysis** | **string** | Hook type + Structure (0-7s, 7-10s, 10-15s breakdowns) + Why it works (3-4 bullets in simple language) + Template | [default to undefined]
**styleExecution** | **string** | Scored elements (setup, demo, breakdown, value prop, CTA) with simple explanations + Overall score + Comparison to style average | [default to undefined]
**timingPacing** | **string** | Scene-by-scene with timestamps, duration, speed label, function | Why pacing works (simple explanation) | Template (Structured breakdown with Timestamps + Actions) | [default to undefined]

## Example

```typescript
import { ContentExecutionBreakdownDto } from './api';

const instance: ContentExecutionBreakdownDto = {
    hookAnalysis,
    styleExecution,
    timingPacing,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

# ScriptContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scriptType** | **string** | Script variant type | [default to undefined]
**estimatedLength** | **string** | Estimated video length range | [default to undefined]
**soundGuidance** | **string** | Audio guidance or suggested vibe (commercial sounds only, keep spoken audio primary) | [default to undefined]
**caption** | **string** | TikTok SEO caption (100-150 characters) | [default to undefined]
**recommendationRationale** | **string** | Strategic reasoning for the script (only for script_for_you variants) | [optional] [default to undefined]
**hookVariations** | **Array&lt;string&gt;** | Three distinct hook variations optimised for TikTok retention | [default to undefined]
**body** | **string** | Main script narrative or body copy with line breaks for pacing | [default to undefined]
**problemStatements** | **Array&lt;string&gt;** | Core customer pain points the script should highlight | [default to undefined]
**solutionStatements** | **Array&lt;string&gt;** | Solutions and product benefits that resolve the stated problems | [default to undefined]
**ctaVariations** | **Array&lt;string&gt;** | Three call-to-action variations tailored to the style guide tone | [default to undefined]
**onScreenText** | **Array&lt;string&gt;** | Scene-by-scene text overlays (2-3 words each, no punctuation) | [default to undefined]
**musicSuggestion** | **string** | Suggested trending TikTok sound or music vibe | [default to undefined]
**hashtags** | **Array&lt;string&gt;** | Relevant trending hashtags including niche + TikTok staples | [default to undefined]
**visualDirections** | **Array&lt;string&gt;** | Detailed visual direction for 3-5 scenes (camera, action, framing) | [default to undefined]
**proofOverlays** | **Array&lt;string&gt;** | Overlay ideas for proof points, testimonials, or data-driven credibility | [default to undefined]

## Example

```typescript
import { ScriptContent } from './api';

const instance: ScriptContent = {
    scriptType,
    estimatedLength,
    soundGuidance,
    caption,
    recommendationRationale,
    hookVariations,
    body,
    problemStatements,
    solutionStatements,
    ctaVariations,
    onScreenText,
    musicSuggestion,
    hashtags,
    visualDirections,
    proofOverlays,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

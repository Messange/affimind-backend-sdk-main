# GenerateProductScriptRequestDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**productInput** | **string** | Product URL or ID from Amazon or TikTok Shop | [default to undefined]
**scriptStyle** | **string** | Style of the script to generate | [default to undefined]
**funnelTypes** | **Array&lt;string&gt;** | Marketing funnel stages for the script | [optional] [default to undefined]
**customPrompt** | **string** | Custom prompt to influence script generation | [optional] [default to undefined]
**age** | **number** | Target audience age | [optional] [default to undefined]
**language** | **string** | Script language | [optional] [default to undefined]
**niche** | **string** | User niche/industry | [optional] [default to undefined]
**customNiche** | **string** | Custom niche if niche is \&#39;Other\&#39; | [optional] [default to undefined]

## Example

```typescript
import { GenerateProductScriptRequestDto } from './api';

const instance: GenerateProductScriptRequestDto = {
    productInput,
    scriptStyle,
    funnelTypes,
    customPrompt,
    age,
    language,
    niche,
    customNiche,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

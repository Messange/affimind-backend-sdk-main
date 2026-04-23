# GenerateProductScriptDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**productInput** | **string** | URL/Name of the product to generate a script for | [default to undefined]
**scriptStyle** | **string** | Style of the script to generate | [default to undefined]
**funnelTypes** | **Array&lt;string&gt;** | Marketing funnel stages for the script | [optional] [default to undefined]
**age** | **number** | Target audience age | [optional] [default to undefined]
**language** | **string** | Script language | [optional] [default to undefined]
**niche** | **string** | User niche/industry | [optional] [default to undefined]
**avatarNiche** | **string** | Avatar settings niche/industry&#x60; | [optional] [default to undefined]
**customNiche** | **string** | Custom niche if avatarNiche is \&#39;Other\&#39; | [optional] [default to undefined]
**videoId** | **string** | Video ID to recreate - includes AI analysis context if available | [optional] [default to undefined]
**productId** | **string** | Product ID to recreate a script for | [optional] [default to undefined]

## Example

```typescript
import { GenerateProductScriptDto } from './api';

const instance: GenerateProductScriptDto = {
    productInput,
    scriptStyle,
    funnelTypes,
    age,
    language,
    niche,
    avatarNiche,
    customNiche,
    videoId,
    productId,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

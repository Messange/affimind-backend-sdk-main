# UsageResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan** | **string** | User\&#39;s current plan | [default to undefined]
**viralVideos** | [**LimitTypeUsageDto**](LimitTypeUsageDto.md) | Viral videos usage and limits | [default to undefined]
**scriptGenerations** | [**LimitTypeUsageDto**](LimitTypeUsageDto.md) | Script generations usage and limits | [default to undefined]
**aiAnalysis** | [**LimitTypeUsageDto**](LimitTypeUsageDto.md) | AI analysis usage and limits | [default to undefined]
**chatMessages** | [**LimitTypeUsageDto**](LimitTypeUsageDto.md) | Chat messages usage and limits | [default to undefined]
**recreateScripts** | [**LimitTypeUsageDto**](LimitTypeUsageDto.md) | Recreate scripts usage and limits | [default to undefined]

## Example

```typescript
import { UsageResponseDto } from './api';

const instance: UsageResponseDto = {
    plan,
    viralVideos,
    scriptGenerations,
    aiAnalysis,
    chatMessages,
    recreateScripts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

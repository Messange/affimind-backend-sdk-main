# ReplicationBlueprintDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**replicableElements** | **string** | 5-6 elements, each with: What + How + Why (simple language) + Difficulty + Resources + Success rate | [default to undefined]
**checklist** | **string** | Equipment (with costs) | [optional] [default to undefined]
**expectations** | **string** | Don\&#39;t expect (3-4 items) | Do expect (3-4 items) - keep encouraging, don\&#39;t deter | [default to undefined]

## Example

```typescript
import { ReplicationBlueprintDto } from './api';

const instance: ReplicationBlueprintDto = {
    replicableElements,
    checklist,
    expectations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

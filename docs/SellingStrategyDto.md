# SellingStrategyDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**problem** | [**SellingStrategyProblemDto**](SellingStrategyProblemDto.md) | Structured problem details: main point, secondary problems, and agitation. | [default to undefined]
**solution** | **string** | How introduced (timestamp + framing) | Benefits highlighted | Why positioning works (simple explanation) | [default to undefined]
**proof** | **string** | Type of proof + evidence provided + credibility level explained | [default to undefined]
**results** | **string** | Primary result + how shown | Secondary results | Feature→result translations (3-5 examples) | Emotional/functional balance | Template | [default to undefined]

## Example

```typescript
import { SellingStrategyDto } from './api';

const instance: SellingStrategyDto = {
    problem,
    solution,
    proof,
    results,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

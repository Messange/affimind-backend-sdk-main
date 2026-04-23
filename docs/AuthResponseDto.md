# AuthResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accessToken** | **string** | Access token | [default to undefined]
**refreshToken** | **string** | Refresh token | [default to undefined]
**expiresIn** | **number** | Token expiration time in seconds | [default to undefined]
**tokenType** | **string** | Token type | [default to undefined]
**user** | **object** | User information | [default to undefined]

## Example

```typescript
import { AuthResponseDto } from './api';

const instance: AuthResponseDto = {
    accessToken,
    refreshToken,
    expiresIn,
    tokenType,
    user,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

# CreateProfileDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **string** | User\&#39;s email address | [default to undefined]
**firstName** | **string** | User\&#39;s first name | [default to undefined]
**lastName** | **string** | User\&#39;s last name | [default to undefined]
**name** | **string** | User\&#39;s full name | [optional] [default to undefined]
**supabaseId** | **string** | Supabase user ID | [optional] [default to undefined]
**toltCustomerId** | **string** | Tolt customer ID from referral tracking | [optional] [default to undefined]
**toltReferralPartnerId** | **string** | Tolt partner ID from referral tracking (the referrer\&#39;s Tolt partner ID) | [optional] [default to undefined]
**referralCode** | **string** | Referral code (referralId) of the referring user. Used to look up the referrer when partners are created first. | [optional] [default to undefined]

## Example

```typescript
import { CreateProfileDto } from './api';

const instance: CreateProfileDto = {
    email,
    firstName,
    lastName,
    name,
    supabaseId,
    toltCustomerId,
    toltReferralPartnerId,
    referralCode,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

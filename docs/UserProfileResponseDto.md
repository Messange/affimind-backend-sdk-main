# UserProfileResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique user identifier | [default to undefined]
**email** | **string** | User\&#39;s email address | [default to undefined]
**phone** | **string** | User\&#39;s phone number in international format | [optional] [default to undefined]
**name** | **string** | User\&#39;s full name | [optional] [default to undefined]
**firstName** | **string** | User\&#39;s first name | [optional] [default to undefined]
**lastName** | **string** | User\&#39;s last name | [optional] [default to undefined]
**role** | **string** | User\&#39;s role in the system | [default to undefined]
**supabaseId** | **string** | Supabase user ID | [optional] [default to undefined]
**age** | **number** | User\&#39;s age | [optional] [default to undefined]
**language** | **string** | User\&#39;s preferred language | [optional] [default to undefined]
**race** | **string** | User\&#39;s race | [optional] [default to undefined]
**gender** | **string** | User\&#39;s gender | [optional] [default to undefined]
**niche** | **string** | User\&#39;s niche or industry | [optional] [default to undefined]
**customNiche** | **string** | User\&#39;s custom niche | [optional] [default to undefined]
**funnelTypes** | **Array&lt;string&gt;** | User\&#39;s selected marketing funnel types | [optional] [default to undefined]
**company** | **string** | User\&#39;s company name | [optional] [default to undefined]
**bio** | **string** | User\&#39;s bio | [optional] [default to undefined]
**avatarUrl** | **string** | User\&#39;s avatar URL | [optional] [default to undefined]
**videoDefaultCategory** | **string** | Default video category filter | [optional] [default to undefined]
**videoDefaultSortBy** | **string** | Default video sort order | [optional] [default to undefined]
**videoDefaultContentType** | **string** | Default video content type filter | [optional] [default to undefined]
**videoDefaultDateRangePreset** | **string** | Default video date range preset | [optional] [default to undefined]
**videoDefaultLanguage** | **string** | Default video language filter | [optional] [default to undefined]
**productDefaultCategory** | **string** | Default product category filter | [optional] [default to undefined]
**productDefaultSortField** | **string** | Default product sort field | [optional] [default to undefined]
**productDefaultAvailability** | **string** | Default product availability filter | [optional] [default to undefined]
**productDefaultFeaturedCollection** | **string** | Default product featured collection | [optional] [default to undefined]
**createdAt** | **string** | Account creation timestamp | [default to undefined]
**updatedAt** | **string** | Last profile update timestamp | [default to undefined]
**referralLink** | **string** | User\&#39;s referral link from Tolt | [default to undefined]

## Example

```typescript
import { UserProfileResponseDto } from './api';

const instance: UserProfileResponseDto = {
    id,
    email,
    phone,
    name,
    firstName,
    lastName,
    role,
    supabaseId,
    age,
    language,
    race,
    gender,
    niche,
    customNiche,
    funnelTypes,
    company,
    bio,
    avatarUrl,
    videoDefaultCategory,
    videoDefaultSortBy,
    videoDefaultContentType,
    videoDefaultDateRangePreset,
    videoDefaultLanguage,
    productDefaultCategory,
    productDefaultSortField,
    productDefaultAvailability,
    productDefaultFeaturedCollection,
    createdAt,
    updatedAt,
    referralLink,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

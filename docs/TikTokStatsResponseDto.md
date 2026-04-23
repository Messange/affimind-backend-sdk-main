# TikTokStatsResponseDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**followerCount** | **number** | TikTok user\&#39;s follower count | [default to undefined]
**followingCount** | **number** | Number of accounts the user is following | [default to undefined]
**likesCount** | **number** | Total number of likes received across all videos | [default to undefined]
**videoCount** | **number** | Total number of publicly posted videos | [default to undefined]
**avatarUrl** | **string** | User\&#39;s TikTok profile image URL | [optional] [default to undefined]
**displayName** | **string** | User\&#39;s TikTok display name | [optional] [default to undefined]
**connectedAt** | **string** | Date when the TikTok account was first connected | [optional] [default to undefined]
**lastSyncedAt** | **string** | Date when the TikTok token was last refreshed (last sync) | [optional] [default to undefined]

## Example

```typescript
import { TikTokStatsResponseDto } from './api';

const instance: TikTokStatsResponseDto = {
    followerCount,
    followingCount,
    likesCount,
    videoCount,
    avatarUrl,
    displayName,
    connectedAt,
    lastSyncedAt,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

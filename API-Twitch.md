## Contents

- **[Bits](#bits)**
    - [Get Custom Power-up](#get-custom-power-up)
- **[Channel Points](#channel-points)**
    - [Create Custom Reward](#create-custom-reward)
    - [Delete Custom Reward](#delete-custom-reward)
    - [Get Custom Reward](#get-custom-reward)
- **[Chat](#chat)**
    - [Send Chat Message](#send-chat-message)
    - [Send Chat Announcement](#send-chat-announcement)
    - [Send Shoutout](#send-shoutout)
- **[Clips](#clips)**
    - [Create Clip](#create-clip)
    - [Get Clips](#get-clips)
    - [Get Clips From Broadcaster](#get-clips-from-broadcaster)
    - [Get Clips Direct Link](#get-clips-direct-link)
- **[Hype Train](#hype-train)**
    - [Get Hype Train Status](#get-hype-train-status)
- **[Raids](#raids)**
    - [Start Raid](#start-raid)
- **[Users](#users)**
    - [Get Users](#get-users)
    - [Get Users By ID](#get-users-by-id)
    - [Get Users By Name](#get-users-by-name)
    - [Get Broadcaster](#get-broadcaster)
    - [Get Chatter](#get-chatter)

## Bits

### Get Custom Power-up
*Gets a list of custom Power-ups that the specified broadcaster created.*

**Additional Scopes Required**  

![Scopes](./assets/api/get_custom_power_up_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Bits);
```

**Usage**

![Node](./assets/api/get_custom_power_up.png "Node")
![Node](./assets/api/get_custom_power_up_by_id.png "Node")
```cpp
Twitch->API->Bits->GetCustomPowerup(
	const TArray<FString>& PowerupIDs,
	const TFunction<void(const FCustomPowerupResult&)>& OnSuccess,
    const TFunction<void(const FString&)>& OnFailed
);
```

**Input Parameters**

| Parameter  | Type      | Example Value                            |
| ---------- | --------- | ---------------------------------------- |
| PowerupIDs | FString[] | ["b045196d-9ce7-4a27-a9b9-279ed341ab28"] |

**[Notification Data](https://dev.twitch.tv/docs/api/reference#get-custom-power-up)**

| Argument                                    | Type       |
| ------------------------------------------- | ---------- |
| data                                        | *object[]* |
| &emsp;broadcaster_id                        | FString    |
| &emsp;broadcaster_login                     | FString    |
| &emsp;broadcaster_name                      | FString    |
| &emsp;id                                    | FString    |
| &emsp;title                                 | FString    |
| &emsp;prompt                                | FString    |
| &emsp;bits                                  | int        |
| &emsp;background_color                      | FString    |
| &emsp;is_enabled                            | bool       |
| &emsp;is_user_input_required                | bool       |
| &emsp;is_paused                             | bool       |
| &emsp;is_in_stock                           | bool       |
| &emsp;redemptions_redeemed_current_stream   | int        |
| &emsp;cooldow_expires_at                    | FString    |
| &emsp;global_cooldown_setting               | *object*   |
| &emsp;&emsp;is_enabled                      | bool       |
| &emsp;&emsp;global_cooldown_seconds         | int        |
| &emsp;max_per_stream_setting                | *object*   |
| &emsp;&emsp;is_enabled                      | bool       |
| &emsp;&emsp;max_per_stream                  | int        |
| &emsp;max_per_user_per_stream_setting       | *object*   |
| &emsp;&emsp;is_enabled                      | bool       |
| &emsp;&emsp;max_per_user_per_stream         | int        |
| &emsp;image                                 | *object*   | 
| &emsp;&emsp;url_1x                          | FString    |
| &emsp;&emsp;url_2x                          | FString    |
| &emsp;&emsp;url_4x                          | FString    |
| &emsp;default_image                         | *object*   |
| &emsp;&emsp;url_1x                          | FString    |
| &emsp;&emsp;url_2x                          | FString    |
| &emsp;&emsp;url_4x                          | FString    |


## Channel Points

### Create Custom Reward
*Creates a Custom Reward in the broadcaster's channel.*

**Additional Scopes Required**

![Scopes](./assets/api/create_custom_reward_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Redemptions_Manage);
```

**Usage**

![Node](./assets/api/create_custom_reward.png "Node")
```cpp
Twitch->API->ChannelPoints->CreateCustomReward(
    const FString& Title,
    const int Cost,
	const TFunction<void(const FCreateCustomRewardsResult&)>& OnSuccess,
    const TFunction<void(const FString&)>& OnFailed
);
```

**Input Parameters**

| Parameter | Type    | Example Value    |
| --------- | ------- | ---------------- |
| Title     | FString | "Example Reward" |
| Cost      | int     | 1000             |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#create-custom-rewards)**

| Argument                              | Type     |
| ------------------------------------- | -------- |
| broadcaster_id                        | FString  |
| broadcaster_login                     | FString  |
| broadcaster_name                      | FString  |
| id                                    | FString  |
| title                                 | FString  |
| prompt                                | FString  |
| cost                                  | int      |
| background_color                      | FString  |
| is_enabled                            | bool     |
| is_user_input_required                | bool     |
| is_paused                             | bool     |
| is_in_stock                           | bool     |
| should_redemptions_skip_request_queue | bool     |
| redemptions_redeemed_current_stream   | int      |
| cooldow_expires_at                    | FString  |
| global_cooldown_setting               | *object* |
| &emsp;is_enabled                      | bool     |
| &emsp;global_cooldown_seconds         | int      |
| max_per_stream_setting                | *object* |
| &emsp;is_enabled                      | bool     |
| &emsp;max_per_stream                  | int      |
| max_per_user_per_stream_setting       | *object* |
| &emsp;is_enabled                      | bool     |
| &emsp;max_per_user_per_stream         | int      |
| image                                 | *object* | 
| &emsp;url_1x                          | FString  |
| &emsp;url_2x                          | FString  |
| &emsp;url_4x                          | FString  |
| default_image                         | *object* |
| &emsp;url_1x                          | FString  |
| &emsp;url_2x                          | FString  |
| &emsp;url_4x                          | FString  |

### Delete Custom Reward
*Deletes a custom reward that the broadcaster created.*

**Additional Scopes Required**

![Scopes](./assets/api/delete_custom_reward_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Redemptions_Manage);
```

**Usage**

![Node](./assets/api/delete_custom_reward.png "Node")
```cpp
Twitch->API->ChannelPoints->DeleteCustomReward(
	const FString& RewardID,
	const TFunction<void()>& OnSuccess,
    const TFunction<void(const FString&)>& OnFailed
);
```

**Input Parameters**

| Parameter | Type    | Example Value                          |
| --------- | ------- | -------------------------------------- |
| RewardID  | FString | "b045196d-9ce7-4a27-a9b9-279ed341ab28" |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#delete-custom-reward)**

None

### Get Custom Reward
*Gets a list of custom rewards that the specified broadcaster created.*

**Additional Scopes Required**

![Scopes](./assets/api/get_custom_reward_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Redemptions_Read);
// OR
Twitch->API->AddScope(TwitchIO::EScope::Redemptions_Manage);
```

**Usage**

![Node](./assets/api/get_custom_reward.png "Node")
![Node](./assets/api/get_custom_reward_by_id.png "Node")
```cpp
Twitch->API->ChannelPoints->GetCustomReward(
	const TArray<FString>& RewardIDs,
	const TFunction<void(const FGetCustomRewardResult&)>& OnSuccess,
    const TFunction<void(const FString&)>& OnFailed
);
```

**Input Parameters**

| Parameter | Type      | Example Value                            |
| --------- | --------- | ---------------------------------------- |
| RewardIDs | FString[] | ["b045196d-9ce7-4a27-a9b9-279ed341ab28"] |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-custom-reward)**

| Argument                                    | Type       |
| ------------------------------------------- | ---------- |
| data                                        | *object[]* |
| &emsp;broadcaster_id                        | FString    |
| &emsp;broadcaster_login                     | FString    |
| &emsp;broadcaster_name                      | FString    |
| &emsp;id                                    | FString    |
| &emsp;title                                 | FString    |
| &emsp;prompt                                | FString    |
| &emsp;cost                                  | int        |
| &emsp;background_color                      | FString    |
| &emsp;is_enabled                            | bool       |
| &emsp;is_user_input_required                | bool       |
| &emsp;is_paused                             | bool       |
| &emsp;is_in_stock                           | bool       |
| &emsp;should_redemptions_skip_request_queue | bool       |
| &emsp;redemptions_redeemed_current_stream   | int        |
| &emsp;cooldow_expires_at                    | FString    |
| &emsp;global_cooldown_setting               | *object*   |
| &emsp;&emsp;is_enabled                      | bool       |
| &emsp;&emsp;global_cooldown_seconds         | int        |
| &emsp;max_per_stream_setting                | *object*   |
| &emsp;&emsp;is_enabled                      | bool       |
| &emsp;&emsp;max_per_stream                  | int        |
| &emsp;max_per_user_per_stream_setting       | *object*   |
| &emsp;&emsp;is_enabled                      | bool       |
| &emsp;&emsp;max_per_user_per_stream         | int        |
| &emsp;image                                 | *object*   | 
| &emsp;&emsp;url_1x                          | FString    |
| &emsp;&emsp;url_2x                          | FString    |
| &emsp;&emsp;url_4x                          | FString    |
| &emsp;default_image                         | *object*   |
| &emsp;&emsp;url_1x                          | FString    |
| &emsp;&emsp;url_2x                          | FString    |
| &emsp;&emsp;url_4x                          | FString    |

## Chat

### Send Chat Message
*Sends a chat message to the provided channel ID.*

**Additional Scopes Required**

![Scopes](./assets/api/send_chat_message_scopes.png "Scopes")
```cpp
// ONLY IF WANTING TO PIN CHAT MESSAGES
Twitch->API->AddScope(TwitchIO::EScope::Pin_Chat);
```

**Usage**

![Node](./assets/api/send_chat_message.png "Node")
```cpp
Twitch->API->Chat->SendChatMessage(
    const EMode& Sender,
    const FString& ChannelID,
    const FString& Message,
    const bool ShouldPin,
    const TFunction<void(const FSendChatMessageResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter | Type        | Example Value            |
| --------- | ----------- | ------------------------ |
| Sender    | EMode       | EMode::Broadcaster       |
| ChannelID | FString     | "12345678"               |
| Message   | FString     | "Hi from TwitchIO!"      |
| ShouldPin | bool        | false                    |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#send-chat-message)**

| Argument      | Type     |
| ------------- | -------- |
| message_id    | FString  |
| is_sent       | bool     |
| drop_reason   | *object* |
| &emsp;code    | FString  |
| &emsp;message | FString  |

### Send Chat Announcement
*Sends an announcement into the broadcaster's chat.*

**Additional Scopes Required**

![Scopes](./assets/api/send_chat_announcement_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Announcements);
```

**Usage**

![Node](./assets/api/send_chat_announcement.png "Node")
```cpp
Twitch->API->Chat->SendChatAnnouncement(
    const FString& Message,
    const FString& Color,
    const TFunction<void()>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter | Type        | Example Value                                  |
| --------- | ----------- | ---------------------------------------------- |
| Message   | FString     | "An important notice from TwitchIO!"           |
| Color     | FString     | "primary", "blue", "green", "orange", "purple" |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#send-chat-announcement)**

None

### Send Shoutout
*Sends a shoutout for the specified channel ID.*

**Additional Scopes Required**

![Scopes](./assets/api/send_shoutout_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Shoutouts);
```

**Usage**

![Node](./assets/api/send_shoutout.png "Node")
```cpp
Twitch->API->Chat->SendShoutout(
    const FString& RecipientID,
    const TFunction<void()>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter     | Type        | Example Value  |
| ------------- | ----------- | -------------- |
| RecipientID   | FString     | "12345678"     |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#send-a-shoutout)**

None

## Clips

### Create Clip
*Creates a clip from the broadcaster's stream.*

**Additional Scopes Required**

![Scopes](./assets/api/create_clip_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Clips_Edit);
```

**Usage**

![Node](./assets/api/create_clip.png "Node")
```cpp
Twitch->API->Clips->CreateClip(
    const FString& Title, const float Duration,
    const TFunction<void(const FCreateClipResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter | Type    | Example Value  |
| --------- | ------- | -------------- |
| Title     | FString | "My Clip"      |
| Duration  | float   | 30             |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#create-clip)**

| Argument | Type    |
| -------- | ------- |
| id       | FString |
| edit_url | FString |

### Get Clips
*Gets one or more video clips that were captured from streams.*

**Additional Scopes Required**

None

**Usage**

![Node](./assets/api/get_clips.png "Node")
```cpp
Twitch->API->Clips->GetClips(
    const TArray<FString>& ClipIDs,
    const TFunction<void(const FGetClipsResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter | Type      | Example Value                             |
| --------- | --------- | ----------------------------------------- |
| ClipIDs   | FString[] | ["b045196d-9ce7-4a27-a9b9-279ed341ab28"]  |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-clips)**

| Argument               | Type       |
| ---------------------- | ---------- |
| data                   | *object[]* |
| &emsp;id               | FString    |
| &emsp;url              | FString    |
| &emsp;embed_url        | FString    |
| &emsp;broadcaster_id   | FString    |
| &emsp;broadcaster_name | FString    |
| &emsp;creator_id       | FString    |
| &emsp;creator_name     | FString    |
| &emsp;video_id         | FString    |
| &emsp;game_id          | FString    |
| &emsp;language         | FString    |
| &emsp;title            | FString    |
| &emsp;view_count       | int        |
| &emsp;created_at       | FString    |
| &emsp;thumbnail_url    | FString    |
| &emsp;duration         | float      |
| &emsp;vod_offset       | int        |
| &emsp;is_featured      | bool       |

### Get Clips From Broadcaster
*Gets one or more video clips that were captured from streams.*

**Additional Scopes Required**

None

**Usage**

![Node](./assets/api/get_clips_from_broadcaster.png "Node")
```cpp
Twitch->API->Clips->GetClipsFromBroadcaster(
    const FString& BroadcasterID, bool FeaturedOnly,
    const TFunction<void(const FGetClipsResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter     | Type    | Example Value |
| ------------- | ------- | ------------- |
| BroadcasterID | FString | "12345678"    |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-clips)**

| Argument               | Type       |
| ---------------------- | ---------- |
| data                   | *object[]* |
| &emsp;id               | FString    |
| &emsp;url              | FString    |
| &emsp;embed_url        | FString    |
| &emsp;broadcaster_id   | FString    |
| &emsp;broadcaster_name | FString    |
| &emsp;creator_id       | FString    |
| &emsp;creator_name     | FString    |
| &emsp;video_id         | FString    |
| &emsp;game_id          | FString    |
| &emsp;language         | FString    |
| &emsp;title            | FString    |
| &emsp;view_count       | int        |
| &emsp;created_at       | FString    |
| &emsp;thumbnail_url    | FString    |
| &emsp;duration         | float      |
| &emsp;vod_offset       | int        |
| &emsp;is_featured      | bool       |

### Get Clips Direct Link
*Provides URLs to download the video file(s) for the specified clips.*

**Additional Scopes Required**

![Scopes](./assets/api/get_clips_direct_link_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Clips_Manage);
```

**Usage**

![Node](./assets/api/get_clips_direct_link.png "Node")
```cpp
Twitch->API->Clips->GetClipsDirectLink(
    const TArray<FString>& ClipIDs,
    const TFunction<void(const FGetClipsDrectLinkResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter | Type      | Example Value                             |
| --------- | --------- | ----------------------------------------- |
| ClipIDs   | FString[] | ["b045196d-9ce7-4a27-a9b9-279ed341ab28"]  |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-clips-download)**

| Argument                     | Type       |
| ---------------------------- | ---------- |
| data                         | *object[]* |
| &emsp;clip_id                | FString    |
| &emsp;landscape_download_url | FString    |
| &emsp;portrait_download_url  | FString    |

## Hype Train

### Get Hype Train Status
*Get the status of a Hype Train for the specified broadcaster.*

**Additional Scopes Required**

![Scopes](./assets/api/get_hype_train_status_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Hype_Train);
```

**Usage**

![Node](./assets/api/get_hype_train_status.png)
```cpp
Twitch->API->HypeTrain->GetHypeTrainStatus(
    const TFunction<void(const FHypeTrainStatusResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Paramters**

None

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-hype-train-status)**

| Argument                                 | Type       |
| ---------------------------------------- | ---------- |
| data                                     | *object[]* |
| &emsp;current                            | *object*   |
| &emsp;&emsp;id                           | FString    |
| &emsp;&emsp;broadcaster_user_id          | FString    |
| &emsp;&emsp;broadcaster_user_login       | FString    |
| &emsp;&emsp;broadcaster_user_name        | FString    |
| &emsp;&emsp;level                        | int        |
| &emsp;&emsp;total                        | int        |
| &emsp;&emsp;progress                     | int        |
| &emsp;&emsp;goal                         | int        |
| &emsp;&emsp;started_at                   | FString    |
| &emsp;&emsp;expires_at                   | FString    |
| &emsp;&emsp;type                         | FString    |
| &emsp;&emsp;is_shared_train              | bool       |
| &emsp;&emsp;top_contributions            | *object[]* |
| &emsp;&emsp;&emsp;user_id                | FString    |
| &emsp;&emsp;&emsp;user_login             | FString    |
| &emsp;&emsp;&emsp;user_name              | Fstring    |
| &emsp;&emsp;&emsp;type                   | FString    |
| &emsp;&emsp;&emsp;total                  | int        |
| &emsp;&emsp;shared_train_participants    | *object[]* |
| &emsp;&emsp;&emsp;broadcaster_user_id    | FString    |
| &emsp;&emsp;&emsp;broadcaster_user_login | FString    |
| &emsp;&emsp;&emsp;broadcaster_user_name  | FString    |
| &emsp;all_time_high                      | *object*   |
| &emsp;&emsp;level                        | int        |
| &emsp;&emsp;total                        | int        |
| &emsp;&emsp;achieved_at                  | FString    |
| &emsp;shared_all_time_high               | *object*   |
| &emsp;&emsp;level                        | int        |
| &emsp;&emsp;total                        | int        |
| &emsp;&emsp;achieved_at                  | FString    |

## Raids

### Start Raid
*Start a raid to the specified channel ID.*

**Additional Scopes Required**

![Scopes](./assets/api/start_raid_scopes.png "Scopes")
```cpp
Twitch->API->AddScope(TwitchIO::EScope::Raids);
```

**Usage**

![Node](./assets/api/start_raid.png "Node")
```cpp
Twitch->API->Raids->StartRaid(
    const FString& RecipientID,
    const TFunction<void(const FStartRaidResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter     | Type        | Example Value  |
| ------------- | ----------- | -------------- |
| RecipientID   | FString     | "12345678"     |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#start-a-raid)**

| Argument      | Type     |
| ------------- | -------- |
| created_at    | FString  |
| is_mature     | bool     |

## Users

### Get Users
*Get additional user data for the specified channel IDs and/or names.*

**Additional Scopes Required**

None

**Usage**

![Node](./assets/api/get_users.png "Node")
```cpp
Twitch->API->Users->GetUsers(
    const EMode& Identifier,
    const TArray<FString>& ChannelIDs,
    const TArray<FString>& ChannelNames,
    const TFunction<void(const FUsersData& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter    | Type        | Example Value      |
| ------------ | ----------- | ------------------ |
| Identifier   | EMode       | EMode::Chatter     |
| ChannelIDs   | FString[]   | ["12345678"]       |
| ChannelNames | FString[]   | ["ImmersiveWorks"] |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-users)**

| Argument                | Type        |
| ----------------------- | ----------- |
| data                    | *object[]*  |
| &emsp;id                | FString     |
| &emsp;display_name      | FString     |
| &emsp;login             | FString     |
| &emsp;type              | FString     |
| &emsp;broadcaster_type  | FString     |
| &emsp;description       | FString     |
| &emsp;profile_image_url | FString     |
| &emsp;offline_image_url | FString     |
| &emsp;created_at        | FString     |

### Get Users By ID
*Get additional user data for the specified channel IDs*

**Additional Scopes Required**

None

**Usage**

![Node](./assets/api/get_users_by_id.png "Node")
```cpp
Twitch->API->Users->GetUsers(
    const EMode& Identifier,
    const TArray<FString>& ChannelIDs,
    const TFunction<void(const FUsersData& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter    | Type        | Example Value      |
| ------------ | ----------- | ------------------ |
| Identifier   | EMode       | EMode::Chatter     |
| ChannelIDs   | FString[]   | ["12345678"]       |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-users)**

| Argument                | Type        |
| ----------------------- | ----------- |
| data                    | *object[]*  |
| &emsp;id                | FString     |
| &emsp;display_name      | FString     |
| &emsp;login             | FString     |
| &emsp;type              | FString     |
| &emsp;broadcaster_type  | FString     |
| &emsp;description       | FString     |
| &emsp;profile_image_url | FString     |
| &emsp;offline_image_url | FString     |
| &emsp;created_at        | FString     |

### Get Users By Name
*Get additional user data for the specified names.*

**Additional Scopes Required**

None

**Usage**

![Node](./assets/api/get_users_by_name.png "Node")
```cpp
Twitch->API->Users->GetUsers(
    const EMode& Identifier,
    const TArray<FString>& ChannelNames,
    const TFunction<void(const FUsersData& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter    | Type        | Example Value      |
| ------------ | ----------- | ------------------ |
| Identifier   | EMode       | EMode::Chatter     |
| ChannelNames | FString[]   | ["ImmersiveWorks"] |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-users)**

| Argument                | Type        |
| ----------------------- | ----------- |
| data                    | *object[]*  |
| &emsp;id                | FString     |
| &emsp;display_name      | FString     |
| &emsp;login             | FString     |
| &emsp;type              | FString     |
| &emsp;broadcaster_type  | FString     |
| &emsp;description       | FString     |
| &emsp;profile_image_url | FString     |
| &emsp;offline_image_url | FString     |
| &emsp;created_at        | FString     |

### Get Broadcaster
*Get user data based on the stored broadcaster token.*

**Additional Scopes Required**

None

**Usage**

![Node](./assets/api/get_broadcaster.png "Node")
```cpp
Twitch->API->Users->GetBroadcaster(
    const TFunction<void(const FBroadcasterData& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-users)**

| Argument          | Type    |
| ----------------- | ------- |
| id                | FString |
| display_name      | FString |
| login             | FString |
| type              | FString |
| broadcaster_type  | FString |
| description       | FString |
| profile_image_url | FString |
| offline_image_url | FString |
| created_at        | FString |

### Get Chatter
*Get user data based on the stored chatter token.*

**Additional Scopes Required**

None

**Usage**

![Node](./assets/api/get_chatter.png "Node")
```cpp
Twitch->API->Users->GetChatter(
    const TFunction<void(const FChatterData& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-users)**

| Argument          | Type    |
| ----------------- | ------- |
| id                | FString |
| display_name      | FString |
| login             | FString |
| type              | FString |
| broadcaster_type  | FString |
| description       | FString |
| profile_image_url | FString |
| offline_image_url | FString |
| created_at        | FString |

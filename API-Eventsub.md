## Contents

- **[Stream Events](#stream-events)**
    - [Stream Online](#stream-online)
    - [Stream Offline](#stream-offline)
- **[Chat Events](#chat-events)**
    - [Chat Message](#chat-message)
    - [Chat Command](#chat-command)
    - [Whisper Message](#whisper-message)
- **[Subscription Events](#subscription-events)**
    - [Subscription New](#subscription-new)
    - [Subscription Gifted](#subscription-gifted)
    - [Subscription Renewal](#subscription-renewal)
- **[Raids Events](#raid-events)**
    - [Raid Created](#raid-created)
    - [Raid Received](#raid-received)
- **[Shoutout Events](#shoutout-events)**
    - [Shoutout Created](#shoutout-created)
    - [Shoutout Received](#shoutout-received)
- **[Bits Events](#bits-events)**
    - [Cheer Bits](#cheer-bits)
    - [Channel Bits Use](#channel-bits-use)
    - [Powerups Custom](#powerups-custom)
- **[Channel Points Events](#channel-points-events)**
    - [Channel Points Automatic](#channel-points-automatic)
    - [Channel Points Custom](#channel-points-custom)
- **[Poll Events](#poll-events)**
    - [Poll Begin](#poll-begin)
    - [Poll Progress](#poll-progress)
    - [Poll End](#poll-end)
- **[Goal Events](#goal-events)**
    - [Goal Begin](#goal-begin)
    - [Goal Progress](#goal-progress)
    - [Goal End](#goal-end)
- **[Prediction Events](#prediction-events)**
    - [Prediction Begin](#prediction-begin)
    - [Prediction Progress](#prediction-progress)
    - [Prediction Lock](#prediction-lock)
    - [Prediction End](#prediction-end)
- **[Hype Train Events](#hype-train-events)**
    - [Hype Train Begin](#hype-train-begin)
    - [Hype Train Progress](#hype-train-progress)
    - [Hype Train End](#hype-train-end)
- **[Charity Campaign Events](#charity-campaign-events)**
    - [Charity Campaign Begin](#charity-campaign-begin)
    - [Charity Campaign Progress](#charity-campaign-progress)
    - [Charity Campaign Donate](#charity-campaign-donate)
    - [Charity Campaign End](#charity-campaign-end)
- **[Privilege Events](#privilege-events)**
    - [VIP Add](#vip-add)
    - [VIP Remove](#vip-remove)
    - [Moderator Add](#moderator-add)
    - [Moderator Remove](#moderator-remove)
- **[Other Events](#other-events)**
    - [Follow](#follow)

## Stream Events

### Stream Online
*The specified broadcaster starts a stream.*

![Node](./assets/events/stream_online.png "Node")
```cpp
Twitch->EventSub->OnStreamOnline(
    const TFunction<void(const FStreamOnlineEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| id                     | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| type                   | FString |
| started_at             | FString |

### Stream Offline
*The specified broadcaster stops a stream.*

![Node](./assets/events/stream_offline.png "Node")
```cpp
Twitch->EventSub->OnStreamOffline(
    const TFunction<void(const FStreamOfflineEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

## Chat Events

### Chat Message
*Any user sends a message to a specific chat room (not starting with "!").*

![Node](./assets/events/chat_message.png "Node")
```cpp
Twitch->EventSub->OnChatMessage(
    const EMode& Listener, const FString& ChannelName,
    const TFunction<void(const FChatMessageEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter   | Type    | Example Value    |
| ----------- | ------- | ---------------- |
| Listener    | EMode   | EMode::Chatter   |
| ChannelName | FString | "ImmersiveWorks" |

**Notification Data**

| Argument                        | Type       |
| ------------------------------- | ---------- |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| chatter_user_id                 | FString    |
| chatter_user_name               | FString    |
| chatter_user_login              | FString    |
| message_id                      | FString    |
| message                         | *object*   |
| &emsp;text                      | FString    |
| &emsp;fragments                 | *object[]* |
| &emsp;&emsp;type                | FString    |
| &emsp;&emsp;text                | FString    |
| &emsp;&emsp;cheermote           | *object*   |
| &emsp;&emsp;&emsp;prefix        | FString    |
| &emsp;&emsp;&emsp;bits          | int        |
| &emsp;&emsp;&emsp;tier          | int        |
| &emsp;&emsp;emote               | *object*   |
| &emsp;&emsp;&emsp;id            | FString    |
| &emsp;&emsp;&emsp;emote_set_id  | FString    |
| &emsp;&emsp;&emsp;owner_id      | FString    |
| &emsp;&emsp;&emsp;format        | FString[]  |
| &emsp;&emsp;mention             | *object*   |
| &emsp;&emsp;&emsp;user_id       | FString    |
| &emsp;&emsp;&emsp;user_login    | FString    |
| &emsp;&emsp;&emsp;user_name     | FString    |
| color                           | FString    |
| badges                          | *object[]* |
| &emsp;set_id                    | FString    |
| &emsp;id                        | FString    |
| &emsp;info                      | FString    |
| message_type                    | FString    |
| cheer                           | *object*   |
| &emsp;bits                      | int        |
| reply                           | *object*   |
| &emsp;parent_message_id         | FString    |
| &emsp;parent_message_body       | FString    |
| &emsp;parent_user_id            | FString    |
| &emsp;parent_user_login         | FString    |
| &emsp;parent_user_name          | FString    |
| &emsp;thread_message_id         | FString    |
| &emsp;thread_user_id            | FString    |
| &emsp;thread_user_login         | FString    |
| &emsp;thread_user_name          | FString    |
| channel_points_custom_reward_id | FString    |
| source_broadcaster_user_id      | FString    |
| source_broadcaster_user_name    | FString    |
| source_broadcaster_user_login   | FString    |
| source_message_id               | FString    |
| source_badges                   | *object[]* |
| &emsp;set_id                    | FString    |
| &emsp;id                        | FString    |
| &emsp;info                      | FString    |
| is_source_only                  | bool       |

### Chat Command
*Any user sends a message to a specific chat room (starting with "!").*

![Node](./assets/events/chat_command.png "Node")
```cpp
Twitch->EventSub->OnChatCommand(
    const EMode& Listener, const FString& ChannelName,
    const TFunction<void(const FChatCommandEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

| Parameter   | Type    | Example Value    |
| ----------- | ------- | ---------------- |
| Listener    | EMode   | EMode::Chatter   |
| ChannelName | FString | "ImmersiveWorks" |

**Notification Data**

| Argument                        | Type       |
| ------------------------------- | ---------- |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| chatter_user_id                 | FString    |
| chatter_user_name               | FString    |
| chatter_user_login              | FString    |
| message_id                      | FString    |
| command                         | *object*   |
| &emsp;name                      | FString    |
| &emsp;arguments                 | FString[]  |
| &emsp;argumentsString           | FString    |
| message                         | *object*   |
| &emsp;text                      | FString    |
| &emsp;fragments                 | *object[]* |
| &emsp;&emsp;type                | FString    |
| &emsp;&emsp;text                | FString    |
| &emsp;&emsp;cheermote           | *object*   |
| &emsp;&emsp;&emsp;prefix        | FString    |
| &emsp;&emsp;&emsp;bits          | int        |
| &emsp;&emsp;&emsp;tier          | int        |
| &emsp;&emsp;emote               | *object*   |
| &emsp;&emsp;&emsp;id            | FString    |
| &emsp;&emsp;&emsp;emote_set_id  | FString    |
| &emsp;&emsp;&emsp;owner_id      | FString    |
| &emsp;&emsp;&emsp;format        | FString[]  |
| &emsp;&emsp;mention             | *object*   |
| &emsp;&emsp;&emsp;user_id       | FString    |
| &emsp;&emsp;&emsp;user_login    | FString    |
| &emsp;&emsp;&emsp;user_name     | FString    |
| color                           | FString    |
| badges                          | *object[]* |
| &emsp;set_id                    | FString    |
| &emsp;id                        | FString    |
| &emsp;info                      | FString    |
| message_type                    | FString    |
| cheer                           | *object*   |
| &emsp;bits                      | int        |
| reply                           | *object*   |
| &emsp;parent_message_id         | FString    |
| &emsp;parent_message_body       | FString    |
| &emsp;parent_user_id            | FString    |
| &emsp;parent_user_login         | FString    |
| &emsp;parent_user_name          | FString    |
| &emsp;thread_message_id         | FString    |
| &emsp;thread_user_id            | FString    |
| &emsp;thread_user_login         | FString    |
| &emsp;thread_user_name          | FString    |
| channel_points_custom_reward_id | FString    |
| source_broadcaster_user_id      | FString    |
| source_broadcaster_user_name    | FString    |
| source_broadcaster_user_login   | FString    |
| source_message_id               | FString    |
| source_badges                   | *object[]* |
| &emsp;set_id                    | FString    |
| &emsp;id                        | FString    |
| &emsp;info                      | FString    |
| is_source_only                  | bool       |

### Whisper Message
*A user receives a whisper.*

![Node](./assets/events/whisper_message.png "Node")
```cpp
Twitch->EventSub->OnWhisperMessage(
    const TFunction<void(const FWhisperMessageEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument        | Type     |
| --------------- | -------- |
| from_user_id    | FString  |
| from_user_name  | FString  |
| from_user_login | FString  |
| to_user_id      | FString  |
| to_user_name    | FString  |
| to_user_login   | FString  |
| whisper_id      | FString  |
| whisper         | *object* |
| &emsp;text      | FString  |

## Subscription Events

### Subscription New
*A notification is sent when a specified channel receives a subscriber. This does not include resubscribes.*

![Node](./assets/events/subscription_new.png "Node")
```cpp
Twitch->EventSub->OnSubscriptionNew(
    const TFunction<void(const FSubscriptionNewEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| tier                   | FString |
| is_gift                | bool    |

### Subscription Gifted
*A notification when a viewer gives a gift subscription to one or more users in the specified channel.*

![Node](./assets/events/subscription_gifted.png "Node")
```cpp
Twitch->EventSub->OnSubscriptionGifted(
    const TFunction<void(const FSubscriptionGiftedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| tier                   | FString |
| total                  | int     |
| cumulative_total       | int     |
| is_anonymous           | bool    |

### Subscription Renewal
*A notification when a user sends a resubscription chat message in a specific channel.*

![Node](./assets/events/subscription_renewal.png "Node")
```cpp
Twitch->EventSub->OnSubscriptionRenewal(
    const TFunction<void(const FSubscriptionRenewalEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type       |
| ---------------------- | ---------- |
| user_id                | FString    |
| user_name              | FString    |
| user_login             | FString    |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| tier                   | FString    |
| message                | *object*   |
| &emsp;text             | FString    |
| &emsp;emotes           | *object[]* |
| &emsp;&emsp;begin      | int        |
| &emsp;&emsp;end        | int        |
| &emsp;&emsp;id         | FString    |
| cumulative_months      | int        |
| streak_months          | int        |
| duration_months        | int        |

## Raid Events

### Raid Created
*A broadcaster raids another broadcaster’s channel (outgoing).*

![Node](./assets/events/raid_created.png "Node")
```cpp
Twitch->EventSub->OnRaidCreated(
    const TFunction<void(const FRaidCreatedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                    | Type    |
| --------------------------- | ------- |
| from_broadcaster_user_id    | FString |
| from_broadcaster_user_name  | FString |
| from_broadcaster_user_login | FString |
| to_broadcaster_user_id      | FString |
| to_broadcaster_user_name    | FString |
| to_broadcaster_user_login   | FString |
| viewers                     | int     |

### Raid Received
*A broadcaster raids another broadcaster’s channel (incoming).*

![Node](./assets/events/raid_received.png "Node")
```cpp
Twitch->EventSub->OnRaidReceived(
    const TFunction<void(const FRaidReceivedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                    | Type    |
| --------------------------- | ------- |
| from_broadcaster_user_id    | FString |
| from_broadcaster_user_name  | FString |
| from_broadcaster_user_login | FString |
| to_broadcaster_user_id      | FString |
| to_broadcaster_user_name    | FString |
| to_broadcaster_user_login   | FString |
| viewers                     | int     |

## Shoutout Events

### Shoutout Created
*Sends a notification when the specified broadcaster sends a Shoutout.*

![Node](./assets/events/shoutout_created.png "Node")
```cpp
Twitch->EventSub->OnShoutoutCreated(
    const TFunction<void(const FShoutoutCreatedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                         | Type    |
| -------------------------------- | ------- |
| broadcaster_user_id              | FString |
| broadcaster_user_name            | FString |
| broadcaster_user_login           | FString |
| to_broadcaster_user_id           | FString |
| to_broadcaster_user_name         | FString |
| to_broadcaster_user_login        | FString |
| moderator_broadcaster_user_id    | FString |
| moderator_broadcaster_user_name  | FString |
| moderator_broadcaster_user_login | FString |
| viewer_count                     | int     |
| started_at                       | FString |
| cooldown_ends_at                 | FString |
| target_cooldown_ends_at          | FString |

### Shoutout Received
*Sends a notification when the specified broadcaster receives a Shoutout.*

![Node](./assets/events/shoutout_received.png "Node")
```cpp
Twitch->EventSub->OnShoutoutReceived(
    const TFunction<void(const FShoutoutReceivedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                    | Type    |
| --------------------------- | ------- |
| broadcaster_user_id         | FString |
| broadcaster_user_name       | FString |
| broadcaster_user_login      | FString |
| from_broadcaster_user_id    | FString |
| from_broadcaster_user_name  | FString |
| from_broadcaster_user_login | FString |
| viewer_count                | int     |
| started_at                  | FString |

## Bits Events

### Cheer Bits
*A user cheers on the specified channel.*

![Node](./assets/events/cheer_bits.png "Node")
```cpp
Twitch->EventSub->OnCheerBits(
    const TFunction<void(const FCheerBitsEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| message                | FString |
| bits                   | int     |
| is_anonymous           | bool    |

### Channel Bits Use
*A notification is sent whenever Bits are used on a channel.*

![Node](./assets/events/channel_bits_use.png "Node")
```cpp
Twitch->EventSub->OnChannelBitsUse(
    const TFunction<void(const FChannelBitsUse& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| bits                   | int     |
| type                   | FString |
| message                | *object* |
| &emsp;text                   | FString |
| &emsp;fragments              | *object[]* |
| &emsp;&emsp;text                   | FString |
| &emsp;&emsp;type                   | FString |
| &emsp;&emsp;emote                  | *object* |
| &emsp;&emsp;&emsp;id                     | FString |
| &emsp;&emsp;&emsp;emote_set_id           | FString |
| &emsp;&emsp;&emsp;owner_id               | FString |
| &emsp;&emsp;&emsp;format                 | FString[] |
| &emsp;&emsp;cheermote              | *object* |
| &emsp;&emsp;&emsp;prefix                 | FString |
| &emsp;&emsp;&emsp;bits                   | int     |
| &emsp;&emsp;&emsp;tier                   | int     |
| power_up               | *object* |
| &emsp;type                   | FString |
| &emsp;emote                  | *object* |
| &emsp;&emsp;id                     | FString |
| &emsp;&emsp;name                   | FString |
| &emsp;message_effect_id      | FString |
| custom_power_up        | *object* |
| &emsp;title                  | FString |
| &emsp;reward_id              | FString |

### Powerups Custom
*A viewer has redeemed a custom Power-up on the specified channel.*

![Node](./assets/events/power_ups_custom.png "Node")
```cpp
Twitch->EventSub->OnPowerupsCustom(
    const TFunction<void(const FPowerupsCustomEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type       |
| ---------------------- | ---------- |
| id                     | FString    |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| user_id                | FString    |
| user_name              | FString    |
| user_login             | FString    |
| user_input             | FString    |
| status                 | FString    |
| custom_power_up        | *object*   |
| &emsp;id               | FString    |
| &emsp;title            | FString    |
| &emsp;bits             | int        |
| &emsp;prompt           | FString    |
| redeemed_at            | FString    |

## Channel Points Events

### Channel Points Automatic
*A viewer has redeemed an automatic channel points reward on the specified channel.*

![Node](./assets/events/channel_points_automatic.png "Node")
```cpp
Twitch->EventSub->OnChannelPointsAutomatic(
    const TFunction<void(const FChannelPointsAutomaticEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type       |
| ---------------------- | ---------- |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| user_id                | FString    |
| user_name              | FString    |
| user_login             | FString    |
| id                     | FString    |
| reward                 | *object*   |
| &emsp;type             | FString    |
| &emsp;cost             | int        |
| &emsp;unlocked_emote   | *object*   |
| &emsp;&emsp;id         | FString    |
| &emsp;&emsp;name       | FString    |
| message                | *object*   |
| &emsp;text             | FString    |
| &emsp;emotes           | *object[]* |
| &emsp;&emsp;begin      | int        |
| &emsp;&emsp;end        | int        |
| &emsp;&emsp;id         | FString    |
| user_input             | FString    |
| redeemed_at            | FString    |

### Channel Points Custom
*A viewer has redeemed a custom channel points reward on the specified channel.*

![Node](./assets/events/channel_points_custom.png "Node")
```cpp
Twitch->EventSub->OnChannelPointsCustom(
    const TFunction<void(const FChannelPointsCustomEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type       |
| ---------------------- | ---------- |
| id                     | FString    |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| user_id                | FString    |
| user_name              | FString    |
| user_login             | FString    |
| user_input             | FString    |
| status                 | FString    |
| reward                 | *object*   |
| &emsp;id               | FString    |
| &emsp;title            | FString    |
| &emsp;cost             | int        |
| &emsp;prompt           | FString    |
| redeemed_at            | FString    |

## Poll Events

### Poll Begin
*A poll started on a specified channel.*

![Node](./assets/events/poll_begin.png "Node")
```cpp
Twitch->EventSub->OnPollBegin(
    const TFunction<void(const FPollBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                   | Type       |
| -------------------------- | ---------- |
| id                         | FString    |
| broadcaster_user_id        | FString    |
| broadcaster_user_name      | FString    |
| broadcaster_user_login     | FString    |
| title                      | FString    |
| choices                    | *object[]* |
| &emsp;id                   | FString    |
| &emsp;title                | FString    |
| &emsp;channel_points_votes | int        |
| &emsp;votes                | int        |
| channel_points_voting      | *object*   |
| &emsp;is_enabled           | bool       |
| &emsp;amount_per_vote      | int        |
| started_at                 | FString    |
| ends_at                    | FString    |

### Poll Progress
*Users respond to a poll on a specified channel.*

![Node](./assets/events/poll_progress.png "Node")
```cpp
Twitch->EventSub->OnPollProgress(
    const TFunction<void(const FPollProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                   | Type       |
| -------------------------- | ---------- |
| id                         | FString    |
| broadcaster_user_id        | FString    |
| broadcaster_user_name      | FString    |
| broadcaster_user_login     | FString    |
| title                      | FString    |
| choices                    | *object[]* |
| &emsp;id                   | FString    |
| &emsp;title                | FString    |
| &emsp;channel_points_votes | int        |
| &emsp;votes                | int        |
| channel_points_voting      | *object*   |
| &emsp;is_enabled           | bool       |
| &emsp;amount_per_vote      | int        |
| started_at                 | FString    |
| ends_at                    | FString    |

### Poll End
*A poll ended on a specified channel.*

![Node](./assets/events/poll_end.png "Node")
```cpp
Twitch->EventSub->OnPollEnd(
    const TFunction<void(const FPollEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                   | Type       |
| -------------------------- | ---------- |
| id                         | FString    |
| broadcaster_user_id        | FString    |
| broadcaster_user_name      | FString    |
| broadcaster_user_login     | FString    |
| title                      | FString    |
| choices                    | *object[]* |
| &emsp;id                   | FString    |
| &emsp;title                | FString    |
| &emsp;channel_points_votes | int        |
| &emsp;votes                | int        |
| channel_points_voting      | *object*   |
| &emsp;is_enabled           | bool       |
| &emsp;amount_per_vote      | int        |
| status                     | FString    |
| started_at                 | FString    |
| ended_at                   | FString    |

## Goal Events

### Goal Begin
*Get notified when a broadcaster begins a goal.*

![Node](./assets/events/goal_begin.png "Node")
```cpp
Twitch->EventSub->OnGoalBegin(
    const TFunction<void(const FGoalBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| id                     | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| type                   | FString |
| description            | FString |
| current_amount         | int     |
| target_amount          | int     |
| started_at             | FString |

### Goal Progress
*Get notified when progress (either positive or negative) is made towards a broadcaster’s goal.*

![Node](./assets/events/goal_progress.png "Node")
```cpp
Twitch->EventSub->OnGoalProgress(
    const TFunction<void(const FGoalProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| id                     | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| type                   | FString |
| description            | FString |
| current_amount         | int     |
| target_amount          | int     |
| started_at             | FString |

### Goal End
*Get notified when a broadcaster ends a goal.*

![Node](./assets/events/goal_end.png "Node")
```cpp
Twitch->EventSub->OnGoalEnd(
    const TFunction<void(const FGoalEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| id                     | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| type                   | FString |
| description            | FString |
| current_amount         | int     |
| target_amount          | int     |
| is_achieved            | bool    |
| started_at             | FString |
| ended_at               | FString |

## Prediction Events

### Prediction Begin
*A Prediction started on a specified channel.*

![Node](./assets/events/prediction_begin.png "Node")
```cpp
Twitch->EventSub->OnPredictionBegin(
    const TFunction<void(const FPredictionBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                        | Type       |
| ------------------------------- | ---------- |
| id                              | FString    |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| title                           | FString    |
| outcomes                        | *object[]* |
| &emsp;id                        | FString    |
| &emsp;title                     | FString    |
| &emsp;color                     | FString    |
| &emsp;users                     | int        |
| &emsp;channel_points            | int        |
| &emsp;top_predictors            | *object[]* |
| &emsp;&emsp;user_id             | FString    |
| &emsp;&emsp;user_name           | FString    |
| &emsp;&emsp;user_login          | FString    |
| &emsp;&emsp;channel_points_used | int        |
| started_at                      | FString    |
| locks_at                        | FString    |

### Prediction Progress
*Users participated in a Prediction on a specified channel.*

![Node](./assets/events/prediction_progress.png "Node")
```cpp
Twitch->EventSub->OnPredictionProgress(
    const TFunction<void(const FPredictionProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                        | Type       |
| ------------------------------- | ---------- |
| id                              | FString    |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| title                           | FString    |
| outcomes                        | *object[]* |
| &emsp;id                        | FString    |
| &emsp;title                     | FString    |
| &emsp;color                     | FString    |
| &emsp;users                     | int        |
| &emsp;channel_points            | int        |
| &emsp;top_predictors            | *object[]* |
| &emsp;&emsp;user_id             | FString    |
| &emsp;&emsp;user_name           | FString    |
| &emsp;&emsp;user_login          | FString    |
| &emsp;&emsp;channel_points_used | int        |
| started_at                      | FString    |
| locks_at                        | FString    |

### Prediction Lock
*A Prediction was locked on a specified channel.*

![Node](./assets/events/prediction_lock.png "Node")
```cpp
Twitch->EventSub->OnPredictionLock(
    const TFunction<void(const FPredictionLockEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                        | Type       |
| ------------------------------- | ---------- |
| id                              | FString    |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| title                           | FString    |
| outcomes                        | *object[]* |
| &emsp;id                        | FString    |
| &emsp;title                     | FString    |
| &emsp;color                     | FString    |
| &emsp;users                     | int        |
| &emsp;channel_points            | int        |
| &emsp;top_predictors            | *object[]* |
| &emsp;&emsp;user_id             | FString    |
| &emsp;&emsp;user_name           | FString    |
| &emsp;&emsp;user_login          | FString    |
| &emsp;&emsp;channel_points_used | int        |
| started_at                      | FString    |
| locked_at                       | FString    |

### Prediction End
*A Prediction ended on a specified channel.*

![Node](./assets/events/prediction_end.png "Node")
```cpp
Twitch->EventSub->OnPredictionEnd(
    const TFunction<void(const FPredictionEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                        | Type       |
| ------------------------------- | ---------- |
| id                              | FString    |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| title                           | FString    |
| winning_outcome_id              | FString    |
| outcomes                        | *object[]* |
| &emsp;id                        | FString    |
| &emsp;title                     | FString    |
| &emsp;color                     | FString    |
| &emsp;users                     | int        |
| &emsp;channel_points            | int        |
| &emsp;top_predictors            | *object[]* |
| &emsp;&emsp;user_id             | FString    |
| &emsp;&emsp;user_name           | FString    |
| &emsp;&emsp;user_login          | FString    |
| &emsp;&emsp;channel_points_won  | int        |
| &emsp;&emsp;channel_points_used | int        |
| status                          | FString    |
| started_at                      | FString    |
| ended_at                        | FString    |

## Hype Train Events

### Hype Train Begin
*A Hype Train begins on the specified channel.*

![Node](./assets/events/hype_train_begin.png "Node")
```cpp
Twitch->EventSub->OnHypeTrainBegin(
    const TFunction<void(const FHypeTrainBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                     | Type       |
| ---------------------------- | ---------- |
| id                           | FString    |
| broadcaster_user_id          | FString    |
| broadcaster_user_name        | FString    |
| broadcaster_user_login       | FString    |
| total                        | int        |
| progress                     | int        |
| goal                         | int        |
| top_contributions            | *object[]* |
| &emsp;user_id                | FString    |
| &emsp;user_name              | FString    |
| &emsp;user_login             | FString    |
| &emsp;type                   | FString    |
| &emsp;total                  | int        |
| level                        | int        |
| all_time_high_total          | int        |
| all_time_high_level          | int        |
| started_at                   | FString    |
| expires_at                   | FString    |
| type                         | FString    |
| is_shared_train              | bool       |
| shared_train_participants    | *object[]* |
| &emsp;broadcaster_user_id    | FString    |
| &emsp;broadcaster_user_login | FString    |
| &emsp;broadcaster_user_name  | FString    |

### Hype Train Progress
*A Hype Train makes progress on the specified channel.*

![Node](./assets/events/hype_train_progress.png "Node")
```cpp
Twitch->EventSub->OnHypeTrainProgress(
    const TFunction<void(const FHypeTrainProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                     | Type       |
| ---------------------------- | ---------- |
| id                           | FString    |
| broadcaster_user_id          | FString    |
| broadcaster_user_name        | FString    |
| broadcaster_user_login       | FString    |
| total                        | int        |
| progress                     | int        |
| goal                         | int        |
| top_contributions            | *object[]* |
| &emsp;user_id                | FString    |
| &emsp;user_name              | FString    |
| &emsp;user_login             | FString    |
| &emsp;type                   | FString    |
| &emsp;total                  | int        |
| level                        | int        |
| started_at                   | FString    |
| expires_at                   | FString    |
| type                         | FString    |
| is_shared_train              | bool       |
| shared_train_participants    | *object[]* |
| &emsp;broadcaster_user_id    | FString    |
| &emsp;broadcaster_user_login | FString    |
| &emsp;broadcaster_user_name  | FString    |

### Hype Train End
*A Hype Train ends on the specified channel.*

![Node](./assets/events/hype_train_end.png "Node")
```cpp
Twitch->EventSub->OnHypeTrainEnd(
    const TFunction<void(const FHypeTrainEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument                     | Type       |
| ---------------------------- | ---------- |
| id                           | FString    |
| broadcaster_user_id          | FString    |
| broadcaster_user_name        | FString    |
| broadcaster_user_login       | FString    |
| total                        | int        |
| top_contributions            | *object[]* |
| &emsp;user_id                | FString    |
| &emsp;user_name              | FString    |
| &emsp;user_login             | FString    |
| &emsp;type                   | FString    |
| &emsp;total                  | int        |
| level                        | int        |
| started_at                   | FString    |
| ended_at                     | FString    |
| cooldown_ends_at             | FString    |
| type                         | FString    |
| is_shared_train              | bool       |
| shared_train_participants    | *object[]* |
| &emsp;broadcaster_user_id    | FString    |
| &emsp;broadcaster_user_login | FString    |
| &emsp;broadcaster_user_name  | FString    |

## Charity Campaign Events

### Charity Campaign Begin
*Sends an event notification when the broadcaster starts a charity campaign.*

![Node](./assets/events/charity_campaign_begin.png "Node")
```cpp
Twitch->EventSub->OnCharityCampaignBegin(
    const TFunction<void(const FCharityCampaignBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type     |
| ---------------------- | -------- |
| id                     | FString  |
| broadcaster_user_id    | FString  |
| broadcaster_user_name  | FString  |
| broadcaster_user_login | FString  |
| charity_name           | FString  |
| charity_description    | FString  |
| charity_logo           | FString  |
| charity_website        | FString  |
| current_amount         | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| target_amount          | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| started_at             | FString  |

### Charity Campaign Progress
*Sends an event notification when progress is made towards the campaign’s goal or when the broadcaster changes the fundraising goal.*

![Node](./assets/events/charity_campaign_progress.png "Node")
```cpp
Twitch->EventSub->OnCharityCampaignProgress(
    const TFunction<void(const FCharityCampaignProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type     |
| ---------------------- | -------- |
| id                     | FString  |
| broadcaster_user_id    | FString  |
| broadcaster_user_name  | FString  |
| broadcaster_user_login | FString  |
| charity_name           | FString  |
| charity_description    | FString  |
| charity_logo           | FString  |
| charity_website        | FString  |
| current_amount         | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| target_amount          | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |

### Charity Campaign Donate
*Sends an event notification when a user donates to the broadcaster’s charity campaign.*

![Node](./assets/events/charity_campaign_donate.png "Node")
```cpp
Twitch->EventSub->OnCharityCampaignDonate(
    const TFunction<void(const FCharityCampaignDonateEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type     |
| ---------------------- | -------- |
| id                     | FString  |
| broadcaster_user_id    | FString  |
| broadcaster_user_name  | FString  |
| broadcaster_user_login | FString  |
| charity_name           | FString  |
| charity_description    | FString  |
| charity_logo           | FString  |
| charity_website        | FString  |
| current_amount         | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| target_amount          | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |

### Charity Campaign End
*Sends an event notification when the broadcaster stops a charity campaign.*

![Node](./assets/events/charity_campaign_end.png "Node")
```cpp
Twitch->EventSub->OnCharityCampaignEnd(
    const TFunction<void(const FCharityCampaignEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type     |
| ---------------------- | -------- |
| id                     | FString  |
| broadcaster_user_id    | FString  |
| broadcaster_user_name  | FString  |
| broadcaster_user_login | FString  |
| charity_name           | FString  |
| charity_description    | FString  |
| charity_logo           | FString  |
| charity_website        | FString  |
| current_amount         | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| target_amount          | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| stopped_at             | FString  |

## Privilege Events

### VIP Add
*A VIP is added to the channel.*

![Node](./assets/events/vip_add.png "Node")
```cpp
Twitch->EventSub->OnVipAdd(
    const TFunction<void(const FVipAddEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

### VIP Remove
*A VIP is removed from the channel.*

![Node](./assets/events/vip_remove.png "Node")
```cpp
Twitch->EventSub->OnVipRemove(
    const TFunction<void(const FVipRemoveEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

### Moderator Add
*Moderator privileges were added to a user on a specified channel.*

![Node](./assets/events/moderator_add.png "Node")
```cpp
Twitch->EventSub->OnModeratorAdd(
    const TFunction<void(const FModeratorAddEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

### Moderator Remove
*Moderator privileges were removed from a user on a specified channel.*

![Node](./assets/events/moderator_remove.png "Node")
```cpp
Twitch->EventSub->OnModeratorRemove(
    const TFunction<void(const FModeratorRemoveEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

## Other Events

### Follow
*A specified channel receives a follow.*

![Node](./assets/events/follow.png "Node")
```cpp
Twitch->EventSub->OnFollow(
    const TFunction<void(const FFollowEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**

None

**Notification Data**

| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| followed_at            | FString |


### create  
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#create-guild)
  - Create a new [guild](https://discord.com/developers/docs/resources/guild#guild-object). Returns a guild object on success. Fires a [Guild Create](https://discord.com/developers/docs/topics/gateway-events#guild-create) Gateway event.
>**_📍_** This endpoint only requires a name. All other options are optional.
```js
        const api = require('mapih');
        api.Discord.Guilds.create({
            name: 'some-guild-name'
        })
```
  
  
### getGuild  
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild)
  - Returns the [guild](https://discord.com/developers/docs/resources/guild#guild-object) object for the given id. If `with_counts` is set to `true`, this endpoint will also return `approximate_member_count` and `approximate_presence_count` for the guild.
```js
        const api = require('mapih');
        api.Discord.Guilds.getGuild({
            guild_id: '0123456789123456789',
            with_counts: false
        })
```
  
  
### previewGuild  
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild-preview)
  - Returns the [guild preview](https://discord.com/developers/docs/resources/guild#guild-preview-object) object for the given id. If the user is not in the guild, then the guild must be lurkable.
```js
        const api = require('mapih');
        api.Discord.Guilds.previewGuild({
            guild_id: '0123456789123456789'
        })
```
  
  
### modifyGuild  
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#modify-guild)
  - Modify a guild's settings. Requires the `MANAGE_GUILD` permission. Returns the updated [guild](https://discord.com/developers/docs/resources/guild#guild-object) object on success. Fires a [Guild Update](https://discord.com/developers/docs/topics/gateway-events#guild-update) Gateway event.
>**_📍_** All parameters to this endpoint are optional
```js
        const api = require('mapih');
        api.Discord.Guilds.modifyGuild({
            guild_id: '0123456789123456789'
        })
```
  
  
### deleteGuild
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#delete-guild)
  - Delete a guild permanently. User must be owner. Returns `204 No Content` on success. Fires a [Guild Delete](https://discord.com/developers/docs/topics/gateway-events#guild-delete) Gateway event.  
```js
        const api = require('mapih');
        api.Discord.Guilds.deleteGuild({
            guild_id: '0123456789123456789'
        })
```


### getAllGuildBans
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild-bans)
  - Returns a list of [ban](https://discord.com/developers/docs/resources/guild#ban-object) objects for the users banned from this guild. Requires the `BAN_MEMBERS` permission.  
```js
        const api = require('mapih');
        api.Discord.Guilds.getAllGuildBans({
            guild_id: '0123456789123456789',
            limit: 10
        })
```

### getGuildBan
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild-ban)
  - Returns a [ban](https://discord.com/developers/docs/resources/guild#ban-object) object for the given user or a 404 not found if the ban cannot be found. Requires the `BAN_MEMBERS` permission.  
```js
        const api = require('mapih');
        api.Discord.Guilds.getGuildBan({
            guild_id: '0123456789123456789',
            user_id: '0123456789123456789'
        })
```

### createGuildBan
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#create-guild-ban)
  - Create a guild ban, and optionally delete previous messages sent by the banned user. Requires the `BAN_MEMBERS` permission. Returns a `204` empty response on success. Fires a [Guild Ban Add](https://discord.com/developers/docs/topics/gateway-events#guild-ban-add) Gateway event.  
```js
        const api = require('mapih');
        api.Discord.Guilds.createGuildBan({
            guild_id: '0123456789123456789',
            user_id: '0123456789123456789'
        })
```

### removeGuildBan
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#remove-guild-ban)
  - Remove the ban for a user. Requires the `BAN_MEMBERS` permissions. Returns a `204` empty response on success. Fires a [Guild Ban Remove](https://discord.com/developers/docs/topics/gateway-events#guild-ban-remove) Gateway event.  
```js
        const api = require('mapih');
        api.Discord.Guilds.removeGuildBan({
            guild_id: '0123456789123456789',
            user_id: '0123456789123456789'
        })
```


### getGuildRoles
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild-roles)
  - Returns a list of [role](https://discord.com/developers/docs/topics/permissions#role-object) objects for the guild.  
```js
        const api = require('mapih');
        api.Discord.Guilds.getGuildRoles({
            guild_id: '0123456789123456789'
        })
```

## Guilds.channels  

### getChannels
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild-channels)
  - Returns a list of guild [channel](https://discord.com/developers/docs/resources/channel#channel-object) objects. Does not include threads.  
```js
        const api = require('mapih');
        api.Discord.Guilds.channels.getChannels({
            guild_id: '0123456789123456789'
        })
```

### createChannel
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#create-guild-channel)
  - Create a new [channel](https://discord.com/developers/docs/resources/channel#channel-object) object for the guild. Requires the `MANAGE_CHANNELS` permission. If setting permission overwrites, only permissions your bot has in the guild can be allowed/denied. Setting `MANAGE_ROLES` permission in [channels](https://discord.com/developers/docs/resources/channel#channel-object) is only possible for guild administrators. Returns the new channel object on success. Fires a [Channel Create](https://discord.com/developers/docs/topics/gateway-events#channel-create) Gateway event.  
>**_📍_** All parameters to this endpoint are optional except for `name` and [`type`](https://discord.com/developers/docs/resources/channel#channel-object-channel-types).
```js
        const api = require('mapih');
        api.Discord.Guilds.channels.createChannel({
            name: 'some-guild-name',
            type: `0`
        })
```

### modifyChannelPosition
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#modify-guild-channel-positions)
  - Modify the positions of a set of [channel](https://discord.com/developers/docs/resources/channel#channel-object) objects for the guild. Requires `MANAGE_CHANNELS` permission. Returns a 204 empty response on success. Fires multiple [Channel Update](https://discord.com/developers/docs/topics/gateway-events#channel-update) Gateway events.
```js
        const api = require('mapih');
        api.Discord.Guilds.channels.modifyChannelPosition({
            guild_id: '0123456789123456789'
            channel_id: '0123456789123456789',
            position: 1
        })
```

### listActiveThreads
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#list-active-guild-threads)
  - Returns all active threads in the guild, including public and private threads. Threads are ordered by their `id`, in descending order.  
```js
        const api = require('mapih');
        api.Discord.Guilds.channels.listActiveThreads({
            guild_id: '0123456789123456789'
        })
```

## Guilds.members

### getMember
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild-member)
  - Returns a [guild member](https://discord.com/developers/docs/resources/guild#guild-member-object) object for the specified user.  
```js
        const api = require('mapih');
        api.Discord.Guilds.members.getMember({
            guild_id: '0123456789123456789',
            user_id: '0123456789123456789'
        })
```


### getAllMembers
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#list-guild-members)
  - Returns a list of [guild member](https://discord.com/developers/docs/resources/guild#guild-member-object) objects that are members of the guild.  
```js
        const api = require('mapih');
        api.Discord.Guilds.members.getAllMembers({
            guild_id: '0123456789123456789',
            limit: 50
        })
```

### removeGuildMember
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#remove-guild-member)
  - Removes a role from a [guild member](https://discord.com/developers/docs/resources/guild#guild-member-object). Requires the `MANAGE_ROLES` permission. Returns a 204 empty response on success. Fires a [Guild Member Update](https://discord.com/developers/docs/topics/gateway-events#guild-member-update) Gateway event.  
```js
        const api = require('mapih');
        api.Discord.Guilds.members.removeGuildMember({
            guild_id: '0123456789123456789',
            user_id: '0123456789123456789'
        })
```

### modifyGuildMember
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#modify-guild-member)
  - Modify attributes of a [guild member](https://discord.com/developers/docs/resources/guild#guild-member-object). Returns a 200 OK with the [guild member](https://discord.com/developers/docs/resources/guild#guild-member-object) as the body. Fires a [Guild Member Update](https://discord.com/developers/docs/topics/gateway-events#guild-member-update) Gateway event. If the `channel_id` is set to null, this will force the target user to be disconnected from voice.  
```js
        const api = require('mapih');
        api.Discord.Guilds.members.modifyGuildMember({
            guild_id: '0123456789123456789',
            user_id: '0123456789123456789',
            // the following parameters are optional
            nick: ?,
            role: ?,
            mute: ?,
            deaf: ?,
            channel_id: ?,
            communication_disabled_until: ?
        })
```


### addGuildMemberRole
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#add-guild-member-role)
  - Adds a role to a [guild member](https://discord.com/developers/docs/resources/guild#guild-member-object). Requires the `MANAGE_ROLES` permission. Returns a 204 empty response on success. Fires a [Guild Member Update](https://discord.com/developers/docs/topics/gateway-events#guild-member-update) Gateway event.  
```js
        const api = require('mapih');
        api.Discord.Guilds.members.addGuildMemberRole({
            guild_id: '0123456789123456789',
            user_id: '0123456789123456789',
            role_id: '0123456789123456789'
        })
```


### removeGuildMemberRole
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#remove-guild-member-role)
  - Removes a role from a [guild member](https://discord.com/developers/docs/resources/guild#guild-member-object). Requires the `MANAGE_ROLES` permission. Returns a 204 empty response on success. Fires a [Guild Member Update](https://discord.com/developers/docs/topics/gateway-events#guild-member-update) Gateway event.  
```js
        const api = require('mapih');
        api.Discord.Guilds.members.removeGuildMemberRole({
            guild_id: '0123456789123456789',
            user_id: '0123456789123456789',
            role_id: '0123456789123456789'
        })
```

                                                                                                                               [Back to Top](https://github.com/gidsola/mapih/wiki/Guilds)
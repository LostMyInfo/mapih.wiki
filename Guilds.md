
### create  
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#create-guild)
>**_📍_** This endpoint only requires a name. All other options are optional.
```js
        const api = require('mapih');
        api.Discord.Guilds.create({
            name: 'some-guild-name'
        })
```
  
  
### getGuild  
  - [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild)
  - If `with_counts` is set to `true`, this endpoint will also return `approximate_member_count` and `approximate_presence_count` for the guild.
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
  
  

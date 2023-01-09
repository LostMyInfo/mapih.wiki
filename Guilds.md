
#### Create Guild: [Dev Docs](https://discord.com/developers/docs/resources/guild#create-guild)
  - This endpoint only requires a name. All other options are optional.
```js
        const api = require('mapih');
        api.Discord.Guilds.create({
            name: 'some-guild-name'
        })
```

#### Get Guild: [Dev Docs](https://discord.com/developers/docs/resources/guild#get-guild)
  - This endpoint only requires an id.  If `with_counts` is set to `true`, this endpoint will also return `approximate_member_count` and `approximate_presence_count` for the guild.
```js
        const api = require('mapih');
        api.Discord.Guilds.getGuild({
            guild_id: '0123456789123456789',
            with_counts: false
        })
```
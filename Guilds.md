
##### Create Guild: [Dev Docs](https://discord.com/developers/docs/resources/guild#create-guild)
  - This endpoint only requires a name. All other options are optional.
```js
        const api = require('mapih');
        api.Discord.Guilds.create({
            name: 'some-guild-name'
        })
```
Discord Resource: [Here](https://discord.com/developers/docs/resources/guild#guild-resource)  

#### Guilds
##### Create Guild: [Link](https://discord.com/developers/docs/resources/guild#create-guild)
  - This endpoint only requires a name. All other options are optional.
```js
        const api = require('mapih');
        api.Discord.Guilds.create({
            name: 'some-guild-name'
        })
```
Welcome to the mapih wiki!

<u>Table of Contents:</u>
1. [Interactions](https://github.com/gidsola/mapih/wiki/Index#interactions)
2. [Oauth2](https://github.com/gidsola/mapih/wiki/Oauth2)

# Interactions




### Callbacks:
**https://discord.com/developers/docs/interactions/receiving-and-responding#interaction-response-object-interaction-callback-type**  

| name | type | description |
|---|---|---|
| callback.reply  | 4 | Immediately respond to an interaction. |
| callback.defer  | 5 | Show thinking state, create followup after. |
| callback.component_defer  | 6 | Deferred message for components. |
| callback.component_update  | 7 | Components message update. |
| callback.autocomplete_reply  | 8 | Show autocomplete results |
| callback.modal_reply  | 9 | Reply to command with modal popup |
| callback.get_original  | @ | Get original interaction. |
| callback.edit_original  | @ | Edit original interaction. |
| callback.delete_original  | @ | Delete original interaction. |


### FollowUps:
**https://discord.com/developers/docs/interactions/receiving-and-responding#followup-messages**  

| name  | description  |
|---|---|
| followup.create  | Create a followup message for an Interaction.  |
| followup.edit  | Edits a followup message for an Interaction.  |
| followup.get  | Returns a followup message for an Interaction.  |
| followup.del  | Deletes a followup message for an Interaction.  |

### Examples:

```js  
const api = require(`mapih`);   

await api.Discord.Interactions.callback.defer(params, {ephemeral: false});

  let stuff = "Hello World";

  if (stuff) {
    try {
      await api.Discord.Interactions.followup.create(params, {
        ephemeral: false,
        content: stuff,
      });
    } catch (e) {
      console.log(e);
    }
  }
```  


```js  
const api = require(`mapih`);   

await api.Discord.Interactions.callback.modal_reply(params, {
    custom_id: `suggestion`,
    title: `Suggestion Box`,
    components: [{
      type: 1,
      components: [{
        type: 4,
        custom_id: "suggestion",
        label: "Suggestion:",
        style: 2,
        min_length: 1,
        max_length: 300,
        placeholder: "I love Ghastli!",
        required: true
      }]
    }]
  });
```  


```js
const api = require(`mapih`);   

await api.Discord.Interactions.callback.reply(params, {
  ephemeral: true,
  content: '',
  embeds: [
    {
      type: `rich`,
      title: `title`,
      description: `description.`,
      color: 0x082020,
      thumbnail: {
        url: `https://`,
        height: 0,
        width: 0,
      },
      author: {
        name: `author`,
      },
      footer: {
        text: `footer text goes here, you can make it substantial.`,
        icon_url: `https://`,
      },
    },
  ],
  components: [
    {
      type: 1,
      components: [
        {
          style: 2,
          label: `label`,
          custom_id: `id`,
          disabled: false,
          type: 2,
        },
        {
          style: 2,
          label: `label`,
          custom_id: `id`,
          disabled: false,
          type: 2,
        },
        {
          style: 2,
          label: `label`,
          custom_id: `id`,
          disabled: false,
          type: 2,
        },
      ],
    },
  ],
});
```


```js
const api = require(`mapih`);   

await api.Discord.Interactions.callback.component_defer(params, {ephemeral: true});

  if (!params.member.roles.includes(roleid)) {
    await interaction.followup.edit(params, {
      message_id: @message.id,
      content: ``,
      embeds: [
        {
          type: 'rich',
          title: `Error!`,
          description: `🔔 This is not one of your roles.`,
          color: 0x082020,
        },
      ],
      components: ,
    });  
```  



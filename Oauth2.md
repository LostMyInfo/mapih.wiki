

#### Functions  

<https://discord.com/developers/docs/topics/oauth2>  

| name | params | description |
|---|---|---|
| getToken()  | CLIENT_ID, CLIENT_SECRET, OAUTH2_REDIRECT, CODE | Get user or bot Bearer Token. |
| getCredentials()  | BEARER_TOKEN | Get user credentials. |
| getClientCredentials()  | CLIENT_ID, CLIENT_SECRET, SCOPE | Get bot owner credentials. |
| refreshToken()  | CLIENT_ID, CLIENT_SECRET, REFRESH_TOKEN | Refresh a Bearer Token. |
| revokeToken()  | CLIENT_ID, CLIENT_SECRET, BEARER_TOKEN | Revoke a Bearer Token. |  

**<u>OAUTH2_REDIRECT</u>:** is the url endpoint for your Oauth2.  
**This is the same redirect url used for your oauth2 authorization link that was generated in the Discord developers portal.*  

#### Basic Usage

```js
const api = require(`mapih`);

let bearerToken = await api.Discord.Oauth2.getToken(CLIENT_ID, CLIENT_SECRET, OAUTH2_REDIRECT, CODE);  
let refreshToken = await api.Discord.Oauth2.refreshToken(CLIENT_ID, CLIENT_SECRET, REFRESH_TOKEN);  
let clientCredentials = await api.Discord.Oauth2.getClientCredentials(CLIENT_ID, CLIENT_SECRET, SCOPE);  
let credentials = await api.Discord.Oauth2.getCredentials(BEARER_TOKEN);  

revokeToken() is still untested  
let revoked = await api.Discord.Oauth2.revokeToken(CLIENT_ID, CLIENT_SECRET, BEARER_TOKEN);
```



A tutorial is available: [Here](https://autocode.com/Good-sie/threads/oauth2-flow-for-autocode-tutorial-oauth-house-ghastli-72f7eae9/).  

[Back to Top](https://github.com/gidsola/mapih/wiki/Oauth2)
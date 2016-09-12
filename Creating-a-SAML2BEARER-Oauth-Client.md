To create an OAuth client to use with SAML assertions, create a new OAuth client of the SAML2BEARER type. This is currently only possible through the API.

Make a request to [POST /api/v2/oauth/clients](https://developer.mypurecloud.com/api/rest/v2/oauth/index.html#postOauthClients) with the property `"authorizedGrantType":"SAML2BEARER"`. The rest of the properties should be set according to your configuration. Here is an example request body:

```
POST /api/v2/oauth/clients HTTP/1.1
Host: api.mypurecloud.com
Authorization: bearer mytoken
Content-Type: application/json

{
   "name": "Saml 2 Bearer Client",
   "accessTokenValiditySeconds": 84600,
   "description": "A SAML client",
   "registeredRedirectUri": [
      "https://localhost:8443" 
    ],
   "authorizedGrantType": "SAML2BEARER"
}
```
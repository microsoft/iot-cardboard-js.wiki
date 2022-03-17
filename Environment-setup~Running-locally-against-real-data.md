If you want to run locally and talk to a real ADT endpoint instead of mock data you'll need to do the following.

Add this entry to your hosts file
`127.0.0.1  adtexplorer-tsi-local.azurewebsites.net`

And in your secrets.user.js make sure you have the same `redirectUri`
```js
    adt: {
        hostUrl: 'ADT_INSTANCE_URL',
        aadParameters: {
            authority: 'AUTHORITY_PLACEHOLDER',
            clientId: 'CLIENTID_PLACEHOLDER',
            scope: 'SCOPE_PLACEHOLDER',
            redirectUri: 'adtexplorer-tsi-local.azurewebsites.net',
        }
    },
```
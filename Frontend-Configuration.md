Configure backend socket URL for front-end:

1. Set environment variables in `.env` file which will be used by development environment (`yarn start:dev`)
2. Set environment variables in `.env.production` file which will be used by production environment 
 (`yarn build` followed by `yarn start:prod`)

Operating system environment will be given first priority

```
export VUE_APP_SOCKET_URL=http://ws.ethvm.lan
export VUE_APP_SOCKET_PORT=80
```

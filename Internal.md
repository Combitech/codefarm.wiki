## Setup
* mongo -> docker run
* rabbitmq -> local
* components -> pm2 (run in rel mode)

## Scripts
* All steps assume you are logged in as farmer
* Script should be revision controlled in ~/config repo and symlinked out
* Scripts should have -e flag set

### Recreating all components on latest master
```bash
./updateMaster
```

### Creating all components (need to be deleted first)
```bash
./pm2setupAll
```

### Starting, stopping, deleting individual components
See [pm2](http://pm2.keymetrics.io/)

### Uploading new config (patched with auth data)
```bash
./create-config-with-auth
```

## Install
### Services
Execute `yarn` or `npm install` in the following directories:
* `src/app/*` (services)
* `src/scripts`
```bash
#!/bin/bash
for serviceDir in $(ls -d src/app/*); do
  pushd $serviceDir
  npm install
  popd
done
pushd src/scripts
npm install
popd
```
### MongoDB
Install on host or run in docker `src/containers/mongo/Dockerfile`.
Build and start using [docker-compose](https://docs.docker.com/compose/)
```bash
cd src/scripts
docker-compose up mongo
```
### RabbitMQ
Install on host or run in docker `src/containers/rabbitmq/Dockerfile`.
Build and start using [docker-compose](https://docs.docker.com/compose/)
```bash
cd src/scripts
docker-compose up rabbitmq
```

## Start Code Farm
### Start services (development mode)
Execute `yarn start-dev` or `npm start-dev` in `src/app/*`

### Configure
All services except *Mgmt* needs a config to go online. The config is owned by *Mgmt*. Make sure *Mgmt* service is $
```bash
cd src/scripts
yarn create-config
```

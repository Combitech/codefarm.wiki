# Setup

## Prerequisites
* [Node 7.3.0](https://nodejs.org/en/blog/release/v7.3.0/) or later
* [Yarn 0.19.1](https://libraries.io/npm/yarn/0.19.1) (bug in later versions at the time of writing)
* [docker-compose version 1.9.0](https://docs.docker.com/compose/install/) or later
* [CodeFarm](https://github.com/Combitech/codefarm/) repo cloned

All following instructions assume CWD is CodeFarm $GIT_ROOT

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
Alternatively, build and run using docker
```bash
cd scr/containers/mongo
docker build -t codefarm/mongo:0.0.0 .
docker run codefarm/mongo:0.0.0
```

### RabbitMQ
Install on host or run in docker `src/containers/rabbitmq/Dockerfile`.
Build and start using [docker-compose](https://docs.docker.com/compose/)
```bash
cd src/scripts
docker-compose up rabbitmq
```
Alternatively, build and run using docker
```bash
cd scr/containers/rabbitmq
docker build -t codefarm/rabbitmq:0.0.0 .
docker run codefarm/rabbitmq:0.0.0
```

## Start Code Farm
### Start services (development mode)
Execute `yarn start-dev` or `npm start-dev` in `src/app/*`
### Start services (release mode)
Execute `yarn start-rel` or `npm start-rel` in `src/app/*`
### Start services using [pm2](http://pm2.keymetrics.io/) (development mode)
Execute `pm2 start npm --name <component> -- run start-dev` in `src/app/*`
### Start services using [pm2](http://pm2.keymetrics.io/) (release mode)
**Observe:** For the UI component in release mode you must run the `compile-client` target before the `start-rel`
Execute `pm2 start npm --name <component> -- run start-rel` in `src/app/*`
You can now use pm2 stop, restart, logs to control the processes
## Configure
### Mgmt
All services except *Mgmt* needs a config to go online. The config is owned by *Mgmt*. Make sure *Mgmt* service is $
```bash
cd src/scripts
yarn create-config -- --authname <authentication name> --authpass <authentication password>
```
The `--authname` and `--authpass` are optional and provide basic authentication for the UI

### Basic configuration in UI
Navigate your browser to the UI on port 19898 on the machine where CodeFarm is set up
#### Default log repo backend
Create a log repo backend "Default" in Management -> Log Repository Backends
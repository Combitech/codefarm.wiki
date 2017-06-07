
***
_**Note! This page needs to be updated with information regarding howto configure CodeFarm, see [[Setup Docker]] page for now.**_
***


# Setup

## Prerequisites
* [Node 7.3.0](https://nodejs.org/en/blog/release/v7.3.0/) or later
* [Yarn](https://yarnpkg.com)
* [docker-compose version 1.9.0](https://docs.docker.com/compose/install/) or later
* [CodeFarm](https://github.com/Combitech/codefarm/) repo cloned
* [PM2](http://pm2.keymetrics.io/)

All following instructions assume `CWD` is the root directory of the cloned CodeFarm repo.

## Build
### All-in-one
run `ci/cf-build.sh` with `dev` or `rel` flag (development mode vs release mode)
### Build a service manually
Execute `yarn` or `npm install` in `src/app/<service>`

## Run
### All-in-one
run `ci/cf-setup.sh` with `dev` or `rel` flag (development mode vs release mode). This will start:
* Services in pm2
* mongoDB in pm2 (via docker-compose)
* rabbitMQ in pm2 (via docker-compose)
You can now use pm2 stop, restart, logs to control the processes
### Run a service manually
run `yarn start-dev` or `yarn start-rel` in `src/app/<service>`
### Run RabbitMQ and MongoDB manually
```bash
cd src/scripts
docker-compose up mongo rabbitmq
```
Alternatively, build and run using docker
```bash
cd scr/containers/mongo
docker build -t codefarm/mongo:0.0.0 .
docker run codefarm/mongo:0.0.0
```
```bash
cd scr/containers/rabbitmq
docker build -t codefarm/rabbitmq:0.0.0 .
docker run codefarm/rabbitmq:0.0.0
```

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
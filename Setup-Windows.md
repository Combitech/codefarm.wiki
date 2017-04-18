***Note! work-in-progress...***

## Setup required environment ##
1. Install [git](https://git-scm.com/download/win). Choose option 2 for line endings (`core.autocrlf="input"`). Settings are stored in `c:\ProgramData\Git\config`
2. Clone repo (from cygwin bash terminal with admin rights)
`git clone -c core.symlinks=true https;//github.com/Combitech/codefarm`
3. Download and install [docker](http://www.docker.com). Make sure Docker is set to "Linux" container mode.
4. OpenSSH to generate keys for JWT signing. _(TODO: Find other tool than cygwin OpenSSH to do this)_

## Use docker-compose ##
### Start *mongo* and *rabbitmq* ###
`docker-compose up mongo rabbitmq`

### Build CodeFarm service shared images ###
#### Bundle *libs* before building *AppNodeBase* ####
```bash
cd src/containers/AppNodeBase
../../bs/bundle_deps.sh
```
#### Build *NodeBase* and *AppNodeBase* ####
```bash
cd src/scripts
docker-compose build nodebase appnodebase
```

### Start *mgmt* ###
#### Generate keys for JWT signing ####
```bash
cd src/scripts
mkdir jwtKeys
ssh-keygen -t rsa -b 4096 -f jwtKeys/id_rsa
# Convert public key to PEM format
openssl rsa -in jwtKeys/id_rsa -pubout -outform PEM -out jwtKeys/id_rsa.pem.pub
```
#### Build, create and start ####
`docker-compose up mgmt`

#### Create CodeFarm configuration ####
1. Edit `src/scripts/config_docker.json`
2. Give configuration to *mgmt*
```bash
cd src/scripts
npm install # Install dependencies if not done before
npm run create-config -- --config ./config_docker.json
```

## Use docker ##
### Start docker containers required by all services ###
1. Build and run *mongo*
```bash
cd src/containers/mongo
docker build -t mongo .
docker run --name mongo1 -p 27017:27017 -d mongo
```
2. Build and run *rabbitmq*
```bash
cd src/containers/rabbitmq
docker build -t rabbitmq .
docker run --name rabbitmq1 --network host -d rabbitmq
```

Note that containers can be restarted if exited using `docker restart NAME`

### Build docker images required by all services ###
6. Build *nodebase* and *appnodebase*
```bash
cd src/containers/NodeBase
docker build -t "codefarm/nodebase:0.0.0" .
cd ../AppNodeBase
../../bs/bundle_deps.sh
docker build -t "codefarm/appnodebase:0.0.0" .
```

### Build and start service Mgmt in docker container ###
1. Build
```bash
cd src/app/Mgmt
docker build -t "codefarm/mgmt:0.0.0" .
```
2. Generate SSH keys for JWT tokens
```bash
mkdir keys
# Generate keys (set no passphrase)
ssh-keygen -t rsa -b 4096 -f keys/jwtRS256.key
# Convert public key to PEM format
openssl rsa -in keys/jwtRS256.key -pubout -outform PEM -out keys/jwtRS256.key.pub
```
3. Start container using keys
```bash
docker run --name mgmt1 --network host -v $PWD/keys/jwtRS256.key:/home/farmer/.ssh/id_rsa -v $PWD/keys/jwtRS256.key.pub:/home/farmer/.ssh/id_rsa.pem.pub -d "codefarm/mgmt:0.0.0"
```

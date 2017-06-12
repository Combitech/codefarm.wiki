# Prerequisites #
## Linux ##
1. git
2. docker
3. docker-compose
4. OpenSSH to generate keys (eg. JWT signing)
5. nodejs 7.6 or later (to run setup-scripts) _(TODO: Run setup-scripts within Docker)_
## Windows ##
1. Install [git](https://git-scm.com/download/win). Choose option 2 for line endings (`core.autocrlf="input"`). Settings are stored in `c:\ProgramData\Git\config`
2. Clone repo (from cygwin bash terminal with admin rights)
`git clone -c core.symlinks=true https;//github.com/Combitech/codefarm`
3. Download and install [docker](http://www.docker.com). Make sure Docker is set to "Linux" container mode and that the drive where the CodeFarm repo is cloned is "Shared" in the Docker Shared Drives settings.
4. OpenSSH to generate keys (eg. JWT signing) _(TODO: Find other tool than cygwin OpenSSH to do this)_
6. nodejs 7.6 or later (to run setup-scripts) _(TODO: Run setup-scripts within Docker)_

# Build and start docker containers #
Docker-compose is used in instructions below. The CodeFarm docker-compose configuration-file `docker-compose.yml` is stored in `src/scripts`. It is assumed that all `docker-compose` commands below is run in that directory.

If behind proxy and network access is needed during build of docker image, run docker-compose build with build-args:

`docker-compose build --build-arg http_proxy=$HTTP_PROXY --build-arg https_proxy=$HTTPS_PROXY <SERVICE>`

## Start *mongo* and *rabbitmq* ##
`docker-compose up -d mongo rabbitmq`

## Build CodeFarm service shared images ##
### Bundle *libs* before building *AppNodeBase* ###
```bash
cd src/containers/AppNodeBase
../../bs/bundle_deps.sh
```

### Build *NodeBase* and *AppNodeBase* ###
```bash
cd src/scripts
docker-compose build nodebase appnodebase
```

## Start *mgmt* ##
### Generate keys for JWT signing ###
```bash
cd src/scripts
mkdir jwtKeys
ssh-keygen -t rsa -b 4096 -f jwtKeys/id_rsa
# Convert public key to PEM format
openssl rsa -in jwtKeys/id_rsa -pubout -outform PEM -out jwtKeys/id_rsa.pem.pub
```
### Build, create and start ###
`docker-compose up -d mgmt`
#### Possible issues
If mgmt fails to read keys in jwtKeys due to permission problems, change ownership of files in host filesystem to the same UID as the farmer user within the docker container.
Example command: `sudo chown -R 999:999 src/scripts/jwtKeys`

_(TODO: Find a better solution for this, perhaps keys shall be put in a data-volume)_

### Create CodeFarm configuration ###
1. Edit `src/scripts/config.json`
2. Give configuration to *mgmt*
```bash
cd src/scripts
npm install # Install dependencies if not done before
npm run create-config -- --config ./config.json
```

## Start *userrepo* ##
`docker-compose up -d userrepo`

### Create default backend ###
```bash
npm run create-userrepo-backend -- --id cf_internal --type dummy
```

### Create default users and policies ###
#### Guest user used by UI ####
```bash
# 1. Create guest policy
npm run create-policy -- --id guest --description "Guest user access" --template guest

# 2. Create guest user
npm run create-user -- --id guest --name Guest --password guestguest --policy guest --backend cf_internal --no_key
```

#### Admin user ####
```bash
# 1. Create guest policy
npm run create-policy -- --id super --description "Super user access" --template super

# 2. Create admin user
npm run create-user -- --id admin --name Admin --password SECRET_PASSWORD --policy super --backend cf_internal --no_key
```

## Start *ui* ##
`docker-compose up -d ui`

## Start CodeFarm support services ##
`docker-compose up -d baselinegen flowctrl metadata dataresolve stat`

## Start *coderepo* ##
`docker-compose up -d coderepo`
### Create gerrit backend ###
1. Navigate browser to CodeFarm UI
2. Login as user with admin rights
3. Navigate to "top-right-menu"->Management->Code Repository Backends
4. Click CREATE
5. Enter backend info:
- Name
- Gerrit URI of format `ssh://USER@gerrithost:port`. Note that coderepo docker container must be configured to be able to access gerrithost.
- Path to private key associated with uploaded public key for USER.
  - Store keys in `src/scripts/codeKeys` which is mounted as `/home/farmer/codeKeys` in docker container. (Keys can be generated with `ssh-keygen -b 4096 -f id_rsa`)
6. Click CREATE

## Start *logrepo* ##
`docker-compose up -d logrepo`

Note that `docker-compose.yml` specifies docker data-volume *logvolume* mounted at `/home/farmer/data`.

### Create backend ###
#### Filesystem backend example ####
1. Navigate browser to CodeFarm UI
2. Login as user with admin rights
3. Navigate to "top-right-menu"->Management->Log Repository Backends
4. Click CREATE
5. Enter backend info:
- Name: "fs"
- Backend type: "Filesystem"
- Path to store repositories: "/home/farmer/data" (data-volume *logvolume*)
6. Click CREATE

### Create Default log repository ###
1. Navigate browser to CodeFarm UI
2. Login as user with admin rights
3. Navigate to "top-right-menu"->Administration->Log Repositories
4. Click CREATE
5. Enter repository info:
- Name: "Default" *(Note that the repository named Default is used when logs are stored with no repository specified)*
- Backend type
6. Click CREATE

## Start *artifactrepo* ##
`docker-compose up -d artifactrepo`

Note that `docker-compose.yml` specifies docker data-volume *artifactvolume* mounted at `/home/farmer/data`.

### Create backend ###
#### Filesystem backend example ####
1. Navigate browser to CodeFarm UI
2. Login as user with admin rights
3. Navigate to "top-right-menu"->Management->Artifact Repository Backends
4. Click CREATE
5. Enter backend info:
- Name
- Backend type: "Filesystem"
- Path to store repositories: "/home/farmer/data" (data-volume *artifactvolume*)
6. Click CREATE

## Start *exec* ##
`docker-compose up -d exec`

### Create backend ###
#### Direct SSH backend example ####
1. Navigate browser to CodeFarm UI
2. Login as user with admin rights
3. Navigate to "top-right-menu"->Management->Execution Backends
4. Click CREATE
5. Enter backend info:
- Name
- Backend type: "Direct"
- Path to private key associated with uploaded public key for USER. Store keys in `src/scripts/execKeys` which is mounted as `/home/farmer/execKeys` in docker container. (Keys can be generated with `ssh-keygen -b 4096 -f id_rsa`)
- Username to login as
6. Click CREATE

### Create slave ###
#### SSH slave example ####
1. Navigate browser to CodeFarm UI
2. Login as user with admin rights
3. Navigate to "top-right-menu"->Administration->Slaves
4. Click CREATE
5. Enter slave info:
- Name
- Backend (select backend created above)
- URI of format `ssh://hostname:port/path_to_slave_workspaces`. 
  - Note: If exec demo slave below is used, use URI `ssh://farmer@execslave:22/home/farmer/data`
  - Note: Local windows machine is accessible through IP address specified in Docker Settings->Network "Subnet Address". To debug connection run `docker-compose exec exec bash` and do `ssh USER@hostname_ip` until you find correct IP address.
  - Note: If slave is a windows machine, path_to_slave_workspace needs to be of format `c:\this\is\a\path`.
6. Click CREATE

### Start demo slave in docker container ###
1. Copy public and private keys configured for exec slave to `src/containers/ExecSlave/id_rsa` and `src/containers/ExecSlave/id_rsa.pub`.
2. `docker-compose up -d execslave`
3. Use slave URI `ssh://farmer@execslave:22/home/farmer/data` in slave configuration.

### Scaling number of slaves ###
If *execslave* is started via docker, docker-compose can scale the number of containers running *execslave*.

For example in order to run 4 instances of *execslave*, run command `docker-compose scale execslave=4`.

Since *execslave* is added as a link in docker-compose configuration for *exec*, the *execslave* instances is accessible as `execslave_N` where N is 1,2,3,4 from within the *exec* container. This means that the slave URIs shall be set to `ssh://farmer@execslave_N:22/home/farmer/data`.

To view container links, execute: `docker inspect --format '{{join .NetworkSettings.Networks.scripts_default.Links "\n"}}' scripts_exec_1`

# Misc debugging #
## Start mongo client accessing mongo container DB ##
```docker-compose exec mongo mongo```
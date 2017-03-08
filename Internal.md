# Codefarm setup

## Notes
* `mongo` is aliased to the docker mongo instance port

## Deployment
* mongo -> docker run
* rabbitmq -> local
* components -> pm2 (run in rel mode)

## Scripts
* All steps assume you are logged in as farmer
* Script should be revision controlled in ~/config repo and symlinked out
* Scripts should have -e flag set

### Updating master and restarting all components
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
# Wow
## Git command line pull requests
### Install go runtime
```bash
sudo apt install golang-go
```
### Install [hub](https://hub.github.com/)
```bash
git clone https://github.com/github/hub.git && cd hub
script/build -o <somewhere in PATH>/hub
```
### Set alias for git (optional)
```bash
alias git=hub
```
### Perform pull request
```bash
<commit to local branch>
git push origin <branch>
hub pull-request #Will ask for username/password only first time, will store a oauth token in ~/.config/hub
```
## Building and testing locally
### Build locally in dev mode
```bash
ci/cf-build.sh dev
```
This will build both libs and components in dev mode
### Test locally
```bash
ci/cf-test.sh dev
```
This will run tests on all applicable libs and components
## Review
The tag `review:approved:0` (and no `review:rejected:0`) is required for CG to start.
### Approve/Reject
Is currently done from within GitHub
### Skip Review
To bypass this add `SKIP_REVIEW` to the HEAD commit on the branch. You can also amend it but will need to force push the branch if amended.

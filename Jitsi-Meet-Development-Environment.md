## Prerequisites
- NPM
- NodeJS

## Installation
### Step 1 - Clone the repo
```
git clone git@github.com:jitsi/jitsi-meet.git
```
### Step 2 - Install dependecies
```
cd jitsi-meet
npm install
```
### Step 3 - Fix security issues
```
npm audit fix
```
### Step 4 - Build Jitsi
```
make
```
## Execute server
```
make dev
```
The server will run at localhost:8080.
To run your own backend server follow the quick-install guide from their repo and execute 
```
export WEBPACK_DEV_SERVER_PROXY_TARGET=https://your-example-server.com
```
to change the backend URL. To switch back to their deployed backend, put this line at the end of ~/.bashrc file:
```
export WEBPACK_DEV_SERVER_PROXY_TARGET=https://beta.meet.jit.si
```

## References
- Jitsi Meet -> https://github.com/jitsi/jitsi-meet
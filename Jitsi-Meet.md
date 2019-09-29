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
The server will run at localhost:8080

## References
- Jitsi Meet -> https://github.com/jitsi/jitsi-meet
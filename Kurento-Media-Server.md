## Prerequisites
- Ubuntu 16.04
- [Docker](https://github.com/introlab/rendezvous/wiki/Docker)

## Installation
### Step 1 - Setup the Kurento Media Server in a Docker Container
Start kurento media server. It will map port 8888 to the docker container for client exposure :
```
docker run -d --name kms -p 8888:8888 kurento/kurento-media-server:latest
```

Check that kurento media server is ready and listening : 
```
curl -i -N \
    -H "Connection: Upgrade" \
    -H "Upgrade: websocket" \
    -H "Host: 127.0.0.1:8888" \
    -H "Origin: 127.0.0.1" \
    http://127.0.0.1:8888/kurento
```

Output should be something like :
```
HTTP/1.1 500 Internal Server Error
Server: WebSocket++/0.7.0
```

### Step 2 - Start Kurento Media Server
Start kurento media server container :
```
docker start kms
```

The server will take some time to be up and running. You can check it's status with :
```
docker ps -a
```

Output should be something like :
```
CONTAINER ID        IMAGE                                 COMMAND             CREATED             STATUS                      PORTS                    NAMES
a0f0e381e4a1        kurento/kurento-media-server:latest   "/entrypoint.sh"    20 hours ago        Up 4 minutes (healthy)      0.0.0.0:8888->8888/tcp   kms
```

## References
- Kurento media server -> https://hub.docker.com/r/kurento/kurento-media-server
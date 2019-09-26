## Prerequisites
- Ubuntu 16.04

## Docker

### Step 1 - Installing Docker
Add the GPG key for the official Docker repository :
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Add Docker repository to APT sources :
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

Update the package database :
```
sudo apt-get update
```

Make sure you are about to install from the Docker repo :
```
apt-cache policy docker-ce
```

Output should be something like :
```
docker-ce:
  Installed: 5:19.03.2~3-0~ubuntu-xenial
  Candidate: 5:19.03.2~3-0~ubuntu-xenial
  Version table:
 *** 5:19.03.2~3-0~ubuntu-xenial 500
        500 https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
                                     ...
```

Install Docker :
```
sudo apt-get install -y docker-ce
```

Docker should now be installed, the deamon started, and the process enabled to start on boot.
Check that it's runnig :
```
sudo systemctl status docker
```

Output should be something like :
```
● docker.service - Docker Application Container Engine
   Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2019-09-26 05:04:17 EDT; 4h 19min ago
     Docs: https://docs.docker.com
 Main PID: 1927 (dockerd)
    Tasks: 18
   Memory: 90.4M
      CPU: 1.137s
   CGroup: /system.slice/docker.service
           └─1927 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

### Step 2 - Executing Docker Command Without Sudo
Add your username to the docker group :
```
sudo usermod -aG docker ${USER}
```

Apply the new group membership :
```
su - ${USER}
```

Confirm that your user is now added to the docker group :
```
id -nG
```

Output should be something like :
```
joe sudo docker
```

### Step 3 - Run Docker Hello World (Optional)
The a docker hello world :
```
docker run hello-world
```

Output should be something like :
```
...
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

## Kurento Media Server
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
- Docker on Ubuntu 16.04 -> https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04
- Kurento media server -> https://hub.docker.com/r/kurento/kurento-media-server
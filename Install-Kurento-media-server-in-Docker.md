## Prerequisites
- Ubuntu 16.04

## Docker

### Step 1 Installing Docker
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

## References
- Docker on Ubuntu 16.04 -> https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04
- Kurento media server -> https://hub.docker.com/r/kurento/kurento-media-server
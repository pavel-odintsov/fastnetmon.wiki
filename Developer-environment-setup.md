# Intro 
To setup FastNetMon Community developer environment with all required dependencies you can use this guide

# Implementation 

We provide [Docker](https://github.com/pavel-odintsov/fastnetmon/pkgs/container/fastnetmon-community-developer-24-04) images based on Ubuntu 24.04 which include all latest dependencies required to compile FastNetMon Community. We update it automatically via CI/CI Pipeline on CircleCI.
 
# Setup

First of all pull image:
```
sudo docker pull ghcr.io/pavel-odintsov/fastnetmon-community-developer-24-04:latest
```

Run container:
```
sudo docker run -d --privileged --cap-add SYS_ADMIN -v /home/pavel/:/home/pavel --restart=always --name fastnetmon_community_developer ghcr.io/pavel-odintsov/fastnetmon-community-developer-24-04:latest  tail -f
```

Login into container:
```
sudo docker exec -it fastnetmon_community_developer bash 
```

Create Bash alias to setup container in ~/.bashrc:
```
alias dev_comm='sudo docker start linux_systemd_container_prod; sudo docker exec -it fastnetmon_community_developer bash'
```

Restart Bash window sand run it:
```
dev_comm
```

Example look: 
![Screenshot from 2024-07-10 19-56-51](https://github.com/pavel-odintsov/fastnetmon/assets/2744166/3166d58e-99d7-44da-956e-58bf23135250)





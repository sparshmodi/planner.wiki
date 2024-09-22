# Commands to run on ubuntu VM
***

#### Run these commands before installing any of the below
```
sudo -s
apt update
```

### Docker
```
apt install docker.io -y
systemctl enable docker
systemctl start docker
docker --version
```

### Git
```
apt install git -y
git --version
```

### Docker Compose
```
apt install docker-compose
docker-compose --version
```
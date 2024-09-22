# Commands to install docker and git on ubuntu VM
***

#### Run these commands before installing any of the above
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
***This Document describes docker installation in a step by step guide. The guide has been divided into three parts
1. Docker installation
2. Docker post installation steps on linux
3. nvidia-docker2 installation***
Please follow the instructions provided in the guide. 


# Docker Installation steps #

Update the apt package index and install packages to allow apt to use a repository over HTTPS:


```
#!shell

sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```

Add Docker’s official GPG key:



```
#!shell

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Verify that you now have the key with the fingerprint 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88, by searching for the last 8 characters of the fingerprint.



```
#!shell

$ sudo apt-key fingerprint 0EBFCD88

pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
sub   rsa4096 2017-02-22 [S] 
```

Use the following command to set up the stable repository. 



```
#!shell

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

Update the apt package index, and install the latest version of Docker Engine and containerd



```
#!shell

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Verify that Docker Engine is installed correctly by running the hello-world image.



```
#!shell

sudo docker run hello-world
```

# Post-installation steps for linux docker #

This section contains optional procedures for configuring Linux hosts to work better with Docker. This procedure would require restart of the machine after finishing the steps. Users will be able to run docker without sudo permissions after these steps.

Create the docker group.



```
#!shell

sudo groupadd docker
```

Add your user to the docker group.

```
#!shell
sudo usermod -aG docker $USER
```
Log out and log back in so that your group membership is re-evaluated.

Run the following command to activate the changes to groups

```
#!shell
newgrp docker
``` 
Verify that you can run docker commands without sudo

```
#!shell
docker run hello-world
```
If you initially ran Docker CLI commands using sudo before adding your user to the docker group, you may see the following error, which indicates that your ~/.docker/ directory was created with incorrect permissions due to the sudo commands.


*WARNING: Error loading config file: /home/user/.docker/config.json -
stat /home/user/.docker/config.json: permission denied
To fix this problem, either remove the ~/.docker/ directory (it is recreated automatically, but any custom settings are lost), or change its ownership and permissions using the following commands:*

```
#!shell
sudo chown "$USER":"$USER" /home/"$USER"/.docker -R
sudo chmod g+rwx "$HOME/.docker" -R
```
 Make docker start on boot


```
#!shell
sudo systemctl enable docker
```
# Nvidia Container toolkit installation # 

Setup the stable repository and the GPG key:

```
#!shell
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
```
Install the nvidia-docker2 package (and dependencies) after updating the package listing:

```
#!shell
sudo apt-get update
sudo apt-get install -y nvidia-docker2
```
Restart the Docker daemon to complete the installation after setting the default runtime:

```
#!shell
sudo systemctl restart docker
```
At this point, a working setup can be tested by running a base CUDA container:

```
#!shell
sudo docker run --rm --gpus all nvidia/cuda:11.0-base nvidia-smi
```
Above command should show the nvidia-smi output which displays gpu information

## Related articles ##
[Docker installation](https://docs.docker.com/engine/install/ubuntu/)

[Post installation](https://docs.docker.com/engine/install/linux-postinstall/)

[Nvidia container toolkit setup](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker)
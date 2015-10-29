# Introduction to Docker Development Framework 
[Docker](https://www.docker.com/) Docker offers the possibility to create an identical development framework for all developers. [boot2docker](http://boot2docker.io/) suite is used to launch docker in Windows and MacOS X environments.

So far, a separate boot2docker application becomes out-of-date, and it shall be invoked through the docker-machine included into the [Docker toolbox](https://www.docker.com/toolbox). Moreover, in MacOS the docker-toolbox includes docker-compose, i.e. there is no need to install it through boot2docker.

Each WRIO application that has a backend is started in a separate Docker container, and has its own Dockerfile. [Docker Compose](https://docs.docker.com/compose/) is used to ensure coordination, launch and compilation of docker containers; its configuration file is docker-compose.yml.

In order to start docker a 64-bit OS is required, and the central processor must support hardware virtualization.

# Development Framework Setup

Let’s assume that development is takes place in Windows environment with the help of boot2docker. Setup for MacOS and linux will have no significant differences. Development framework setup instructions:
Clone WRIO-local-dev repository into the working directory of your user (to ensure boot2docker access to files)
```
git clone --recursive https://github.com/webRunes/WRIO-local-dev.git
```
The remaining submodules with WRIO application will be cloned as well. Later you’ll be able to change git remote in these repositories to your forks of WRIO applications to introduce changes into the code.

Run the virtual docker machine using the command
```
boot2docker up
```

To find out the IP address of your virtual machine use the following command:
```
boot2docker ip
```
Next we'll create DNS entries on our local machine. For example,  boot2docker ip shall be 192.168.59.103. Save this IP in the hosts file (C:\Windows\System32\drivers\etc\hosts):
```
192.168.59.103 wrioos.local
192.168.59.103 dev.wrioos.local
192.168.59.103 webgold.wrioos.local
192.168.59.103 titter.wrioos.local
192.168.59.103 login.wrioos.local
192.168.59.103 chess.wrioos.local
192.168.59.103 storage.wrioos.local
```
Wrioos.local is our test domain for local tests.

In every folder listed below copy config.json; pay attention that for local development the workdomain field in the configuration file shall be "workdomain": ".wrioos.local"

```
Titter-WRIO-App
Login-WRIO-App
webGold-WRIO-App
Storage-WRIO-App
Chess-WRIO-Game
```

# Development Framework Initial Start-up

1 Run the virtual docker machine using command 
```
boot2docker up
```

2 Switch to the command string of boot2docker virtual machine using command 
```
boot2docker ssh
```
3 Install docker-compose (required by each boot2docker reboot)
```
tce-load -wi python && curl https://bootstrap.pypa.io/get-pip.py | sudo python - && sudo pip install -U docker-compose
```

4 Enter WRIO-local-dev folder
```
cd /c/Users/имя_пользователя/WRIO-local-dev/
```

5 Run the image build
```
docker-compose build
```
The first image build may take some time depending on the Internet connection speed and your computer. Afterwards, only amended files will be re-built. If package.json files of WRIO application are changed, it will be required to run the build anew to install changed packages.

6 After the build is successfully completed, run the image using command
```
docker-compose up
```
All services specified in docker-compose.yml file will be started; log files of all services will be available from the terminal screen. Later, in order to speed-up the process, services not required at the moment may be disabled through docker-compose.yml by commenting out the corresponding strings.

When starting applications through docker-compose, folders inside WRIO-local-dev are mounted in docker images, so that when js files are changed, the re-build of the project will not be required. Besides, docker images track changes in files and try to reload backend if files within the project are changed.

Service operation can be checked at [http://wrioos.local](http://wrioos.local)

# Various Useful Commands Used in Docker

In order to do without launching all of the containers,  but run a console within a container, one can use the following command:
```
docker-compose run webgold /bin/bash
```
The command will rung webgold container with bash shell, which is convenient for the debugging and functional check of the container.

To run one application without all the other, e.g. apache
```
docker-compose run --service-ports apache
```

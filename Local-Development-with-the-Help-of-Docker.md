# Introduction to Docker Development Framework 
[Docker](https://www.docker.com/) Docker offers the possibility to create an identical development framework for all developers. [Docker Toolbox](https://www.docker.com/docker-toolbox) suite is used to launch docker in Windows and MacOS X environments.


Each WRIO application that has a backend is started in a separate Docker container, and has its own Dockerfile. [Docker Compose](https://docs.docker.com/compose/) is used to ensure coordination, launch and compilation of docker containers; its configuration file is docker-compose.yml.

In order to start docker a 64-bit OS is required, and the central processor must support hardware virtualization.

# Development Framework Setup

Let’s assume that development is takes place in Windows environment with the help of docker toolbox. Setup for MacOS and linux will have no significant differences. 

Install docker toolbox. Then you need to create docker virtual machine using "Docker Quick Start Terminal" icon in windows. Once docker machine created you can begin environment setup.

NOTE: make sure your username under windows have no unicode characters, also if docker machine not created, open VirtualBox delete existing machine, then run "Docker Quick Start Terminal" again with Admin rights.

Development framework setup instructions:
Clone WRIO-local-dev repository into the working directory of your user (to ensure boot2docker access to files)
```
git clone https://github.com/webRunes/WRIO-local-dev.git
cd WRIO-local-dev

rmdir Core-WRIO-App/
rmdir Login-WRIO-App/
rmdir Plus-WRIO-App/
rmdir Default-WRIO-Theme/
rmdir Storage-WRIO-App/
rmdir Pinger-WRIO-App/
rmdir WRIO-InternetOS/
rmdir webGold-WRIO-App/
# replace webRunes with your github fork name, if you intended to work on this project
git clone https://github.com/webRunes/Core-WRIO-App
git clone https://github.com/webRunes/Login-WRIO-App
git clone https://github.com/webRunes/Plus-WRIO-App
git clone https://github.com/webRunes/Default-WRIO-Theme
git clone https://github.com/webRunes/Storage-WRIO-App
git clone https://github.com/webRunes/Pinger-WRIO-App
git clone https://github.com/webRunes/WRIO-InternetOS
git clone https://github.com/webRunes/webGold-WRIO-App
```
The remaining submodules with WRIO application will be cloned as well. Later you’ll be able to change git remote in these repositories to your forks of WRIO applications to introduce changes into the code.

Then update each submodule with

```
git pull origin master
```

to enusre you're using latest version.

Run the virtual docker machine using the command (you don't need docker-machine if running docker on bare linux)
```
docker-machine start default
```
Next we'll create DNS entries on our local machine. Find your docker IP and use it instead of primer below. E.g.  boot2docker ip: 192.168.59.103. Save this IP in the hosts file (C:\Windows\System32\drivers\etc\hosts):
```
192.168.59.103 wrioos.local
192.168.59.103 core.wrioos.local
192.168.59.103 dev.wrioos.local
192.168.59.103 webgold.wrioos.local
192.168.59.103 pinger.wrioos.local
192.168.59.103 login.wrioos.local
192.168.59.103 chess.wrioos.local
192.168.59.103 storage.wrioos.local
```
Wrioos.local is our test domain for local tests.

In every folder listed below copy config.json; pay attention that for local development the workdomain field in the configuration file shall be "workdomain": ".wrioos.local"

```
Pinger-WRIO-App
Login-WRIO-App
webGold-WRIO-App
Storage-WRIO-App
Chess-WRIO-Game
```

To build docker images use
```
docker-compose build
```
The first image build may take some time depending on the Internet connection speed and your computer. Afterwards, only amended files will be re-built. If package.json files of WRIO application are changed, it will be required to run the build anew to install changed packages.

After the build is successfully completed, run the image using command
```
docker-compose up
```
or for windows (docker-toolbox). Make sure you're in WRIO-local-dev directory (C:\Users\Your_name\WRIO-local-dev)

```
export COMPOSE_CONVERT_WINDOWS_PATHS=0 && docker-compose up
```
for windows see https://forums.docker.com/t/docker-compose-volume-mounts-dont-work-with-docker-toolbox-running-on-windows/26211/2 
Example: https://gist.github.com/michbil/32a40fa21892d90a848f1c6a6af2e9dc 

or a copy is here 

https://github.com/webRunes/WRIO-InternetOS/wiki/docker-compose.yml

**Important:** To overcome limitations of virtual box map project folder to /wrio folder inside vm

All services specified in docker-compose.yml file will be started; log files of all services will be available from the terminal screen. Later, in order to speed up the process, services not required at the moment may be disabled through docker-compose.yml by commenting out the corresponding strings.

When starting applications through docker-compose, folders inside WRIO-local-dev are mounted in docker images so that when js files are changed, the re-build of the project will not be required. Besides, docker images track changes in files and try to reload backend if files within the project are changed.

Service operation can be checked at [http://wrioos.local](http://wrioos.local)

# Various Useful Commands Used in Docker

In order to do without launching all of the containers,  but run a console within a container, one can use the following command:
```
docker-compose run webgold /bin/bash
```
The command will run webgold container with bash shell, which is convenient for the debugging and functional check of the container.

To run one application without all the other, e.g. apache
```
docker-compose run --service-ports apache
```

# Debugging javascript code
For debugging purposes, to allow unminified script loading, execute  ```window.localStorage.setItem('debugJS',true);```  in browser console to allow unminifed code debugging for current domain
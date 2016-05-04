# Using docker in production

Sample docker deployment on the server can be found [https://github.com/michbil/Wrio-Docker-Production](https://github.com/michbil/Wrio-Docker-Production)

Benefits: faster deploy, automated builds by docker hub, don't need to compile application on server. Faster deploy time.

Warning, still experimental
How to start
clone repository create configs directory with subfolders(login-wrio-app, titter-wrio-app,

place configs in configs directory ./configs/login-wrio-app/config.json etc.

```
docker-compose build
docker-compose up
```


TODO make travis hook to initiate docker-hub build

TODO: investigate using https://github.com/CenturyLinkLabs/watchtower for restarting containers

TODO: В принципе нам надо убрать OpsWorks, он совсем не согласуется с архитектурой docker. 
При успешном билде Travis нам надо запускать билд на Docker hub. 
Основная задача это заставить инстанс автоматически запускать свежие образы сделанные dockerhub.

The task is to create automated deployment using docker on the server.
Docker image builds are made by the docker hub, sample docker hub is https://hub.docker.com/u/michbil/

Deployment workflow:

1. Commit is pushed to the production branch of the repository.

2. Docker hub triggers image build accoring to the dockerfile

3. Once build is finished docker hub triggers webhook on our server, and triggers image pull and respective service restart.

Link on webhook workflow: [Using webhooks and workflow](http://nathanleclaire.com/blog/2014/08/17/automagical-deploys-from-docker-hub/)

Server runs docker-compose https://github.com/michbil/Wrio-Docker-Production 
Webhooks are triggered on server by https://github.com/cpuguy83/dockerhub-webhook-listener

Webhook for titter shoud do approx this to pull latest image from the hub and restart service
```
docker pull michbil/titter-wrio-app
docker-compose up --no-deps -d titter
```
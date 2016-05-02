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
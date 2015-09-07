# To get the project frontend up and running on localhost, do :

```
git clone --recursive https://github.com/webRunes/WRIO-local-dev.git
cd WRIO-local-dev
npm i
```
[http://localhost:3000/](http://localhost:3000/)

После этого надо проверить все папки с которыми будете работать, если папка пуста, выполнить git clone.
А также в каждой папке выполнить
```
npm i 
```
Предварительно удалив директорию node_module

После этого из локальной папки стартовать
```
npm start
```


# To run complete project backend+frontend on your computer inside a Docker container:
Install [boot2docker](http://boot2docker.io/) if you are running Windows or Mac OS X, or docker if you are running Linux.

```
git clone --recursive https://github.com/webRunes/WRIO-local-dev.git
cd WRIO-local-dev
npm install
npm run dockerbuild && npm run dockerrun
```

You can run development server on your machine using boot2docker on Windows and Mac OS X. Services will be available at test domain http://wrioos.local,
to setup this domain you need to add record to your /etc/host file.

First get ip of boot2docker instance

```
boot2docker ip
```

For example our boot2docker ip is 192.168.59.103 . Place this ip in hosts file:

```
192.168.59.103 wrioos.local
192.168.59.103 titter.wrioos.local
192.168.59.103 login.wrioos.local
192.168.59.103 chess.wrioos.local
192.168.59.103 storage.wrioos.local
```

Then you need to extract your keys.zip file to keys subdirectory in this folder. Keys will contain config.json for each application.
Keys must be located in following manner:
```
\KEYS
│
├───chess
│       config.json
│
├───core
│       config.json
│
├───login
│       config.json
│
├───storage
│       config.json
│
└───titter
        config.json
```

To build docker image
```
docker build -t wrio_local_dev .

or

npm run dockerbuild
```

To run container use
```
docker run -p 5000-5005:5000-5005 -p 80:80 -t -i wrio_local_dev

or

npm run dockerrun
```

Your services now will be accessible at http://wrioos.local http://titter.wrioos.local, http://titter.wrioos.local etc...

## JSX widget testing

(Applies to Titter and Login applications)

To test jsx widget right in your nodejs app, start application from command line with switch 

> node server.js --testjsx=true

Now you can enter in your browser [http://localhost:500x/test.html](http://localhost:500x/test.html) and will see widget contents, where 500x is your application port.
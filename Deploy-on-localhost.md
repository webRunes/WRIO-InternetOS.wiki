# To get the project frontend up and running on localhost, do :

```
git clone --recursive https://github.com/webRunes/WRIO-local-dev.git
cd WRIO-local-dev
```
You have to delete all catalogs and fork them again, git clone in WRIO-local-dev.

Then you have to run in all catalogs next code: 
```
npm install -g gulp
npm i 
```
После этого из WRIO-local-dev:
```
gulp
```

[http://localhost:3000/](http://localhost:3000/)



# To run complete project backend+frontend on your computer inside a Docker container:

[Local development using docker](https://github.com/webRunes/WRIO-InternetOS/wiki/Local-Development-with-the-Help-of-Docker)
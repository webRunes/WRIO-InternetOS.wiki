# To get the project frontend up and running on localhost, do :

```
git clone --recursive https://github.com/webRunes/WRIO-local-dev.git
cd WRIO-local-dev
```
You have to delete all catalogs and fork them again, git clone in WRIO-local-dev.

Then you have to run in all catalogs next code: 
```
npm install -g gulp
npm install -g webpack webpack-dev-server
```
После этого из WRIO-local-dev:
```
cd WRIO-InternetOS
npm install 
webpack-dev-server
```

Next time you can start development just by starting ```webpack-dev-server```

The command starts the webpack development server where static files are hosted, and that dynamically compiles modified applications. Webpack speeds up the development process through recompiling changed project files only, and automatic reload of the page after the recompilation.

[http://localhost:3000/](http://localhost:3000/)



# To run complete project backend+frontend on your computer inside a Docker container:

[Local development using docker](https://github.com/webRunes/WRIO-InternetOS/wiki/Local-Development-with-the-Help-of-Docker)
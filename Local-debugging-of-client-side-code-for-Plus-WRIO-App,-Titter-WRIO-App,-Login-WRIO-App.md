# WARING: (deprecated) 

start.js auto restart:
```
cd WRIO-InternetOS
npm install
npm run watch
```

"plus" contains code of the left tabmenu ([Plus-WRIO-App](https://github.com/webRunes/Plus-WRIO-App)). For "plus" debugging you need:
* ```git clone https://github.com/webRunes/Plus-WRIO-App```
* create simlink for this code using npm

simlink creation using npm:
```
cd Plus-WRIO-App
npm link
cd ../WRIO-InternetOS
npm link plus
```

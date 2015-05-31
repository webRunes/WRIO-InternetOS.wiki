# To get the project up and running on localhost, do :

```
git clone --recursive https://github.com/spirinvladimir/WRIO-dev.git
cd WRIO-dev
npm i
npm start
```
[http://localhost:3000/](http://localhost:3000/)

## JSX widget testing

(Applies to Titter and Login applications)

To test jsx widget right in your nodejs app, start application from command line with switch 

> node server.js --testjsx=true

Now you can enter in your browser [http://localhost:500x/test.html](http://localhost:500x/test.html) and will see widget contents, where 500x is your application port.
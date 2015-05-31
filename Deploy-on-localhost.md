# To get the project up and running on localhost, do :

1. We need to have wamp or xampp server on our machine.
2. First download "Wrio-internetOs" repository and all related to Wrio repository.
3. Then put that folder in root of wamp or xampp.
4. Then set the all js,css path according to repository folder.
5. And put the WRIO.js in htm or html file for load page.
5. Then start the wamp server on our machine.and open the your project on localhost.

## JSX widget testing

(Applies to Titter and Login applications)

To test jsx widget right in your nodejs app, start application from command line with switch 

> node server.js --testjsx=true

Now you can enter in your browser [http://localhost:500x/test.html](http://localhost:500x/test.html) and will see widget contents, where 500x is your application port.
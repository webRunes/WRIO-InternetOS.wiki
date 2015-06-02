Следующии репозитории можно использовать как пакеты npm:
* https://github.com/webRunes/Titter-WRIO-App.git
* https://github.com/webRunes/Plus-WRIO-App.git
* https://github.com/webRunes/Login-WRIO-App.git

Примеры использования:
* ```npm install webRunes/Titter-WRIO-App```
* добавить в package.json в секции devDependencies or dependencies
  ```"titter-wrio-app": "git+https://git@github.com/webRunes/Titter-WRIO-App.git",``` 

Особые моменты:
* Пакет titter-wrio-app имеет в зависимостях canvas. Для canvas при сборке на Travis-CI нужно
предустановить sudo apt-get install libgif-dev что делается Travis-ом. При использовании titter-wrio-app через package.json пакет canvas не нужен, поэтому он добавлен в devDependencies.
* нужно следить за инкриментацией version в package.json иначе npm install будет брать пакеты из cache и не подгружать изменения из репозиториев.
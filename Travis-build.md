Запуская
```
npm install
```
Скачиваются все необходимые зависимости в ./node_modules:
* пакеты из npm
* пакеты webRunes/Login-WRIO-App, webRunes/Titter-WRIO-App, webRunes/Plus-WRIO-App (для этого должны быть  настроены packages.json в репозиториях)

Запуская
```
npm start
```
Будет выполнена сборка файла(бандла): WRIO.js
Достаточно подключить только WRIO.js в html страницу.
При сборке используются следующии трансформации:
* envify --NODE_ENV production
* reactify
* uglifyify

После сборки бандла запускается удаленние не нужных модулей
```
gulp clear
```

## Версионность
_для использования актуальной версси в dependencies верии пакетов должны обновляться_

Обновление версии пакета происходит при выполнении всех условий:
* Код возврата npm start равен 0
* Автор последнего коммита "Alexey Anshakov" (мерджи обновляют версию, а PR нет)

Обновление происходит командой:
```npm version patch```[doc](https://docs.npmjs.com/cli/version)


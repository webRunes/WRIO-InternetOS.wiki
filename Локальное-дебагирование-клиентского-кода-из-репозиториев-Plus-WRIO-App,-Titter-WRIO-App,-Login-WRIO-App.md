Для запуска автоматической перезборки WRIO.js:
```
cd WRIO-InternetOS
npm install
npm run watch
```

Код левого меню табов находится в репозитории пакете "plus" (репозиторий [Plus-WRIO-App](https://github.com/webRunes/Plus-WRIO-App))
Для отладки кода из пакета "plus" нужно:
* ```git clone https://github.com/webRunes/Plus-WRIO-App```
* настроить симлинк на этот код через npm

Для настройки симлинка через npm:
```
cd Plus-WRIO-App
npm link
cd ../WRIO-InternetOS
npm link plus
```

# Введение

WRIO-InternetOS хостится на нескольких сервисах. Статические файлы на S3, github. Приложения nodejs - на AWS EC2.
Каждое приложение может иметь как статические файлы на S3, так и динамический NodeJS бек-энд.
***

# Статические файлы: 

## Домен [wrioos.com](wrioos.com) - хостится на S3.

Содержимое репозиториев, указанных ниже копируются на том S3 во время деплоя при помощи Travis

### Cтруктура директорий

**wrioos.com/** - копируется содержимое [https://github.com/webRunes/WRIO-InternetOS](https://github.com/webRunes/WRIO-InternetOS)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Chess-WRIO-Game/** [https://github.com/webRunes/Chess-WRIO-Game](https://github.com/webRunes/Chess-WRIO-Game)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Core-WRIO-App/** [https://github.com/webRunes/Core-WRIO-App](https://github.com/webRunes/Core-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Default-WRIO-Theme/**  [https://github.com/webRunes/Default-WRIO-Theme](https://github.com/webRunes/Default-WRIO-Theme)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Core-WRIO-App/** [https://github.com/webRunes/Core-WRIO-App](https://github.com/webRunes/Core-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Login-WRIO-App/** [https://github.com/webRunes/Login-WRIO-App](https://github.com/webRunes/Login-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Storage-WRIO-App** [https://github.com/webRunes/Storage-WRIO-App](https://github.com/webRunes/Storage-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Titter-WRIO-App** [https://github.com/webRunes/Titter-WRIO-App](https://github.com/webRunes/Tittere-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Plus-WRIO-App** [https://github.com/webRunes/Plus-WRIO-App](https://github.com/webRunes/Plus-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/webGold-WRIO-App/** [https://github.com/webRunes/webGold-WRIO-App](https://github.com/webRunes/webGold-WRIO-App)  

## [default.wrioos.com](default.wrioos.com) - css тема по умолчанию
Статические файлы хостятся из [https://github.com/webRunes/Default-WRIO-Theme](https://github.com/webRunes/Default-WRIO-Theme) 

## Хаб  [webrunes.com](webrunes.com)
Статические файлы размещены на gh-pages [https://github.com/webRunes/webrunes.com-WRIO-Hub](https://github.com/webRunes/webrunes.com-WRIO-Hub)

# NodeJS приложения

Все NodeJS приложения размещены на AWS EC2 сервере, и работают внутри Docker контейнеров. В корне каждого репозитория находится Dockerfile задающий последовательность сборки контейнера. После коммита в репозиторий происходит автоматчиский деплой контейнера через docker hub 

### [chess.wrioos.com](chess.wrioos.com) 
[https://github.com/webRunes/Chess-WRIO-Game](https://github.com/webRunes/Chess-WRIO-Game)  

### [core.wrioos.com](core.wrioos.com) 
[https://github.com/webRunes/Core-WRIO-App](https://github.com/webRunes/Core-WRIO-App)  

### [login.wrioos.com](login.wrioos.com)
[https://github.com/webRunes/Login-WRIO-App](https://github.com/webRunes/Login-WRIO-App)

### [storage.wrioos.com](storage.wrioos.com)
[https://github.com/webRunes/Storage-WRIO-App](https://github.com/webRunes/Storage-WRIO-App)

### [titter.wrioos.com](titter.wrioos.com) 
[https://github.com/webRunes/Titter-WRIO-App](https://github.com/webRunes/Login-WRIO-App)

### [webgold.wrioos.com](webgold.wrioos.com) 
[https://github.com/webRunes/webGold-WRIO-App](https://github.com/webRunes/webGold-WRIO-App)

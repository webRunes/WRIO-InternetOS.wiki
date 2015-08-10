# Введение в разработку c использованием среды Docker
[Docker](https://www.docker.com/) позволяет создать идентичную среду разразботки для всех разработчиков. Для запуска docker на операционных системах Windows и MacOS X используется пакет [boot2docker](http://boot2docker.io/). 
Каждое приложение WRIO которое имеет backend запускается в отдельном Docker контейнере и имеет cвой Dockerfile.
Для координирования, запуска, компилирования доккер контейнеров используется [Docker Compose](https://docs.docker.com/compose/), конфигурационный файл - docker-compose.yml.

# Настройка среды разработки

Будем считать, что разработка ведется в среде Windows с использованием boot2docker. Настройка для MacOS и linux не будет иметь значительных отличий. Инструкции по настройке среды разработки:

Для начала склонируйте репозиторий WRIO-local-dev в рабочую папку вашего пользователя(это нужно для доступа boot2docker к файлам)
```
git clone --recursive https://github.com/webRunes/WRIO-local-dev.git
```
Также будут склонированы остальные подмодули с приложениями WRIO. Потом вы сможете поменять git remote в этих репозиториях на ваши форки приложений WRIO, чтобы вносить изменения в код.

Запустите виртуальну машину docker при помощи команды
```
boot2docker up
```

Узнать IP адрес вашей виртуальной машины можно командой

```
boot2docker ip
```

Например ip boot2docker 192.168.59.103 . Поместите этот IP в файл hosts (C:\Windows\System32\drivers\etc\hosts):

```
192.168.59.103 wrioos.local
192.168.59.103 dev.wrioos.local
192.168.59.103 webgold.wrioos.local
192.168.59.103 titter.wrioos.local
192.168.59.103 login.wrioos.local
192.168.59.103 chess.wrioos.local
192.168.59.103 storage.wrioos.local
```

You must place corresponding config.json inside each of this folder to run development environment successfully

```
Titter-WRIO-App
Login-WRIO-App
webGold-WRIO-App
Storage-WRIO-App
Chess-WRIO-Game
```
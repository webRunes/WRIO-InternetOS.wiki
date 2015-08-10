# Введение в разработку c использованием среды Docker
[Docker](https://www.docker.com/) позволяет создать идентичную среду разразботки для всех разработчиков. Для запуска docker на операционных системах Windows и MacOS X используется пакет [boot2docker](http://boot2docker.io/). 
Каждое приложение WRIO которое имеет backend запускается в отдельном Docker контейнере и имеет cвой Dockerfile.
Для координирования, запуска, компилирования доккер контейнеров используется [Docker Compose](https://docs.docker.com/compose/), его конфигурационный файл - docker-compose.yml.

Для запуска docker вы должны использовать 64битную ОС и поддержку аппаратной виртуализации центральным процессором.

# Настройка среды разработки

Для простоты будем считать, что разработка ведется в среде Windows с использованием boot2docker. Настройка для MacOS и linux не будет иметь значительных отличий. Инструкции по настройке среды разработки:

Для начала клонируйте репозиторий WRIO-local-dev в рабочую папку вашего пользователя(это нужно для доступа boot2docker к файлам)
```
git clone --recursive https://github.com/webRunes/WRIO-local-dev.git
```
Также будут склонированы остальные подмодули с приложениями WRIO. Потом вы сможете поменять git remote в этих репозиториях на ваши форки приложений WRIO, чтобы вносить изменения в код.

Запустите виртуальную машину docker при помощи команды
```
boot2docker up
```

Узнать IP адрес вашей виртуальной машины можно командой

```
boot2docker ip
```
Создадим записи DNS на нашей локальной машине.
Для примера ip boot2docker -  192.168.59.103 . Поместите этот IP в файл hosts (C:\Windows\System32\drivers\etc\hosts):

```
192.168.59.103 wrioos.local
192.168.59.103 dev.wrioos.local
192.168.59.103 webgold.wrioos.local
192.168.59.103 titter.wrioos.local
192.168.59.103 login.wrioos.local
192.168.59.103 chess.wrioos.local
192.168.59.103 storage.wrioos.local
```

Wrioos.local - наш тестовый домен для локального тестирования.

Внутри каждой из нижеперечисленных папок скопируйте config.json, обратите внимание, что поле workdomain в конфигурационном файле должно быть "workdomain": ".wrioos.local" для локальной разработки

```
Titter-WRIO-App
Login-WRIO-App
webGold-WRIO-App
Storage-WRIO-App
Chess-WRIO-Game
```

# Первый запуск среды разработки

1 Запустите виртуальную машину docker при помощи команды
```
boot2docker up
```

2 Войдите в коммандную строку виртуальной машины boot2docker при помощи комманды
```
boot2docker ssh
```
3 Установите docker-compose(потребуется при каждой перезагрузке boot2docker)
```
tce-load -wi python && curl https://bootstrap.pypa.io/get-pip.py | sudo python - && sudo pip install -U docker-compose
```

4 Зайдите в папку WRIO-local-dev

```
cd /c/Users/имя_пользователя/WRIO-local-dev/
```

5 Запустите сборку образа

```
docker-compose build
```

6 После успешной сборки запустите образы коммандой
```
docker-compose up
```
Будут запущены все сервисы указанные в файле docker-compose.yml, логи всех сервисов будут доступны на экране терминала.
В дальнейшем для ускорения процесса не нужные в данный момент сервисы можно будет отключать через docker-compose.yml комментируя соответсвтующие строки.

Работу сервиса можно проверить зайдя по адресу [http://wrioos.local](http://wrioos.local)
**Скачайте и установите [Docker Desktop](https://www.docker.com/products/docker-desktop/) для вашей OS.**

**Способ загрузки #1:**
Скачайте [архив с последней версией](https://github.com/Em1tSan/freegpt-webui-ru/archive/refs/heads/main.zip) freegpt-webui

Распакуйте его, и откройте в корневой папке, где лежит файл Dockerfile Терминал / Командную строку, и выполните поочередно команды:

`docker-compose build`

`docker-compose up`

После выполнения которых, откройте страницу в браузере: http://127.0.0.1:1338/

**Способ загрузки #2:**

Установите git для вашей системы. 

[Установка на Windows](https://git-scm.com/download/win)

[Установка на Linux](https://git-scm.com/book/ru/v2/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-Git)

[Установка на MacOS](https://it-here.ru/instruktsii/3-prostyh-sposoba-ustanovit-git-na-mac/)

Затем откройте Терминал / Командную строку и поочередно выполните команды:

`git clone https://github.com/Em1tSan/freegpt-webui-ru`

`cd freegpt-webui-ru`

`docker-compose build`

`docker-compose up`

После выполнения которых, откройте страницу в браузере: http://127.0.0.1:1338/

Запуск, перезапуск и остановку контейнера в будущем можете делать уже через интерфейс Docker Desktop

![image](https://github.com/Em1tSan/freegpt-webui-ru/assets/70670181/a829e537-debc-4bf9-a821-12c7eeb92f8a)





Простой способ: [Установка при помощи docker](https://github.com/Em1tSan/freegpt-webui-ru/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%BF%D1%80%D0%B8-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D0%B8-docker)

Сложный способ:

Инструкции и команды будут даны для OS, работающих на базе Ubuntu:

* Установите python и git, если они еще не установлены, для этого откройте терминал и выполните:

`sudo apt update`

`sudo apt install python3-full python-is-python3 git`

* Затем скачайте freegpt-webui:

`git clone https://github.com/Em1tSan/freegpt-webui-ru`

* откройте папку freegpt-webui-ru:

`cd freegpt-webui-ru`

* Выполните установку необходимых пакетов:

`pip install -r requirements.txt`

* После чего, можно запустить:

`python run.py`

* Если все в порядке, то после запуска, можете открыть в браузере адрес: http://127.0.0.1:1338/
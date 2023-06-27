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
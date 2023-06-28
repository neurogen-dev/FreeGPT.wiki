Простой способ: [Установка при помощи docker](https://github.com/Em1tSan/freegpt-webui-ru/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%BF%D1%80%D0%B8-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D0%B8-docker)

Сложный способ:

 **1. Установите Python 3.10 и git, если они у вас еще не установлены.**

 Для начала, установим [Homebrew](https://brew.sh/index_ru), менеджер пакетов для MacOS:

 Откройте Терминал и выполните команду:

 `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

 Потребуется ввести ваш пароль в процессе установки.

Затем, когда программа установится, выполните команды:

`brew install git`

`brew install python@3.10`

**2. Затем загрузим freegpt-webui-ru с Github, для этого выполните команду:**

`git clone https://github.com/Em1tSan/freegpt-webui-ru`
и затем перейдем в скачанную папку
`cd freegpt-webui-ru`

**3. Теперь установим все необходимые пакеты:**

`python3 -m pip install -U pip`

`pip3 install -U setuptools`

`pip3 install -r requirements.txt`

4. После установки пакетов, можно запускать сам ChatGPT:

`python3 run.py`

**5. После запуска программы, откройте браузер и перейдите по ссылке http://127.0.0.1:1338/**


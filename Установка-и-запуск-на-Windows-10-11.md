Простой способ: [Установка при помощи docker](https://github.com/Em1tSan/freegpt-webui-ru/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%BF%D1%80%D0%B8-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D0%B8-docker)

Сложный способ:
Установка, Windows:

*  Скачайте и установите [git](https://git-scm.com/download/win)

*  Скачайте и установите [Python версии 3.10.X](https://www.python.org/downloads/) Не забудьте применить, что надо добавить его в PATH. 

*  Если в процессе установки у вас будут сыпаться ошибки, с упоминанием Visuial Studio - скачайте [Visual Studio](https://visualstudio.microsoft.com/ru/downloads/) для компиляции библиотек.

*  Скачайте репозиторий, для этого откройте Командную строку (Терминал) в папке, где хотите разместить freegpt-webui-ru и напишите команду:

  `git clone https://github.com/Em1tSan/freegpt-webui-ru.git`

*  Откройте папку freegpt-webui-ru и запустите файл install.bat, а затем start.bat Он создаст виртуальную среду и запустит установку зависимостей, а затем запустит скрипт.

*  Перейдите в браузере по адресу: http://127.0.0.1:1338/
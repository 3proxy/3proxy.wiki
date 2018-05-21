<b>Инструкция по сборке и запуску 3proxy на MacOS:</b><br><br>
1. Скачиваем 3proxy-x.x.xx.tgz sources for Unix/Linux/Windows and documentation<br>
2. Распаковываем в папку Загрузки ( /Users/*USER_NAME*/Downloads/3proxy )<br>
3. Открываем Программы/Утилиты/Терминал<br>
- `cd /Users/*USER_NAME*/Downloads/3proxy`
- `make -f Makefile.unix`
- `mkdir /Users/*USER_NAME*/3proxy`
- `mkdir /Users/*USER_NAME*/3proxy/logs`
- `mkdir /Users/*USER_NAME*/3proxy/stat`
- `cp src/3proxy /Users/*USER_NAME*/3proxy`
- `touch /Users/*USER_NAME*/3proxy/3proxy.cfg`

4. Далее производим настройку файла 3proxy.cfg ( /Users/*USER_NAME*/3proxy/3proxy.cfg )<br>
более подробную информацию по конфигурированию можно<br>
найти файле 3proxy.cfg.sample или в<br>
HowTo http://3proxy.ru/howtor.asp и FAQ http://3proxy.ru/faqr.asp<br>

5. После того как все настроено, производим пробный запуск командой<br>
- `/Users/*USER_NAME*/3proxy/3proxy /Users/*USER_NAME*/3proxy/3proxy.cfg`

6. Убедившись что все работает и настроено как надо, <br>
добавляем в начало файла 3proxy.cfg ( /Users/*USER_NAME*/3proxy/3proxy.cfg )<br>
- `daemon`

<b>Опционально. Скрипт на автозапуск.</b><br>
1. В папке с программой ( /Users/*USER_NAME*/3proxy/ )<br>
создаем в текстовой редакторе файл и сохраняем с именем 3proxy.sh<br>

содержимое файла:
- `#!/bin/sh`<br>
`/Users/*USER_NAME*/3proxy/3proxy /Users/*USER_NAME*/3proxy/3proxy.cfg`

2. Далее в Терминале пишем команду:
- `chmod 755 /Users/*USER_NAME*/3proxy/3proxy.sh`

3. Открываем: Системные настройки - Пользователи и группы - Выбираем текущего пользователя - Объекты входа<br>
Нажимаем на "+" и указываем наш файл: /Users/*USER_NAME*/3proxy/3proxy.sh
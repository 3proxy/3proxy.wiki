<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1251">
<meta name=Generator content="Microsoft Word 14 (filtered)">
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Arial CYR";
	panose-1:2 11 6 4 2 2 2 2 2 4;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{margin-top:0cm;
	margin-right:0cm;
	margin-bottom:10.0pt;
	margin-left:0cm;
	line-height:115%;
	font-size:11.0pt;
	font-family:"Calibri","sans-serif";}
.MsoChpDefault
	{font-size:11.0pt;
	font-family:"Calibri","sans-serif";}
.MsoPapDefault
	{margin-bottom:10.0pt;
	line-height:115%;}
 /* Page Definitions */
 @page WordSection1
	{size:612.0pt 792.0pt;
	margin:2.0cm 42.5pt 2.0cm 3.0cm;}
div.WordSection1
	{page:WordSection1;}
-->
</style>

</head>

<body lang=RU style='text-justify-trim:punctuation'>

<div class=WordSection1>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>Kurmaeff Halit</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>июнь</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> 2006</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>halit_at_mail_dot_ru</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Семь
слоев матрешки, или Настройка 3proxy для чайников</span></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>(версия
1.3, исправленная и дополненная, март, 2010) </span></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Хочу
поделиться своим опытом по настройке замечательного прокси-сервера от Заразы -
3proxy. Долгое время пользовался другим интересным прокси-сервером ES Proxy
http://esproxy.org.ua от Георгия Павленко - маленького (всего один exe-шник на
300 кБ), довольно простого в настройке и очень нетребовательного к ресурсам -
по крайней мере, при почти сотне пользователей он умудрялся работать на
старинном P133, почти не затыкаясь. И только вот это &lt;почти&gt; - иногда все
же проксик самопроизвольно пожирал 100% процессора, хотя и продолжал частично
или полностью справляться со своими обязанностями - а также то, что автор уже
почти 4 года как не подает никаких признаков жизни, то есть продукт замер в
развитии - привели к поискам другого подходящего сервера. Скажу сразу -
прокси-сервера с красивыми GUI меня привлекали мало, я сторонник принципа
&lt;Мне чтобы ехать&gt;, а красивый интерфейс - это, конечно, хорошо, но не в
ущерб производительности. Перепробовав не от хорошей жизни 5-6 разных продуктов
(среди них Usergate, Proxy+, Lan4net....) и не оставшись довольным получаемыми
результатами (должен заметить, что известный продукт от Microsoft я решительно
отмел ввиду его высокой стоимости), решил попробовать таки 3proxy, тем паче
слышал в основном хорошие отклики. Если кто и жаловался на него, то только на
сложность настройки, в чем, должен скачать, немного забегая вперед, я и имел
возможность убедиться. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Найдя
в интернете сайт разработчика http://3proxy.ru/, почитал про возможности - и
возрадовался. Тут тебе и любые лимиты на каждого пользователя, и ограничение
скорости, и FTP, и SOCKS, и порт-мапперы, и даже работа как под Windows, так и
под любыми никсами. Более того, есть и некоторые уникальные возможности - вроде
ведения журналов через ODBC или задание произвольного формата логов, так что
логи можно будет &lt;скормить&gt; любому лог-анализатору. В общем, всё, что
может понадобиться системному администратору, чтобы и пользователей
удовлетворить, и не пускать их же куда не нужно... Не хватает разве что
кэширования  да еще пары мелочей, но это все обещается уже в скором будущем, да
и по содержанию форума, оперативным ответам на вопросы пользователей и
содержимому changelog'а версии 0.6 видно, что работа над совершенствованием
сервера идет полным ходом. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Скачав
дистрибутив (555 кБ! в актуальной на момент написания статьи версии devel 0.6),
я погрузился в изучение образца конфигурационного файла, который прилагался в
комплекте. По ходу изучения возникло немало вопросов. С того же сайта пришлось
скачать и распечатать, чтобы неспешно изучить, FAQ и HowTo. Когда и эти
материалы были изучены, оказалось, что вопросов меньше не стало. Попытки
запустить прокси были первоначально безуспешными, пришлось почитать материалы
конференции, где и был найден образец очень простого конфигурационного файла,
построенного по принципу &lt;разрешить все и всем&gt;. Кстати, вот он (версия
0): </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
none </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>log</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>proxy
</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Все
гениальное, как говорится, просто. А моя ошибка заключалась, кстати, как раз в
том, что я пытался сразу написать рабочий конфиг со всеми лимитами и т.д. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Важно!
Конфиг файл в общем случае должен находиться в одной папке с исполняемым файлом
3proxy.exe (по умолчанию в папке bin). Иначе надо запускать исполняемый файл с
указанием пути к конфигу. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
90% случаях этот конфиг будет работать. Разберемся в нем. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
первой строчке указывается, что авторизация не требуется, соответственно,
доступ получают все юзеры без исключения. Если вы попытаетесь ввести после этой
команды какие-то ограничения доступа, то они не сработают, о чем и сообщается в
FAQ. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Во
второй строке задаем ведение лога, при этом не указываем путь к файлу,
следовательно, лог будет выводиться на экран. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>И,
наконец, запускаем сам прокси на стандартном порту 3128. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Многие
параметры опущены, соответственно, для них прокси возьмет значения по
умолчанию. Теперь можете на всех пользовательских компьютерах настроить ваш
любимый браузер - не знаю, как у вас, а у меня это почетное место уже лет 8
занимает Opera - в его сетевых настройках поставить галочку &quot;использовать
прокси&quot;, а затем для всех протоколов указать IP вашего прокси-сервера и
порт 3128.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> Если
вам не нужен учет и контроль, мало интересует безопасность сети, а трафик у вас
безлимитный, то можно этим и ограничиться, по крайней мере на первое время.
Можно даже удалить вторую строчку, она не обязательна. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
начале конфига можно было бы еще поставить строчку service, для того, чтобы
сервер запускался как служба, а не отдельным приложением. В этом случае его
надо будет предварительно установить как службу командой 3proxy --install. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Но
не спешите этого делать! Дело в том, что будучи запущен приложением, 3proxy
будет сразу выдавать на экран сообщения об обрабатываемых запросах и ошибках и
вам не придется смотреть текстовые логи. Причем, что особенно радует, с
указанием кода ошибки и номера строки в конфиге, где эта ошибка присутствует. А
на стадии обучения это очень помогает. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Да,
и еще одно важное замечание насчет конфига - никаких лишних пробелов, табуляций
и т.п. знаков в начале строки, иначе строка конфига будет считаться
закоментированной и значит, не будет обрабатываться. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Опишем
предполагаемую ситуацию. Надо &quot;пустить интернет&quot; на 3 компьютера с IP
адресами 192.168.0.2,192.168.0.3,192.168.0.4, в качестве прокси-сервера
выступает компьютер с двумя сетевыми картами, внутренним IP-адресом 192.168.0.1
и &quot;внешним&quot;, то есть полученным от провайдера адресом 211.80.11.12.
От провайдера же получены адреса DNS-серверов: 213.153.100.1 и 213.153.101.1. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>У
провайдера доступен SMTP-сервер smtp.provider.ru. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>На
компьютере с адресами 192.168.0.2-192.168.0.4 работают пользователи Иванов,
Петров, Сидоров соответственно. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Прокси-сервер
установим в папку c:\3proxy, хотя установим - это громко сказано, для начала
его можно просто распаковать из zip-архива в заданную папку, пусть это будет
c:\3proxy (про инсталляцию службы было сказано выше). </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Теперь
последовательно займемся дальнейшим улучшением нашего замечательного конфига. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Для
начала укажем внутренний: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>internal
192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
вы ведь понимаете, что здесь должен стоять IP сетевой карты ВАШЕГО прокси
сервера, настроенной на локальную сеть. Эта команда задает именно тот IP адрес
в локальной сети, к которому будут обращаться клиенты и который,
соответственно, будет прописан в браузерах в качестве прокси-сервера </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>и
внешний интерфейсы для прокси-сервера: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>external
211.80.11.12</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:normal;
text-autospace:none'><span style='font-size:9.0pt;font-family:"Arial","sans-serif"'>-       </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>а этот IP адрес
вы должны были получить от провайдера, как правило, в случае выделенной линии
это так называемый &quot;реальный&quot; IP, который должен быть доступен из
интернета (хотя это не обязательно).</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:normal;
text-autospace:none'><span style='font-size:9.0pt;font-family:"Arial","sans-serif"'>-       </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Если же у вас
коммутируемый доступ: dial-up или vpn и ваш внешний IP регулярно меняется, то 
есть 2 способа решения проблемы. Первый — написать скрипт, который будет
подставлять внешний IP через include либо $ (это мы обсудим позже). Второй —
использовать команду </span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:normal;
text-autospace:none'><span style='font-size:9.0pt;font-family:"Arial","sans-serif"'>-       </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>external 0.0.0.0</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Необходимое
замечание - командами external и internal мы задаем внутренние и внешние
интерфейсы, так сказать, глобально, на весь конфиг и на все службы. Если есть
необходимость для отдельных служб задавать свои интерфейсы, то это можно
сделать с помощью параметров службы -e и -i, например, аналогом совокупности
команд </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>internal 192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>external 211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>proxy </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>будет</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>команда</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>proxy -i192.168.0.1 -e211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Теперь
для ускорения процесса разрешения имен хостов укажем DNS-сервера - лучше всего
указать DNS-сервера вашего провайдера - и запустим кэширование DNS: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>nserver
213.153.100.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>nserver
213.153.101.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>nscache
65536</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>где
вместо 65536 может быть любое, желательно представляющее степень числа 2 и
достаточно большое. Кстати, от значения nscache напрямую зависит количество
оперативной памяти, занимаемой 3proxy. Итак, на данном этапе наш конфиг
выглядит следующим образом (версия 1): </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>internal 192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>external 211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.100.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.101.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nscache 65536</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>log</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
none </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>proxy
</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Кажется,
нам еще не хватает полноценного логирования всех доступов и ошибок, ведь на
экране лог очень быстро пролетает! Поменяем команду log на более расширенную </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>log
c:\3proxy\logs\3proxy.log D</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Таким
образом, мы даем команду сохранять логи в папке c:\3proxy\logs и каждый день
начинать новый лог (опция D). Еще раз напомню, что на стадии тестирования лучше
все же сделать вывод логов на экран - так удобнее искать ошибки. И еще добавим
команду </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>rotate
30</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>для
того, чтобы в папке с логами сохранялись лишь последние 30 файлов, а то логи
так быстро растут, а диск не резиновый! </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Вспоминаем,
что 3proxy позволяет нам видоизменить формат логов, чтобы можно было их
обрабатывать любым лог-анализатором. Кстати, могу посоветовать скачать с сайта
www.wrspy.ru довольно приличный и, что сейчас немаловажно, бесплатный
лог-анализатор Wrspy нашего отечественного программиста. Тем более что автор
анализатора любезно пошел навстречу моей просьбе и начиная с версии 1.65
появилась, наконец, так сказать, оптимизированная поддержка 3proxy - именно для
логов приведенного ниже формата:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>logformat &quot;L%C - %U
[%d/%o/%Y:%H:%M:%S %z] &quot;&quot;%T&quot;&quot; %E %I %O %N/%R:%r&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>При
этом надо иметь в виду, что данный формат будет работать с версией прокси 0.6.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
этом случае логи примут вид: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>192.168.0.4 - ivanov -
[02/Jun/2006:11:13:56 +0500] </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&quot;GET
http://svalka.biz/uploads/posts/1147559374_00.jpg HTTP/1.0&quot; 000 17497 457
PROXY/http://svalka.biz:3128 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:normal;
text-autospace:none'><span style='font-size:9.0pt;font-family:"Arial","sans-serif"'>-       </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>где идут по
порядку: IP рабочей станции - имя пользователя - число, месяц, год и время -
вид запроса - URL - номер ошибки (если 000 - значит, ошибок нет) - принято байт
- отправлено байт - сервис - хост - порт, по которому клиент связался с
сервисом.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Немного
забегая вперед, скажу, что логирование в 3proxy позволяет удовлетворять
довольно разнообразные запросы, , к примеру, можно вести отдельные логи для
служб или отдельные логи для одной службы с разными форматами.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Ну
и наконец, если вы хотите еще больше сэкономить места на диске под логи, то их
можно архивировать с помощью любого доступного архиватора, например, вот так: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>archiver rar “”&quot;c:\Program
Files\WinRAR\rar.exe””&quot; a -df -inul %A %F</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>(подсказку
для опций командной строки WinRAR можно найти в его же Help'е) </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Обратите
внимание на то, что путь к файлу заключен в скобки. Это связано с наличием
пробела в пути. Аналогично надо заключать в кавычки любые пути Windows,
содержащие в себе пробелы либо $.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Можно
собирать продвинутую версию (версия 2) нашего конфига: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>internal 192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>external 211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.100.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.101.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nscache 65536</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>logformat &quot;L%C - %U
[%d/%o/%Y:%H:%M:%S %z] &quot;&quot;%T&quot;&quot; %E %I %O %N/%R:%r&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>log c:\3proxy\logs\3proxy.log D</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>rotate 30</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>archiver rar “”&quot;c:\Program
Files\WinRAR\rar.exe””&quot; a -df -inul %A %F</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
none </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>proxy
-t</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Запускаем
прокси с опцией -t , которая позволяет не выводить в лог служебные сообщения о
запуске служб. Это пригодится в дальнейшем, когда надо будет обрабатывать логи
каким-нибудь анализатором.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Все
лучше и лучше! Продолжаем. Подумаем о том, что пользователей много, а канал,
может, и не очень толстый, хорошо, если хотя бы 128 кб, а если диалап на 33.6?
Начинаем резать, товарищи! </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>bandlimin
240000 * 192.168.0.2,192.168.0.3</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
разрешаем качать компьютерам с IP-адресами 192.168.0.2 и 192.168.0.3 со
скоростью 24 кбит в секунду, причем это 24 кбит приходятся не на каждый из этих
компьютеров, а на оба в совокупности, т.е. если оба будут к примеру, качать
одновременно файлы с достаточно быстрых сайтов, то каждому придется только по
12 кбит в секунду (заметьте, килобит, а не килобайт, если надо пересчитать в
килобайты, разделите числа на 8) </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>bandlimin
48000 * 192.168.0.4</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
а этому счастливчику единолично скорость 48 кбит в секунду </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>bandlimout
24000 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
исходящую скорость тоже ограничим всем до 24 килобит в секунду (сейчас эта
команда работает только в версии devel 0.6) Ну и наконец, если вы хотите, чтобы
эти жесткие ограничения не касались, к примеру, скачивания почты, то снимите
ограничения на порт 110: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>nobandlimin
* * * 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>и
не забудьте поставить эту команду ПЕРЕД прочими командами ограничения скорости
- конфиг обрабатывается последовательно до первого удовлетворяющего условия. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Скорости
скачивания-закачивания мы уже задали, продолжаем закручивать гайки. В этом нам
помогут команды deny и allow </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>deny
* 192.168.200.4 * 110 * 1-5 18:00:00-23:59:59,00:00:00-08:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
запрещаем получение почты пользователю с IP .4 в нерабочее время по будням </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* 192.168.200.4 * * * 1-5 09:00:00-18:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
разрешаем доступ в интернет пользователю с IP .4 исключительно с понедельника
по пятницу с 9 часов утра до 6 вечера, но зато разрешены запросы на любые
порты, то есть можно и с FTP-серверов качать, и HTTPS, к примеру. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Кстати,
для того, чтобы получить доступ к FTP через браузер, в соответствующем окне
настроек браузера (параметры прокси-сервера) надо поставить галочку напротив FTP
и поставить IP прокси-сервера и порт, который используется и для HTTP (в нашем
случае 3128), а вовсе не 21, как можно было подумать. И еще одно грустное
замечание. Текущая версия браузера Opera под номером 9 некорректно работает
через прокси с фтп-серверами, требующими авторизацию, так что либо придется
вернуться к версии 8, либо пользоваться IE или FireFox. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* 192.168.0.2,192.168.0.3 * 80,443 * 1-7 00:00:00-23:59:59</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
а здесь разрешаем только WEB-серфинг, зато круглосуточно и любой день недели </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Кстати
вспоминаем (вы ведь уже медитировали над man, FAQ и HowTO, не правда ли?), что
команда </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
none</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>собственно
никакую авторизацию не дает, т.к. отключает любую авторизацию совсем и команды
allow и deny после нее теряют всякий смысл. Пора перейти на что-нибудь более
подходящее, в нашем случае это авторизация по IP: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Снова
собираем очередную версию конфига с учетом вышенаписанного (версия 3): </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>internal 192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>external 211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.100.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.101.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nscache 65536</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>logformat &quot;L%C - %U
[%d/%o/%Y:%H:%M:%S %z] &quot;&quot;%T&quot;&quot; %E %I %O %N/%R:%r&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>log c:\3proxy\logs\3proxy.log D</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>rotate 30</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>archiver rar “”&quot;c:\Program
Files\WinRAR\rar.exe””&quot; a -df -inul %A %F</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nobandlimin * * * 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 24000 * 192.168.0.2,192.168.0.3</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 48000 * 192.168.0.4</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimout 24000 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>deny * 192.168.200.4 * 110 * 1-5
18:00:00-23:59:59,00:00:00-08:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.200.4 * * * 1-5
09:00:00-18:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.0.2,192.168.0.3 * 80,443
* 1-7 00:00:00-23:59:59</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>deny *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>proxy -t</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>После
всех ACL (access client list — список доступа клиентов), т.е. всех allow и deny
добавили еще один deny * - это позволит избавиться от надоедливых окон запроса
логина и пароля, выскакивающих при попытке загрузке какого-нибудь запрещенного
в конфиге ресурса.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Продолжим
наше увлекательное занятие. Учет и контроль - вот один из основных наших
принципов. А какой же учет без счетчиков? Они определяются командами counter,
countin и nocountin. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>counter &quot;c:\3proxy\3proxy.3cf&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
этим мы задаем, где у нас будет хранить общий файл хранения всех всех
счетчиков. Он представляет собой файл в двоичном формате, причем он всегда один
на всех. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Эту
команду можно было бы задать в формате </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>counter &quot;c:\3proxy\3proxy.3cf&quot;
D &quot;C:\3proxy\traf\traf&quot;</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:normal;
text-autospace:none'><span style='font-size:9.0pt;font-family:"Arial","sans-serif"'>-       </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>тогда каждый день
(частота задается в данном случае параметром D(ежедневно) - на месте D могли
быть W(еженедельно), M(ежемесячно) или H(ежечасно)) в папке C:\3proxy\traf\traf
будет генерироваться файл отчета в текстовом формате, который позволит нам при
необходимости посмотреть статистику за любой день. Посмотрите получаемые отчеты
в блокноте, там все понятно.</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;line-height:normal;text-autospace:
none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Учтите,
что файл отчета в нашем случае будет генерироваться в конце суток, не стоит
ждать его появления сразу. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;1/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Иванов</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 50 * 192.168.0.2 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;2/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Петров</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 80 * 192.168.0.3 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>countin
&quot;3/Сидоров&quot; M 30 * 192.168.0.4 * * *</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:normal;
text-autospace:none'><span style='font-size:9.0pt;font-family:"Arial","sans-serif"'>-       </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>а эти команды
задают разные месячные (M) лимиты входящего (счетчик на исходящий трафик,
кстати, автор программы тоже обещает сделать) трафика в мегабайтах на компьютеры
с IP-адресами 192.168.0.2-192.168.0.4, причем трафик в нашем случае считается
на всех портах и для всех протоколов.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Иногда
нужно какому-то пользователю дать неограниченный трафик, но при этом вести учет
трафика . Что делать в этом случае? Самое простое решение — дать пользователю
такое значение трафика, которое он не сможет скачать при всем желании,
например, пару терабайт.  Или нужно дать пользователю определенную квоту на
трафик, но на неограниченный период времени. В таком случае можно поставить счетчик
с периодом действия N (никогда) либо Y(год).</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Важно
- номера счетчиков (в нашем случае 1,2,3) не должны совпадать. Имена, вернее,
фамилии пользователей интернета, идущие после косой черты - приведены для
удобства, именно они будут читаться на странице статистики, но это позже... </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Если
у вас появится желание знать текущий общий израсходованный трафик для всех
пользователей, то не спешите вооружаться калькулятором, это можно сделать
средствами 3proxy. Достаточно задать счетчик,  учитывющий трафик всех пользователей,
например, так:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>countin
100/month M 1000000 * </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>countin
101/day D 1000000 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Первая
строчка задает общий месячный счетчик, вторая общий дневной. Теперь на
страничке статистики у каждого пользователя (не только у администратора)
появятся две строчки, указывающие текущие месячный и дневной трафики,
проходящие через прокси-сервер. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Команда
nocountin, соответственно, позволяет не считать трафик по заданному ряду
параметров. Например, командой </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>nocountin
* 192.168.0.4 * 110 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>помещенной
ПЕРЕД счетчиками countin, можно отключить подсчет трафика для компьютера с IP
.4 при получении почты по 110 порту. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Надо
иметь в виду, что даже после исчерпания трафика существующие соединения не
обрываются и, к примеру, в аське пользователь может просидеть до конца дня даже
при превышении трафика. Или, к примеру, можно закачать  большой файл,
значительно превышающий выделенный трафик — при условии, что прокси не сможет
определить его размер в начале процесса закачки. А вот создать новое соединение
после превышения  трафика уже не удастся.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Снова
собираем очередную версию конфига с учетом вышенаписанного (версия 4): </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>internal 192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>external 211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.100.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.101.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nscache 65536</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>logformat &quot;L%C - %U
[%d/%o/%Y:%H:%M:%S %z] &quot;&quot;%T&quot;&quot; %E %I %O %N/%R:%r&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>log c:\3proxy\logs\3proxy.log D</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>rotate 30</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>archiver rar “”&quot;c:\Program
Files\WinRAR\rar.exe””&quot; a -df -inul %A %F</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nobandlimin * * * 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 24000 * 192.168.0.2,192.168.0.3</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 48000 * 192.168.0.4</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimout 24000 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>counter &quot;c:\3proxy\3proxy.3cf&quot;
D &quot;C:\3proxy\traf\traf&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nocountin * 192.168.0.4 * 110 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;1/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Иванов</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 50 * 192.168.0.2 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;2/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Петров</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 80 * 192.168.0.3 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;3/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Сидоров</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 30 * 192.168.0.4 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>deny * 192.168.200.4 * 110 * 1-5
18:00:00-23:59:59,00:00:00-08:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* 192.168.200.4 * * * 1-5 09:00:00-18:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* 192.168.0.2,192.168.0.3 * 80,443 * 1-7 00:00:00-23:59:59</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>proxy
-t</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Ну
вот, мы уже почти все настроили, но ведь интернет - это не только WEB-серфинг и
FTP. Электронная почта! Вот ей мы и займемся. Для начала настроим получение
почты. Для этого в составе 3proxy имеется свой pop3-прокси: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>pop3p</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
этом случае надо будет настроить ваши мэйл-клиенты. Если, к примеру, для ящика
vasya.pupkin@mail.ru в настройках моего любимого TheBat! в настройках доставки
почты (закладка Транспорт) раньше стояли такие параметры: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>pop3-сервер:
pop.mail.ru </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>пользователь:
vasya.pupkin </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>то
чтобы получать почту через прокси, надо будет их поменять на следующие: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>pop3-сервер:
192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>пользователь:
vasya.pupkin@pop.mail.ru </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
внимание, именно последовательность &quot;имя
пользователя&quot;@&quot;POP3-сервер вашего ящика&quot;, а не ваш адрес. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Для
большей наглядности рассмотрим еще вариант настройки клиента: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>pop3-сервер:
mail.example.com </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>пользователь:
vasya.pupkin@example.com </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Тогда
для получения почты через прокси пришлось бы поменять настройки клиента на
следующие: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>pop3-сервер:
192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>пользователь:
vasya.pupkin@example.com@mail.example.com </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
качестве разделителя здесь выступает @, но если нужно, можно использовать
другой символ, используя для этого команду delimchar:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>delimchar
#</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Что
же касается отправки почты, то разработчик нашего замечательного прокси-сервера
рекомендует воспользоваться для этого портмаппингом: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 25 smtp.provider.ru
25</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>то
есть, не мудрствуя лукаво, мы просто все запросы по порту 25, по которому,
собственно, и отправляются почтовые сообщения, перекидываем на 25-ый же порт
почтового сервера провайдера. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
настройках вашего почтового клиента в этом случае для упомянутого выше ящика в
общем случае поменяется запись только для SMTP-сервера: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>SMTP-сервер:
192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Должен
заметить, что  прием с портмаппингом можно было бы использовать и для получения
почты. В этом случае используется команда: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>tcppm
-i192.168.0.1 2110 pop.mail.ru 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Есть
в этом варианте одна неприятная сторона - если пользователи будут пользоваться
ящиками на разных почтовых серверах, благо что их много развелось (yandex,
rambler,newmail...), то для каждого почтового сервера придется завести новую
запись портмаппинга в нашем конфиге, к примеру: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 3110 pop.yandex.ru
110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Впрочем,
вряд ли их число даже в большом офисе превысит 10-15. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
этом случае параметры ящика в мэйл-клиенте будут следующие: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>pop3-сервер:
192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>пользователь:
vasya.pupkin </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>и
дополнительно надо будет поменять порт на 2110 и не забыть дать пользователям
разрешение на этот нестандартный порт: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* 192.168.0.2,192.168.0.3 * 2110,25,110 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Какой
из способов получения почты выбирать - дело вкуса, мне более привычен
портмаппинг, его и будем использовать. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Впрочем,
прогресс не стоит на месте и теперь для отправки почты есть smtp-прокси,
работающий аналогично pop3p:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>smtpp</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Почтовые
клиенты настраиваются аналогично настройке с pop3p: порт и пароль остаются без
изменений, вместо pop3-сервера указываем IP прокси-сервера, а в поле имени
пользователя забиваем имя пользователя@POP_SERVER. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Рассмотрим
на примере ящика <a href="mailto:ivan@mail.ru"><span style='color:navy'>ivan@mail.ru</span></a>.
</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
поле «Учетная запись» вносим <a href="mailto:ivan@smtp.mail.ru"><span
style='color:navy'>ivan@smtp.mail.ru</span></a>, порт 25 остается  без
изменений, как и пароль. А в поле «Сервер исходящей почты» забиваем IP
прокси-сервера.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Собираем
очередную версию конфига с получением почты через pop3p (версия 5): </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>internal 192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>external 211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.100.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.101.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nscache 65536</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>logformat &quot;L%C - %U
[%d/%o/%Y:%H:%M:%S %z] &quot;&quot;%T&quot;&quot; %E %I %O %N/%R:%r&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>log c:\3proxy\logs\3proxy.log D</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>rotate 30</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>archiver rar “”&quot;c:\Program
Files\WinRAR\rar.exe””&quot; a -df -inul %A %F</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nobandlimin * * * 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 24000 * 192.168.0.2,192.168.0.3</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 48000 * 192.168.0.4</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimout 24000 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>counter &quot;c:\3proxy\3proxy.3cf&quot;
D &quot;C:\3proxy\traf\traf&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nocountin * 192.168.0.4 * 110 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;1/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Иванов</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 50 * 192.168.0.2 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;2/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Петров</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 80 * 192.168.0.3 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;3/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Сидоров</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 30 * 192.168.0.4 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.200.4 * * * 1-5
09:00:00-18:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.0.2,192.168.0.3 * 80,443
* 1-7 00:00:00-23:59:59</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>proxy </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'># </span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>ПОЧТА</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>deny * 192.168.200.4 * 110 * 1-5
18:00:00-23:59:59,00:00:00-08:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow *
192.168.0.2,192.168.0.3,192.168.0.4 * 25,110 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 25</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif"'>00</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>
smtp.provider.ru 25</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>pop3p</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>smtpr</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>в
случае получения почты через портмаппинг секция конфига, идущая после
коментария # ПОЧТА выглядела бы немного по другому: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'># </span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>ПОЧТА</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>deny * 192.168.200.4 * 110 * 1-5
18:00:00-23:59:59,00:00:00-08:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow *
192.168.0.2,192.168.0.3,192.168.0.4 * 25,110 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 25</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif"'>00</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>
smtp.provider.ru 25</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 2110 pop.mail.ru 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 3110 pop.yandex.ru
110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Вы,
наверное, заметили новую команду flush. Мы ее применили для сброса заданного
выше списка доступа, чтобы можно было изменить разрешения доступа для
пользователей. Замечу, что сброс не действует на ограничение скорости, которое
действует на все службы. И не забываем после его применения задавать способ
авторизации. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Учтите,
что smtpr</span><span style='font-size:10.0pt;font-family:"Arial","sans-serif"'>
</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>по
умолчанию занимает порт 25, поэтому на этом порту не должны висеть другие
службы. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>И
наконец, рассмотрим важную составляющую прокси-сервера - WEB-интерфейс
администрирования. Для доступа к нему надо запустить команду </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>admin
</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Для
доступа к интерфейсу пропишите в адресной строке браузера следующий адрес: http://192.168.0.1:80,
не забыв, конечно, дать разрешение пользователю на использование стандартного
для службы admin порта 80. В открывшемся окне можно будет получить доступ к
информации о максимально допустимом трафике и его текущем значении, посмотреть
конфиг целиком и даже перезапустить прокси-сервер. Поэтому разрешения на эту
службу раздавайте крайне внимательно! Впрочем, у службы admin есть ключ -s,
который не дает делать пользователю ничего недозволенного.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Надо
только иметь в виду, что для просмотра статистики в браузере пользователей надо
будет поставить галочку Не использовать прокси для и указать в нижестоящем поле
ай-пи адрес прокси-сервера&#8203;, в нашем случае это  192.168.0.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> Считаю
своим долгом упомянуть о команде writable, которая, будучи размещена в самом
начале конфига, дает возможность не только читать конфиг через WEB-интерфейс,
но и менять его! Автор программы предлагает дважды подумать, прежде чем
включать эту опцию. Что касается конфига, есть еще одна замечательная команда,
мимо которой я не могу пройти. Это команда monitor, которая позволяет
прокси-серверу следить за файлом конфигурации (и не только основным файлом
3proxy.cfg, но и любым другим, включаемым в конфиг ) и в случае обнаружения в
ней изменений незамедлительно (по моим наблюдения, через 2-3 секунды после
сохранения) загружать новую конфигурацию. Просто отличная возможность, которой
мне так не хватало в ES Proxy! </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Только
надо иметь в виду, что эти две команды — writable и monitor - нельзя применять
вместе.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>monitor &quot;c:\3proxy\bin\3proxy.cfg&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Разумеется,
команда монитор может работать не только с основным конфигом прокси-сервера.
Дело в том, что в конфиг можно включать отдельные текстовые файлы со списками
пользователей, сетей, паролей и т.д. Для этого используется макрос $. Например,
чтобы не записывать в основной конфиг большой список IP адресов компьютеров,
имеющих доступ к почте, мы можем создать текстовой файл IP_list.txt, в него
внести через запятую (без пробелов!) все нужные нам IP, тогда команда, задающая
список доступа к почте и выглядящая так: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* 192.168.0.2,192.168.0.3,192.168.0.4 * 2110,25,110 * 1-5</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>может
быть заменена командой </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* $&quot;c:\3proxy\IP_list.txt&quot; * 2110,25,110 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Тогда
мы можем задать слежение и за списком адресов из файла IP_list.txt командой </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>monitor
&quot;c:\3proxy\bin\IP_list.txt&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Еще
одна замечательная особенность прокси-сервера - при использовании команды
monitor мы можем не только корректировать конфиг и все изменения будут
приниматься на лету, но и, к примеру, подменить его другим вариантом, так как
файл не блокируется сервером, а только отслеживается на наличие изменений. Это
бывает очень удобно. Например, у меня есть два готовых конфига - один для
работы через ADSL, второй - для работы через ускоритель спутникового интернета,
конфиги отличаются довольно значительно. При необходимости переключиться на
другой канал я переименовываю (или переношу в другую папку) исходный конфиг,
вместо него ставлю другой - и пользователи даже ничего не успевают заметить,
так как прокси не нужно ни останавливать, ни даже ставить на паузу. Отличная
фича, не знаю ни одного другого прокси-сервера с такой! Необходимое замечание:
эта фича с изменением конфига на лету не работает в сочетании с writable. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Да,
чуть не забыли еще две службы - FTP-прокси и SOCKS-прокси, запускаемые
командами </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>ftppr
</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>socks</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>По
умолчанию они устанавливаются на порты 21 и 1080 соответственно.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> Служба
ftppr позволяет запустить &quot;настоящий&quot; FTP-прокси, с поддержкой всего
стандартного набора команд протокола FTP, не забудьте в настройках вашего
FTP-клиента (в моем случае это FAR) указать прокси-сервер 192.168.0.1 на порту
21. А служба SOCKS позволит вам пользоваться, к примеру, вашей любимой аськой,
соответственно в ее настройках надо будет указать службу SOCKS5, сервер
192.168.0.1 и порт 1080. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Но
ICQ можно пропустить не только через SOCKS, но и через специальный прокси
icqpr. Например, если у одного из пользователей номер ICQ 123456789, то в
конфиге можно будет написать:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth useronly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow 123456789</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>icqpr 5190 login.icq.com 5190</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Обратите
внимание на специальный  вид авторизации useronly. Те, кому будет лень
прописывать номера для каждого пользователя, вторую строчку могут прописать
так:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
*</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Если
используется icqpr, то настройка клиента будет специфической. Не надо ставить
галочку «Использовать прокси», а вот вместо предлагающего по умолчанию сервера
login.icq.com надо будет внести IP нашего прокси-сервера.Осталось привести
получившийся рабочий вариант конфига (версия 6): </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>service</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>internal 192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>external 211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.100.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.101.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nscache 65536</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>monitor
&quot;c:\3proxy\bin\3proxy.cfg&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>monitor &quot;c:\3proxy\IP_list.txt&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>logformat &quot;L%C - %U
[%d/%o/%Y:%H:%M:%S %z] &quot;&quot;%T&quot;&quot; %E %I %O %N/%R:%r&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>log c:\3proxy\logs\3proxy.log D</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>rotate 30</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>archiver rar “”&quot;c:\Program
Files\WinRAR\rar.exe””&quot; a -df -inul %A %F</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nobandlimin * * * 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 24000 * 192.168.0.2,192.168.0.3</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 48000 * 192.168.0.4</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimout 24000 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>counter &quot;c:\3proxy\3proxy.3cf&quot;
D &quot;C:\3proxy\traf\traf&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nocountin * 192.168.0.4 * 110 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;1/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Иванов</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 50 * 192.168.0.2 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;2/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Петров</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 80 * 192.168.0.3 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;3/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Сидоров</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 30 * 192.168.0.4 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.200.4 * * * 1-5
09:00:00-18:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.0.2,192.168.0.3 * 80,443
* 1-7 00:00:00-23:59:59</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>proxy </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'># </span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>ПОЧТА</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>deny * 192.168.200.4 * 110 * 1-5
18:00:00-23:59:59,00:00:00-08:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow *
192.168.0.2,192.168.0.3,192.168.0.4 * 25,110 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 2500 smtp.provider.ru
25</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 2110 pop.mail.ru 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 3110 pop.yandex.ru
110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>pop3p</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.0.2,192.168.0.3 * 21,1080
* 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>ftppr </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>socks</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>icqpr</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* 192.168.0.4 * 80 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>admin
</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Здесь
мы запускаем прокси-сервер уже не как приложение, а как службу, для этого
используется команда service. Напоминаю, что установка службы производится
командой из командной строки Windows либо любого файл-менеджера: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>3proxy
--install </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Службы
не обязательно должны висеть на стандартных портах, любую из них можно
сконфигурировать на другой порт опцией -pНОМЕР_ПОРТА, например: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>proxy -p8080</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>ftppr -p2121</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>admin -p8081</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Хочу
прояснить на примерах еще один момент, который я сам понял не сразу и понимание
которого, возможно, может вызвать проблемы и у вас. Это использование
авторизации auth strong. Предположим, что нам хочется, что доступ к
WEB-администрированию был доступен только с компьютера 192.168.0.4, причем даже
в этом случае запрашивался пароль доступа. В этом случае соответствующая секция
конфига будет выглядеть так: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
strong</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
Administrator 192.168.0.4 * 80 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>deny
*</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>admin</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>И
разумеется, прежде чем пользоваться авторизацией strong, надо завести
пользователя, в нашем случае это Administrator: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>users
Administrator:CL:password</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Теперь
при попытке доступа на страницу WEB-администрирования с компьютера Сидорова
будет запрашиваться пароль, а на других компьютера доступ будет полностью
закрыт. Команда deny * всегда присутствует неявно в конце любого списка
доступа, и ее можно было бы не указывать, но если ее не будет, то пароль будет
запрашиваться у любого пользователя и с любой машины, хотя пустят все равно
только с адреса 192.168.0.4. Если же третья строчка в приведенной выше секции
конфига будет выглядеть так: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
Administrator * * 80 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>то
доступ к администрированию можно будет получить с любого компьютера при
предъявлении пароля для пользователя Administrator. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Каждого
пользователя в нашем случае, по всей видимости, будет интересовать трафик,
израсходованный им на текущий момент. Для того, чтобы дать пользователю такую
возможность, надо всего лишь дать ему доступ на страницу WEB-администрирования,
но с ограниченными правами, чтобы он мог только посмотреть текущие значения
своего (и только своего!) израсходованного и максимально допустимого трафика.
Для этого можно запустить службу admin для всех пользователей еще раз, но на
другом порту и с ключом -s (сокращение от слова security), для чего дописываем
в конфиг строчки: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>admin -p8081 -s</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Теперь
каждый пользователь может открыть в браузере страницу http://192.168.0.1:8081/C
и увидеть там свою статистику. А пользователь Administrator на странице
http://192.168.0.1:8080/C может посмотреть статистику для всех. При этом есть
определенная хитрость: если пользователь определяется по IP-адресу, как в нашем
случае, то для того, чтобы он видел действительно свою статистику, необходимо,
чтобы в настройках браузера (например Internet Explorer) доступ к
http://192.168.0.1 происходил без прокси-сервера. Иначе вместо адреса клиента
служба admin увидит адрес самого сервера, т.к. клиент обратится к ней через
прокси и отработает неправильно. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Из
приведенных примеров становится ясно, что авторизация strong предполагает
проверку по наиболее полному списку параметров: IP рабочей станции, имя и
пароль пользователя, список разрешенных хостов, портов и т.д., в отличие от
авторизации iponly, когда имя пользователя не проверяется - но звездочку вместо
имени пользователя в команде allow мы все же вынуждены ставить для
совместимости! </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>А
теперь предположим, что нам нужно по ряду причин запретить доступ на некоторые
сайты, например, общеизвестный www.anekdot.ru. Для этого  используем команду
nsrecord: </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>nsrecord
www.anekdot.ru 127.0.0.3</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>тем
самым перенаправляем любые запросы сайта с анекдотами на локальный адрес. Можно
использовать эту команду в более изощренном варианте, например, </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>nsrecord
www.anekdot.ru 87.250.251.11</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>будет
вместо сайта www.anekdot.ru перенаправлять на сайт www.yandex.ru. Вместо
яндекса можно было бы сделать перенаправление, к примеру, на корпоративный
сайт. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Впрочем,
в версии 0.6 появилась возможность более удобно управлять списком доступа на
сайты. Для этого можно использовать уже хорошо знакомую нам команду deny с
использованием шаблонов, например:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>deny
* * www.anekdot.ru *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>-
безусловно запрещает доступ на сайт <a href="http://www.anekdot.ru/"><span
style='color:navy'>www.anekdot.ru</span></a></span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>deny
* * anekdot* *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:normal;
text-autospace:none'><span style='font-size:9.0pt;font-family:"Arial","sans-serif"'>-       </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>запрещает доступ
на все сайты, в названии которых встречается anekdot.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Впрочем,
продвинутые пользователи могут обойти этот запрет, обращаясь к сайту по его IP
или используя анонимные сайты.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>У
себя я использую целый список шаблонов, возможно, кому-то пригодится:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>deny
* *
*sex*,*porn*,*adult*,*xxx*,*gamepark*,*vagina*,*mpp3*,*seks*,*virgin*,*pipisk*,*pastushka*,*1xuk.ru*,*teens*,*zaycev*,*lubovmorkov*,*mp3*,*bannerbank*,*yadro*,*dosug.nu*,*lesbo*,*lesbian*,*eroti*,*viporg.ru*,*intim*,*erohost*,*eross*,*teenfant*,*nudist*,*pimpserver*,*banner*,*ads.sup.com*,*rb.mail.ru*,*counter.rambler.ru*,*carol.ru*,*video.mail.ru*,*pelotka*,*akadostream*,*media.kino-govno.com*,*odnoklassniki.ru*,*vkontakte.ru*,*zhuki.mail.ru*,*fishki.net*,*dofiga.net*</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Чтобы
на загромождать конфиг длинными списками, можно использовать команду include и
макрос $. Например, предыдущая команда могла бы выглядеть так:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>deny
* * $c:\3proxy\ban.txt</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>где
файл ban.txt — это текстовый файл, содержащий список запретных ресурсов (через
запятую, без пробелов)</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>либо</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>так</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>include c\3proxy\ban­include.txt</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>где
файл ban_include.txt содержал бы в себе всю строку конфига с запретами.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Желающие
могут найти списки бан-листов в интернете и адаптировать к формату конфига
3proxy, благо что ограничений на размер конфига  нет.  Так же как нет
ограничений на файлы, включенные через include. На файлы, включенные через
макрос $, существует ограничение в 64 килобайта.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Для
удобства дальнейшего пользования конфиг можно разбить на логические разделы и
пополнить комментариями. Я это делаю с помощь символа #. Напомню, что любая
строка конфига, начинающаяся с пробела или с символа #, воспринимается сервером
как комментарий. В нашем случае окончательно &quot;вылизанный&quot; конфиг
может выглядеть так (версия 7): </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'># </span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>ОБЩИЕ</span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'> </span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>ПАРАМЕТРЫ</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>service</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>internal 192.168.0.1 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>external 211.80.11.12</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.100.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nserver 213.153.101.1</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nscache 65536</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>deny * * anekdot* *monitor
&quot;c:\3proxy\bin\3proxy.cfg&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>monitor &quot;c:\3proxy\IP_list.txt&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>logformat &quot;L%C - %U
[%d/%o/%Y:%H:%M:%S %z] &quot;&quot;%T&quot;&quot; %E %I %O %N/%R:%r&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>log c:\3proxy\logs\3proxy.log D</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>rotate 30</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>archiver rar “”&quot;c:\Program
Files\WinRAR\rar.exe””&quot; a -df -inul %A %F</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>#
ЗАДАЕМ ПОЛЬЗОВАТЕЛЕЙ, ОГРАНИЧЕНИЯ СКОРОСТИ И СЧЕТЧИКИ</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>users Administrator:CL:password</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nobandlimin * * * 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 24000 * 192.168.0.2,192.168.0.3</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimin 48000 * 192.168.0.4</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>bandlimout 24000 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>counter &quot;c:\3proxy\3proxy.3cf&quot;
D &quot;C:\3proxy\traf\traf&quot;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>nocountin * 192.168.0.4 * 110 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;1/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Иванов</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 50 * 192.168.0.2 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>countin &quot;2/</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Петров</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&quot;
M 80 * 192.168.0.3 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>countin
&quot;3/Сидоров&quot; M 30 * 192.168.0.4 * * *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>#
РАЗДАЕМ WEB</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
iponly </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>deny
* *
*sex*,*porn*,*adult*,*xxx*,*gamepark*,*vagina*,*mpp3*,*seks*,*virgin*,*pipisk*,*pastushka*,*1xuk.ru*,*teens*,*zaycev*,*lubovmorkov*,*mp3*,*bannerbank*,*yadro*,*dosug.nu*,*lesbo*,*lesbian*,*eroti*,*viporg.ru*,*intim*,*erohost*,*eross*,*teenfant*,*nudist*,*pimpserver*,*banner*,*ads.sup.com*,*rb.mail.ru*,*counter.rambler.ru*,*carol.ru*,*video.mail.ru*,*pelotka*,*akadostream*,*media.kino-govno.com*,*odnoklassniki.ru*,*vkontakte.ru*,*zhuki.mail.ru*,*fishki.net*,*dofiga.net*</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.0.4 * * * 1-5
09:00:00-18:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.0.2,192.168.0.3 * 80,443
* 1-7 00:00:00-23:59:59</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>proxy –a -t</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'># </span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>РАЗДАЕМ</span><span style='font-size:
10.0pt;font-family:"Arial CYR","sans-serif"'> </span><span style='font-size:
10.0pt;font-family:"Arial CYR","sans-serif"'>ПОЧТУ</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>deny * 192.168.200.4 * 110 * 1-5
18:00:00-23:59:59,00:00:00-08:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow *
$&quot;c:\3proxy\IP_list.txt&quot; * 3110,25,110 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 25 smtp.provider.ru
25</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 2110 pop.mail.ru 110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>tcppm -i192.168.0.1 3110 pop.yandex.ru
110</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'># </span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>РАЗДАЕМ</span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> FTP </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>И</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>АСЬКУ</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow * 192.168.0.2,192.168.0.3 *
2110,25,110 * 1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>ftppr </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>socks</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>icqpr</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>#
АДМИНИСТРАТИВНЫЙ ДОСТУП</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
strong</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow Administrator 192.168.0.4 * 80 *
1-5 00:00:00-20:00:00</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>admin</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>flush</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>auth iponly</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>allow *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>admin -p8081 -s</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>dnspr</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>end</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>#
КОНЕЦ КОНФИГА</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>###############################################################</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Согласитесь,
что так конфиг намного информативнее и легче в восприятии. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Ключ
-а при запуске прокси позволяет скрыть внутренний IP пользователя, в чем легко
убедиться, к примеру, зайдя на 2ip.ru</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>В
конце поставили необязательную команду end. Все, что находится после нее,
сервером не обрабатывается. Команда end - это своего рода знак глобального, до
конца конфига, комментария. Бывает иногда удобно отключить большую часть
конфига, просто поставив перед ней эту команду. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Кроме
того, в этом конфиге запустили кэширующий dns прокси dnspr, теперь можно на
клиентских компьютерах в настройках сети назначить IP прокси сервера как DNS
сервер. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Рассмотрим
теперь нередкий случай, когда нужно раздать интернет, если у провайдера прокси
сервер, т.е. случай вышестоящего прокси. Кроме того, это может пригодиться в
случае использования прокси через ускоритель спутника, как это было у меня. В
этом случае используется связка перенаправления parent и команды allow. Рассмотрим
пример, когда прокси запущен на локальном хосте 127.0.0.1, порт 3128 — типичный
случай для ускорителя спутникового интернета. В этом случае простейший конфиг 
будет выглядеть так:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>fakeresolve
</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>auth
iponly </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>allow
* </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>parent
1000 http 127.0.0.1 3128</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>proxy
-p8080</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Здесь
используется команда fakeresolve, используемая для разрешения имен в случае
перенаправления всех запросов на вышестоящий прокси.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Необходимое
послесловие</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Приведенный
выше конфиг довольно близок к тому, что я использую в офисе, за исключением
количества пользователей и некоторых специфичных моментов. При этом надо иметь
в виду, что часть функций прокси, рассмотренных в примерах, работает только в
версии 0.6, уточнить по конкретным командам можно в changelog:
http://3proxy.ru/current/Changelog.txt</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Должен
признаться, что мы не рассмотрели и трети всех возможных настроек сервера. Есть
еще много разных команд, которые вам могут понадобиться -  dialer, maxconn,
system, i, которые остались не рассмотренными вообще, да и разнообразие
всемозможных сочетаний рассмотренных команд намного богаче. Но я и не ставил
себе задачу дать более-менее полное описание конфига, ограничившись более
скромной - рассмотреть на ряде примеров, построенных как матрешка - от самого
маленького и простого до достаточно сложного и &quot;правильного&quot; -
конфиг, чтобы на их основе понять основные принципы. Несмотря на кажущуюся на
первый взгляд сложность логики конфига, надеюсь, в процессе чтения этого текста
вы уже убедились, что в нем все довольно строго и логично. Опять же автор
программы обещает к релизу сделать конфиг более читаемым и понятным. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Важно
понять, как работает обработчик конфига. Очень просто - в порядке следования
команд в конфиге. Если серверу надо определить, дать ли разрешение на тот или
иной запрос - он ищет первое удовлетворяющее правило из списка доступа клиентов
(ACL) и действует в соответствии с ним, даже если после него есть другие
правила. И еще одно - все разрешения должны быть заданы в конфиге ДО запуска
соответствующей службы. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Если
есть вопросы - добро пожаловать на форум http://3proxy.ru/board.html. Впрочем,
должен предупредить, что вопросы типа &quot;а почему у меня ничего не
работает?&quot; здесь, как правило, не приветствуются и предварительное чтение
хотя бы FAQ и HowTO не только приветствуется, но и является обязательным. На
основании собственного опыта могу посоветовать начать с русскоязычных FAQ и
HowTO, затем для сравнения прочитать англоязычные FAQ и HowTO, я в них нашел
некоторые взаимодополняющие моменты. Ну и разумеется, медитация над man (увы, он
только на английском) даст вам ответы почти на все вопросы по этому
замечательному прокси-серверу. Могу утверждать это по собственному опыту. На
оставшиеся еще вопросы можно будет найти ответы в changelog, ну а если и там вы
не найдете ответа - значит, уже пора задавать вопрос на форуме. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Дополнения
от 30 марта 2010 года.</span></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Рассмотрим
некоторые вопросы, которые чаще всего возникают у пользователей </span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif"'>3</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif"'>proxy</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>. А также
некоторые интересные, но неочевидные возможности прокси-сервера.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>1.
Как привязать </span><span lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif"'>MAC</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif"'>-</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>адрес сетевой
карты в конфиге?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Для
этого можно использовать команду </span><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif"'>system</span><span style='font-size:10.0pt;
font-family:"Arial","sans-serif"'>:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif";color:black'>system arp -s 1.2.3.4
AA:BB:CC:DD:EE:FF</span><span lang=EN-US style='font-size:10.0pt;font-family:
"Arial","sans-serif";color:black'> </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>эта строчка в конфиге дает отсылку к системной команде</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'> </span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>arp</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>,
которая привязывает указанный </span><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>IP</span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'> </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>адрес
к указанному </span><span lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>MAC</span><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>-</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>адресу.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>2. Можно ли указать в конфиге целые сетки, т.е. использовать маску
</span><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>192.168.100.* </span><span style='font-size:10.0pt;font-family:
"Arial CYR","sans-serif";color:black'>вместо перечисления всех </span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>IP</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>
</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>адресов?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Да, в конфиге можно использовать </span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>CIDR</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>, к
примеру:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>allow</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'> *
192.168.100/32</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>3</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>. Есть ли динамический шейпер в </span><span style='font-size:
10.0pt;font-family:"Arial","sans-serif";color:black'>3</span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>proxy</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>,
т.е. можно ли задавать приоритеты по скорости для пользователей?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>На данный момент (март 2010) нет, но автор обещал прикрутить.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>4. Есть ли антивирусный модуль в </span><span style='font-size:
10.0pt;font-family:"Arial","sans-serif";color:black'>3</span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>proxy</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Смотри ответ на вопрос 3.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>5. Где скачать анализатор логов </span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>WRSpy</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>http://www.wrspy.ru/download/WrSpySetup.rar - ссылка на инсталлятор</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>http://www.wrspy.ru/download/WrSpyUp166.rar - ссылка на последнее
обновление.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>6. Как правильно указать глобальные параметры конфига, относящиеся
ко всем запускаемым службам?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Команды конфига выполняются непосредственно после получения, т.е.
как только получена команда &quot;proxy&quot; - служба стартуется с заданной
конфигурацией и только после этого считывается следующая команда. Поэтому
запуск службы всегда должен быть последней командой, после него ничего не
должно быть, кроме конфигурации следующей службы. Если что-то и получается
указать после запуска службы - это просто совпадение, в любой момент может
перестать работать.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>7.
Можно ли использовать несколько внешних интерфейсов для прокси?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Команда parent с нулевым портом устанавливает адрес используемого
интерфейса. Например </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>allow vasya </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>parent 1000 http 192.168.1.1 0 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>allow petya </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>parent 1000 http 192.168.2.1 0 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>устанавливает внешний интерфейс 192.168.1.1 для vasya и
192.168.2.1 для petya</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>8. Как настроить фильтрацию нежелательных ресурсов (например, для
школы)?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Воспользуйтесь </span><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>DNS</span><span style='font-size:
10.0pt;font-family:"Arial CYR","sans-serif";color:black'> Системы контентной
фильтрации:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>nserver</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>
81.176.72.82</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>nserver</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>
81.176.72.83</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Все
запросы обрабатываются системой и практически ни одна страница с порно не будет
доступна.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Правда,
система довольно жестко фильтрует контент и перекрывает довольно много
сравнитеьно безопасных сайтов.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>9.
Можно ли использовать разделитель в почтовом клиенте, отличный от </span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif"'>#</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Используйте
команду </span><span lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif"'>delimchar</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif"'>10.
</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Как
задать пользователю безлимитный трафик?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Используйте
значение, которое он не сможет выкачать в принципе.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>11.
Как пользователю дать определенный трафик, который он может скачать в любое
время, а не только в данный месяц или день?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>Используйте</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'> </span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Y - </span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>на</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'> </span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>год</span><span lang=EN-US style='font-size:10.0pt;font-family:
"Arial CYR","sans-serif";color:black'>, N - </span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif";color:black'>никогда</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'> </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>для</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'> </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>параметра</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'> </span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>type:
</span><span lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>countin &lt;number&gt; &lt;type&gt; &lt;limit&gt; &lt;userlist&gt;
&lt;sourcelist&gt; &lt;targetlist&gt; &lt;targetportlist&gt;
&lt;operationlist&gt;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>1</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif"'>2</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>. Почему
ограничение трафика не всегда действует при скачивании файлов?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>3proxy не прерывает закачку файла и лимит не является жестким. Но
при начале закачки, по возможности, проверяется укладывается ли файл по
размерам в норму.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>1</span><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>3</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>. Какой формат используется в файлах счетчиков, задаваемых
командой counter ?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Номер счетчика - трафик*4GB + трафик. Просто в целый тип больше
4GB не влазит.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Например, строчка 00100 0000000021 3468801478 соответствует
счетчику номер 100 со значением 21*4 + 3=89Гб.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>1</span><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>4</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>. Можно ли ставить в конфиге не все звездочки в </span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>ACL</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>* в конце ACL можно вообще не ставить. То есть вполне рабочей
будет строка вида:</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>allow</span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'> </span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>user</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>15. </span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Как администратору смотреть общий (для всех пользователей)
суточный или месячный  трафик?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif";color:black'>countin 100/month M 1000000 *
</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif";color:black'>countin 101/day D 1000000 *</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif";color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>1</span><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>6</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>.</span><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>  </span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Как разрешить пользователям доступ к </span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>ICQ</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>, не
давая при этом доступа к любым сайтам?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>allow * [список своих сетей] 64.12.0.0/16,205.188.0.0/16 3190 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>deny * </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Но лучше использовать </span><span lang=EN-US style='font-size:
10.0pt;font-family:"Arial","sans-serif";color:black'>icqpr</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>17. </span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Как в 3proxy разрешить работу протокола IMAP для outlook?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Сделай tcppm для порта 143.  </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>18.
Почему не приходит почта при таком конфиге?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'> </span><span lang=EN-US style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>tcppm -i192.168.0.1 25 mail.infobox.ru 25 </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>smtpp </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Ты пытаешься на одном 25-ом порту запустить 2 разных сервиса.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>19. Есть сеть 10.10.1.0/24, для нее заведен счетчик: countin
&quot;60/ХХХ&quot; M 5000 * 10.10.1.0/24 * * *, требуется вести подсчет для
двух адресов из этой сети отдельно от основного. При этом, если основная сеть
уже выбрала свой трафик, у этих двух адресов доступ должен сохраняться в
пределах их собственных лимитов. </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Сделать первые два счетчика для выделенных адресов, затем дать
команду nocount</span><span lang=EN-US style='font-size:10.0pt;font-family:
"Arial","sans-serif";color:black'>in</span><span style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif";color:black'>, чтобы их трафик не попадал
в остальной.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>Правила countin и nocountin обрабатываются в порядке очереди до
первого правила nocountin/nocountout.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial","sans-serif";
color:black'>20. </span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>При авторизации </span><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>strong</span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'> </span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>периодически
при загрузке страниц появляются окна запроса логина-пароля. Как избавиться?</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>- Попробуйте после всех </span><span lang=EN-US style='font-size:
10.0pt;font-family:"Arial","sans-serif";color:black'>allow</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>
</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>поставить </span><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>deny</span><span
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'> *</span><span
style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";color:black'>.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>- Используйте опцию </span><span style='font-size:10.0pt;
font-family:"Arial","sans-serif";color:black'>-</span><span lang=EN-US
style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>n</span><span
lang=EN-US style='font-size:10.0pt;font-family:"Arial","sans-serif";color:black'>
</span><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>при запуске прокси.</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif";
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:"Arial CYR","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'>© 2006-2010 by Kurmaeff Halit
&lt;halit_at_mail_dot_ru&gt; </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span lang=EN-US style='font-size:10.0pt;
font-family:"Arial CYR","sans-serif"'> </span></p>

</div>

</body>

</html>

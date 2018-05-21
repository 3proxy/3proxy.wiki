<b>Instruction: compilation and launch 3proxy on MacOS:</b><br><br>
1. Download 3proxy-x.x.xx.tgz sources for Unix/Linux/Windows and documentation<br>
2. Unpack in Downloads ( /Users/*USER_NAME*/Downloads/3proxy )<br>
3. Open Application/Utilities/Terminal<br>
- `cd /Users/*USER_NAME*/Downloads/3proxy`
- `make -f Makefile.unix`
- `mkdir /Users/*USER_NAME*/3proxy`
- `mkdir /Users/*USER_NAME*/3proxy/logs`
- `mkdir /Users/*USER_NAME*/3proxy/stat`
- `cp src/3proxy /Users/*USER_NAME*/3proxy`
- `touch /Users/*USER_NAME*/3proxy/3proxy.cfg`

4. Next, configure the 3proxy.cfg ( /Users/*USER_NAME*/3proxy/3proxy.cfg )<br>
For more information on configuring, you can<br>
find file 3proxy.cfg.sample or<br>
HowTo http://3proxy.ru/howtor.asp and FAQ http://3proxy.ru/faqr.asp<br>

5. After everything is set up, run with the command<br>
- `/Users/*USER_NAME*/3proxy/3proxy /Users/*USER_NAME*/3proxy/3proxy.cfg`

6. After making sure that everything is working and configured properly, <br>
add first line in 3proxy.cfg ( /Users/*USER_NAME*/3proxy/3proxy.cfg )<br>
- `daemon`

<b>Optional. Script for autostart.</b><br>
1. In 3proxy programm folder ( /Users/*USER_NAME*/3proxy/ )<br>
create a file in a text editor and save it with the name 3proxy.sh<br>

file contents:
- `#!/bin/sh`<br>
`/Users/*USER_NAME*/3proxy/3proxy /Users/*USER_NAME*/3proxy/3proxy.cfg`

2. Next in Terminal:
- `chmod 755 /Users/*USER_NAME*/3proxy/3proxy.sh`

3. Open: System Preferences - Users and Groups - Select the current user - Login Items<br>
Click on the "+" and add file: /Users/*USER_NAME*/3proxy/3proxy.sh
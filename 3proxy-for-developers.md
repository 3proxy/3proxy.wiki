<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1251">
<meta name=Generator content="Microsoft Word 14 (filtered)">
<title>3proxy developer reference</title>

<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;}
@font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{margin:0cm;
	margin-bottom:.0001pt;
	font-size:12.0pt;
	font-family:"Times New Roman","serif";}
.MsoChpDefault
	{font-size:11.0pt;}
.MsoPapDefault
	{margin-bottom:10.0pt;
	line-height:115%;}
@page WordSection1
	{size:595.3pt 841.9pt;
	margin:2.0cm 42.5pt 2.0cm 3.0cm;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 ol
	{margin-bottom:0cm;}
ul
	{margin-bottom:0cm;}
-->
</style>

</head>

<body lang=RU>

<div class=WordSection1>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal align=center style='text-align:center'><span lang=EN-US
style='font-size:16.0pt'>3proxy developer reference</span></p>

<p class=MsoNormal align=center style='text-align:center'><span lang=EN-US
style='font-size:10.0pt'>$Id: devref.rtf,v 1.4 2008/01/24 08:44:57 vlad Exp $</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<ol style='margin-top:0cm' start=1 type=1>
 <li class=MsoNormal><b><span lang=EN-US>Understanding Internal 3proxy
     structure</span></b></li>
</ol>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>3proxy is implemented as multithread
application. Server model is implemented as “one connection – one thread”. It
means, for every client connection new thread is created. This model is
effective enough under Windows, because it allows it avoid thread creation on
asynchronous operations, yet under most POSIX systems this model can not be
considered as most efficient. It’s planned for (very far in future) release to
implement more efficient model, where single thread can serve few clients.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:18.0pt;text-indent:-18.0pt'><span
lang=EN-US>1.1<span style='font:7.0pt "Times New Roman"'>&nbsp; </span></span><span
lang=EN-US>main thread:</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>3proxy begins with main thread. This thread
parses configuration file and starts main loop.  During configuration file
parsing <i>struct extaparam conf;</i> structure is filled and service threads
are started.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Main loop cycle takes approximately 1
second and does these tasks:</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>re-reads configuration file, if necessary</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>performs scheduled tasks</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>monitors files (‘monitor’ command), approx. once
in a minute</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>rotates main logfile</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>dumps counters to file, approx. once in a minute</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>performs termination, if required</span></p>

<p class=MsoNormal style='margin-left:3.0pt'><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:3.0pt'><span lang=EN-US>It’s guaranteed
every configuration and schedule command is executed from the same thread.</span></p>

<p class=MsoNormal style='margin-left:3.0pt'><span lang=EN-US>Main thread is
implemented in <b>3proxy.c</b></span></p>

<p class=MsoNormal style='margin-left:3.0pt'><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:18.0pt;text-indent:-18.0pt'><span
lang=EN-US>1.2<span style='font:7.0pt "Times New Roman"'>&nbsp; </span></span><span
lang=EN-US>service thread</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Service threads are started immediately,
than service command (e.g. ‘proxy’ or ‘socks’) are found during configuration
file parsing. Each command creates new thread. Thread does these tasks:</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>parses service command arguments and fills ‘<i>struct
srvparam srv</i>’ structure with service configuration and ‘<i>struct
clientparam defparam</i>’ structure with default client configuration</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>initializes filters (filter_open)</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>creates and initializes listening service socket</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>enters into service loop</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>terminates filters (filter_close)</span></p>

<p class=MsoNormal style='margin-left:3.0pt'><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:3.0pt'><span lang=EN-US>service loop:</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>checks for configuration reload (approximately
every second), thread exits if configuration reloaded or 3proxy is in
terminating state.</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>accepts client connection and creates ‘<i>struct
clientparam newparam</i>’ structure with client configuration</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>creates/checks client filters (filter_client)</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>creates client thread with newly created ‘<i>struct
clientparam newparam</i>’</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>service threads are implemented in <b>proxymain.c</b></span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Please note: struct clientparam is freed
and filter_clear is executed from different (client) thread.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:18.0pt;text-indent:-18.0pt'><span
lang=EN-US>1.3<span style='font:7.0pt "Times New Roman"'>&nbsp; </span></span><span
lang=EN-US>client thread</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Client threads are started from service
thread. Client thread:</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>reads client request (except portmappers) with
authentication information and request headers (if any).</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>filters request (if any) with  filter_request</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>filters headers (if any) with filter_header_cli</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>performs authentication and authorization</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>established connection with server</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>sends request to server</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>filters server headers (if any)</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>maps client end server sockets to transmit data
between client and server</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>logs request. Global counters are also updated
on this operation</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>clears client filters (filter_clear)</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>frees <i>struct clientparam</i> data</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>in some point client thread may loop to
process few client requests from the same connection (e.g. HTTP ‘established’
connection in ‘proxy’).</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Socket mapping does:</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>caches data in internal client and server
buffers</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>delays data transmit to limit bandwidth</span></p>

<p class=MsoNormal style='margin-left:21.0pt;text-indent:-18.0pt'><span
lang=EN-US>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>performs data filtering (filter_data_cli / filter_data_srv)</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>client threads are implemented in <b>proxy.c</b>,
<b>socks.c</b>, <b>pop3p.c</b> etc.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<ol style='margin-top:0cm' start=2 type=1>
 <li class=MsoNormal><b><span lang=EN-US>Hacking into 3proxy code with plugins</span></b></li>
</ol>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>2.1 What is 3proxy plugin</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>3proxy plugin is any dynamic/shared
library. There is no specific requirement for plugin, actually you can load any
dynamic library with ‘plugin’ command. No linking with any libraries are
required. However, to interoperate with 3proxy dynamic library must have an
export function 3proxy may call to pass the structure with required
information.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>typedef int (*PLUGINFUNC) (struct
pluginlink *pluginlink, int argc, char** argv);</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>struct pluginlink</span></i><span
lang=EN-US> is a structure with export information, explained later, argc and
argv are argument counter and array of arguments of “plugin” command. Plugin
should report it’s status with integer return value. 0 is success, positive
value indicates non-recoverable error, 3proxy do not parse rest of
configuration and enters into termination state, negative value indicates
recoverable value, 3proxy logs warning (if possible). In case of C++, all
3proxy functions/structures must be extern “C”.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>All 3proxy structures/functions
descriptions are located in <b>structures.h</b></span></p>

<p class=MsoNormal style='margin-left:18.0pt'><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:18.0pt'><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>2.2 Understanding pluginlink structure</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Because there is no linking between 3proxy
and plugin, all 3proxy functions and structures are passed with pluginlink
structure. Pluginlink is actually a collection of pointers to 3proxy internal
structures and functions. Because pluginlink is constantly extending, you
should see it’s definitions in <b>structures.h</b>.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>most important are:</span></p>

<p class=MsoNormal><i><span lang=EN-US>&nbsp;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>struct symbol symbols;</span></i></p>

<p class=MsoNormal><span lang=EN-US>“symbols” is a kind of name/value  export
table, made as a list. It can be used by plugins to exchange information and
functions between plugins, e.g. to export functions from one plugin to another,
where pluginlink is useless, because it’s static. It’s quite simple:</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>struct symbol {</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            struct symbol *next;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            char * name;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            void * value;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>};</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>name – is a name of function or structure</span></p>

<p class=MsoNormal><span lang=EN-US>value – is it’s value.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>use pluginlink-&gt;fundbyname function to
lookup, e.g.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>anotherplugindata =
pluginlink-&gt;findbyname(“anotherplugindata”);</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>To export something from your plugin, add
your structure to this list.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>struct extparam *conf;</span></i></p>

<p class=MsoNormal><span lang=EN-US>pointer to conf structure, it holds all
current 3proxy configuration</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:18.0pt'><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>2.3 How to get control within plugin</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>There are few points you can get control
for your plugin, after it’s loaded with ‘plugin’ command.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:0cm;text-indent:0cm'><span lang=EN-US><span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>2.3.1 Adding configuration command processor
with struct command structure</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>A list of configuration file command,
available from 3proxy.cfg is extendable.  Each command is  defined by <i>struct
commands</i>:</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>struct commands {</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            struct commands *next;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            char * command;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            int (* handler)(int argc,
unsigned char ** argv);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            int minargs;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            int maxargs;    </span></i></p>

<p class=MsoNormal><i><span lang=EN-US>};</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>struct commands *next</span></i><span
lang=EN-US> - next element in list</span></p>

<p class=MsoNormal><i><span lang=EN-US>char * command</span></i><span
lang=EN-US> – command name</span></p>

<p class=MsoNormal><i><span lang=EN-US>int (* handler)(int argc, unsigned char
** argv)</span></i><span lang=EN-US> – command handler. It’s called than
‘command’ is found in configuration files, argc is a number of arguments,
counting command itself, argv is array of arguments.</span></p>

<p class=MsoNormal><i><span lang=EN-US>minargs</span></i><span lang=EN-US> –
minimum number of arguments command support (&gt;= 1)</span></p>

<p class=MsoNormal><i><span lang=EN-US>maxargs</span></i><span lang=EN-US> –
maximum number of arguments command support, 0 means infinity.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Handler return value of 0 indicates command
is successfully processed. Positive return value indicates non-recoverable
error, 3proxy enters termination state. Negative value indicates 3proxy to
continue to process command list, it makes it possible to set few handlers for
the same command.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>A list of the command is pointed by
pluginlinks-&gt;commandhandlers; you must insert you command after first one
(do not replace pluginlink-&gt;commandhandlers). It’s guaranteed at least 1
dummy command is always present.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Example:</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>int mycommandhandler(int argc, unsigned
char **argv);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>struct commands mycommand;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>&nbsp;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>mycommand.command = “mycommand”;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>mycommand.handler = mycommandhandler;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>mycommand.intargs = 1;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>mycommand.intargs = 2;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>mycommand.next =
pluginslinks-&gt;commandhandlers-&gt;next;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>pluginslink-&gt;commandhandlers-&gt;next
= &amp;mycommand;</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Adds processor for “mycommand” command with
zero on one arguments.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Adding configuration command is useful, if
your plugin expects configuration data.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:0cm;text-indent:0cm'><span lang=EN-US><span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>2.3.2 Adding authentication method with struct
auth</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>3proxy supports authentication and
authorization. Authentication process determines user account (for example by
username and password), authorization checks, if user account has a right to
access given resource and optionally establishes a connection, if required.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>‘auth’ command combines both authentication
and authorization method. It’s extandable with struct auth list:</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>struct auth {</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            struct auth *next;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            AUTHFUNC authenticate;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            AUTHFUNC authorize;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            char * desc;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>};</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>char * desc</span></i><span lang=EN-US>
– name of authentication/authorization method</span></p>

<p class=MsoNormal><i><span lang=EN-US>authenticate</span></i><span lang=EN-US>
– name of authentication function</span></p>

<p class=MsoNormal><i><span lang=EN-US>authorize</span></i><span lang=EN-US> –
name of authorization function</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>pluginlink-&gt;authfuncs points to list of
authenticataction structures. Like above, new structure must be inserted after
fiest one (or to the end of the list).</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>First, authentication is called, if
authentication indicates OK status (return value 0), authorization is called.
Normally, ‘checkACL’ (pluginlink-&gt;checkACL) is called as authorization
function to check user’s request matches to standard allow/deny rules. If for
some reason you need to avoid this check, you should call
pluginlink-&gt;alwaysauth to do some dirty job, like establishing outgoing
connection.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>typedef int (*AUTHFUNC)(struct
clientparam * param);</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>is both authentication and authorization
function. ‘struct clientparam’ holds all information about client connection,
including username (param-&gt;username) and password (param-&gt;password).</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Return value of 0 indicates successful
authentication/authorization, 1 and 3 – authorization failed (access denied),
use 3 in case you want to indicate access is explicitly denied and 3 in case there is no matching rule. 4,5,6,7,8 – authentication failed (e.g. username/password do not
match). 4 indicates username does not present in request and must be requested,
if possible. 5 indicates username found in request can not be found in user’s
database/list, 6,7,8 – username does not match password for different
authentication types. 10 – user exceeded some limits, e.g. traffic. You may use
some different code to indicate internal problems.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Example:</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>int myauthfunc(struct clientparam
*param);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>struct auth myauth;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>&nbsp;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myauth.desc = “myauth”;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myauth.authenticate = myauthfunc;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myauth.authorize =
pluginlink-&gt;checkACL;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myauth-&gt;next =
pluginlink-&gt;authfuncs-&gt;next;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>pluginlink-&gt;authfuncs-&gt;next =
&amp;myauth;</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Installs “myauthfunc” as authentication
function. There is no need to add ‘auth’ command processor for new
authentication type, it’s processed by standard ‘auth’ command processor.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:0cm;text-indent:0cm'><span lang=EN-US><span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>2.3.3 Adding scheduled functions</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Scheduled functions are described by this
structure:</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>typedef enum {NONE, MINUTELY, HOURLY,
DAILY, WEEKLY, MONTHLY, ANNUALLY, NEVER} ROTATION;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>&nbsp;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>struct schedule {</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            struct schedule *next;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            ROTATION type;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            void *data;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            int (*function)(void *);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            time_t start_time;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>};</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>int (*function)(void *)</span></i><span
lang=EN-US> – scheduled function</span></p>

<p class=MsoNormal><i><span lang=EN-US>void *data</span></i><span lang=EN-US> –
this pointer will be passed as an argument to scheduled functions</span></p>

<p class=MsoNormal><i><span lang=EN-US>ROTATION type</span></i><span
lang=EN-US> – defines how often function is called (once in a minute, hour,
etc). </span></p>

<p class=MsoNormal><i><span lang=EN-US>start_time</span></i><span lang=EN-US> –
time to begin using of scheduled function</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Scheduled functions are called every ‘type’
interval after start_time and also on reloading configuration and going to
termination state.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Schedule function return value of 1 means
function must be removed from the schedule. 3proxy doesn’t free struct
schedule.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Schedule list can be empty. Pointer to
schedule is pointed by <i>struct schedule ** schedule;</i> in pluginlink.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Example:</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>int myschedfunc(void * data);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>struct schedule myschedule;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>&nbsp;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myschedule.data = “somethinghere”;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myschedule.function = myschedfunc;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myschedule.type = MINUTELY;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myschedule.starttime = 0;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>myschedule.next =
*pluginlink-&gt;schedule;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>*pluginlink-&gt;schedule = myschedule;</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><u><span lang=EN-US>NOTE:</span></u><span lang=EN-US> time_t
is different for different compilers. Make sure to compile plugin and 3proxy
with same compiler.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:0cm;text-indent:0cm'><span lang=EN-US><span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>2.3.4 Filters API</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>3proxy has filters API, you can use, to
process client request and data flowing through proxy. It should be noted, that
currently 3proxy doesn’t provide filters with any useful data conversion, so,
it’s filter’s task to find data in data flow. In case filter modifies some
data, it’s filter’s task again to assure that everything’s fine. If you know
some filtering API like MILTER, you will find 3proxy filters very same.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>typedef enum {</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            PASS,</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            CONTINUE,</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            HANDLED,</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            REJECT,</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            REMOVE</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>} FILTER_ACTION;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>&nbsp;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>typedef void*               FILTER_OPEN(void
* idata, struct srvparam * param);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>typedef FILTER_ACTION      FILTER_CLIENT(void
*fo, struct clientparam * param, void** fc);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>typedef FILTER_ACTION      FILTER_BUFFER(void
*fc, struct clientparam * param, unsigned char ** buf_p, int * bufsize_p, int
offset, int * length_p);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>typedef void                 FILTER_CLOSE(void
*fo);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>&nbsp;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>struct filter {</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            struct filter * next;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            char * instance;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            void * data;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_OPEN *filter_open;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_CLIENT
*filter_client;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_BUFFER
*filter_request;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_BUFFER
*filter_header_cli;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_BUFFER
*filter_header_srv;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_BUFFER
*filter_data_cli;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_BUFFER
*filter_data_srv;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_CLOSE *filter_clear;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>            FILTER_CLOSE *filter_close;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>};</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>char * instance</span></i><span
lang=EN-US> – is some instance identifier. You can use it to find required
filter in the list. 3proxy itself doesn’t use this field.</span></p>

<p class=MsoNormal><i><span lang=EN-US>&nbsp;</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>void * data</span></i><span lang=EN-US>
– this parameter is passed to filter_open function.</span></p>

<p class=MsoNormal><span lang=EN-US>The rest are filtering functions. Section 1
explains where and then each filter is called. data should not be NULL.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>filter_open</span></i><span lang=EN-US>
must always be defined, if you want filter to be ever used. It’s called then
new service is created and is given “data” from struct filter and struct
srvparam (parsed service configuration). If filter_open for some filter returns
NULL, filter will not be used for this service. Non-NULL return value will be
used as “fo” parameter for every call to filter_client.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>filter_client</span></i><span
lang=EN-US> is called upon client connect (before any data is sent/received).
It’s good place to filter client by IP (and is not good place to filter it by
hostname, because this operation takes a long time, 3proxy will not be able to
accept new connection). fo is a data pointer received from filter_open, param –
newly created clientparam structure, fc is return parameter filter_open must
initialize, it will be used as an argument to FILTER_BUFFER functions. PASS
return value means this filter will be used for this client request. CONTINUE
says to install filters. On different values client connection is closed and no
client thread is created.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>filter_request, filter_header_cli, filter_header_srv,
filter_data_cli, filter_data_srv </span></i><span lang=EN-US>are used to
process request and data received from client and server.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>char ** buf_p</span></i><span
lang=EN-US> is a pointer to current buffer, <i>int * bufsize_p</i> is a pointer
to it’s size. In case you change some data and it doesn’t fit to current
buffer, you may allocate new buffer (with pluginlink-&gt;myalloc), copy data
from old buffer, free old buffer (with pluginlink-&gt;myfree) and set new
values for *<i>buf_p </i>and <i>*bufsize_p</i>.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>int * offset_p</span></i><span
lang=EN-US> offset of the new data in the buffer, <i>int * length_p</i> length
of all data in the buffer. You should filter only (*length_p - *offset_p)
characters starting from <i>(*buf_p + *offset_p)</i>.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>filter_clear </span></i><span
lang=EN-US>is called for each successfule filter_client and should be used to
free allocated resources</span></p>

<p class=MsoNormal><i><span lang=EN-US>filter_close</span></i><span lang=EN-US>
is called for each successful filter_open for the same reason</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>An example of filter API usage you can find
in PCREPlugin (see plugins/ PCREPlugin/ pcre_plugin.c).</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><u><span lang=EN-US>Note</span></u><span lang=EN-US>: if param-&gt;nooverwritefilter
is set for FILTER_BUFFER functions, filter may change data in the buffer, but
must not change data length. This flag may be set, if data size if already
known and is sent to the client. </span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:0cm;text-indent:0cm'><span lang=EN-US><span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>2.3.5 Replacing log functions, traffic counting
functions, bandwidth limitation functions</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>Log, traffic and bandwidth function can be
directly replaced in any over place. All functions may be replaced in conf
(pluginlink-&gt;conf-&gt;logfunc, pluginlink-&gt;conf-&gt;bandlimfunc,
pluginlink-&gt;conf-&gt;trafcountfunc).  In this case, these functions will be
used for services started after the changes are made. logfunc may also be
changed for struct srvparam (e.g. within filter_open), bandlimfunc and
trafcountfunc may be changed in struct clientparam for every client
individually (e.g. within filter_client).</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>typedef void (*LOGFUNC)(struct
clientparam * param, const unsigned char * test);</span></i></p>

<p class=MsoNormal><i><span lang=EN-US>typedef void (*TRAFCOUNTFUNC)(struct
clientparam * param); </span></i></p>

<p class=MsoNormal><i><span lang=EN-US>typedef unsigned (*BANDLIMFUNC)(struct
clientparam * param, unsigned nbytesin, unsigned nbytesout);</span></i></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-US>struct clientparam * param –</span></i><span
lang=EN-US> information about client request</span></p>

<p class=MsoNormal><i><span lang=EN-US>char * text</span></i><span lang=EN-US>
- text string (e.g. request)</span></p>

<p class=MsoNormal><i><span lang=EN-US>nbytesin, nbytesout</span></i><span
lang=EN-US> – number of bytes received from / send to server. bandlimfunc returns
delay in milliseconds.</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

</div>

</body>

</html>

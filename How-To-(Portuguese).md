<ul>
 <li> 3APA3A 3proxy minúsculo servidor proxy
 <br> Em construção, muito incompleta
 <ul>
<li> <A HREF="#COMPILE"> Compilação </A>
<ul>
<li> <A HREF="#MSVC"> Como compilar o 3proxy com o Visual C ++ </A>
<li> <A HREF="#INT"> Como compilar o 3proxy com o Intel C Compiler no Windows </A>
<li> <A HREF="#GCCWIN"> Como compilar o 3proxy com o GCC no Windows </A>
<li> <A HREF="#GCCUNIX"> Como compilar o 3proxy com o GCC no Unix / Linux </A>
<li> <A HREF="#CCCUNIX"> Como compilar o 3proxy com Compaq C Compiler em Unix / Linux </A>
</ ul>
<li> <A HREF="#INSTALL"> Instalação e remoção do servidor proxy </A>
<ul>
<li> <A HREF="#INSTNT"> Como instalar / remover o 3proxy no Windows NT / 2000 / XP </A>
<li> <A HREF="#INST95"> Como instalar / remover o 3proxy no Windows 95/98 / ME </A>
<li> <A HREF="#INSTUNIX"> Como instalar / remover o 3proxy no Unix / Linux </A>
</ ul>
<li> <A HREF="#SERVER"> Configuração do servidor </A>
<ul>
<li> <A HREF="#SAMPLE"> Onde encontrar o exemplo de configuração </A>
<li> <A HREF="#LOGGING"> Como configurar o registro </A>
<li> <A HREF="#LOGFORMAT"> Como configurar o formato de log </A>
<li> <A HREF="#LOGANALIZERS"> Como usar analizadores de log com o 3proxy </A>
<li> <A HREF="#LAUNCH"> Como iniciar qualquer serviço de proxy (HTTP, SOCKS etc) </A>
<li> <A HREF="#BIND"> Como vincular o serviço a uma interface e porta específica? </A>
<li> <A HREF="#AUTH"> Como limitar o acesso ao serviço </A>
<li> <A HREF="#USERS"> Como criar uma lista de usuários </A>
<li> <A HREF="#ACL"> Como limitar o acesso do usuário aos recursos </A>
<li> <A HREF="#REDIR"> Como gerenciar redirecionamentos </A>
<li> <A HREF="#ROUNDROBIN"> Como equilibrar o tráfego entre alguns canais externos? </A>
<li> <A HREF="#CHAIN"> Como gerenciar cadeias de proxy </A>
<li> <A HREF="#BANDLIM"> Como limitar a largura de banda </A>
<li> <A HREF="#TRAFLIM"> Como limitar o valor do tráfego </A>
<li> <A HREF="#NETLIST"> Como criar listas de rede </A>
<li> <a href="#NSCACHING"> Como configurar a resolução de nomes e o armazenamento em cache do DNS </a>
<li> <a href="#IPV6"> Como usar o IPv6 </a>
<li> <a href="#CONNBACK"> Como usar o recurso de conexão </a>
</ ul>
<li> <A HREF="#CLIENT"> Configuração do cliente </A>
<li> <A HREF="#ADMIN"> Administração e análise de informações </A>
<ul>
<li> <A HREF="#NEWVERSION"> Como obter a versão mais recente do 3proxy </A>
<li> <A HREF="#NTSERVICE"> Como controlar o serviço 3proxy no Windows NT / 2000 / XP </A>
<li> <A HREF="#ERRORS"> Referência dos códigos de erro de log </A>
</ ul>
<li> <A HREF="#QUEST"> Como fazer perguntas não em Como? </A>
 </ ul>
<br>
 <ul>
<hr>
<li> <A NAME="COMPILE"> Compilação </A>
<p>
<ul>
<li> <A NAME="MSVC"> Como compilar o 3proxy com o Visual C ++ </A>
<p>
Extraia os arquivos de código-fonte do 3proxy.tgz (com o WinZip ou outro utilitário).
Use o comando nmake / f Makefile.msvc
</ p>
<li> <A NAME="INTL"> Como compilar o 3proxy com o Intel C Compiler no Windows </A>
<p>
Veja <A HREF="#MSVC"> Como compilar o 3proxy com o Visual C ++ </A>
Use Makefile.intl em vez de Makefile.msvc
</ p>
<li> <A NAME="GCCWIN"> Como compilar o 3proxy com o GCC no Windows </A> </ li>
<p>
Extraia os arquivos de origem do 3proxy.tgz (por exemplo, com o comando tar -xzf 3proxy.tgz se você tiver o tar instalado)
Use make -f Makefile.win command.
Se você quiser usar a biblioteca Cygwin de emulação POSIX (normalmente você não deveria) - use make -f Makefile.unix.
Coisas específicas do Windows (como instalação como serviço) não estarão disponíveis se compiladas com a emulação do Cygwin.
</ p>
<li> <A NAME="GCCUNIX"> Como compilar o 3proxy com o GCC no Unix / Linux </A> </ li>
<p>
Usar
<pre>
make -f Makefile.Linux
</ pre>
para Linux ou Cygwin, Makefile.Solaris * (dependendo da versão do compilador) para Solaris
e Makefile.unix para diferentes SOs semelhantes a Unix. Em sistemas derivados BSD, faça
Certifique-se de usar o GNU make, às vezes ele é chamado de gmake em vez de make.
A compilação é testada em FreeBSD / i386, NetBSD / i386, OpenBSD / i386,
RH Linux / Alpha, Debian / i386, Gentoo / i386, Gentoo / PPC, Solaris / x86, mas você
não deve ter problemas em diferentes sistemas compatíveis com Solaris, BSD ou Linux.
Para sistemas diferentes, você pode ser obrigado a corrigir o Makefile ou até mesmo os códigos-fonte.
Se você quiser usar o suporte a ODBC, certifique-se de instalar o ODBC para unix, remova -DNOODBC
opção de opções de compilador makefile e adicionar biblioteca ODBC para variável de vinculador.
</ p>
</ ul>
<hr>
<li> <A NAME="CCCUNIX"> Como compilar o 3proxy com Compaq C Compiler em Unix / Linux </A> </ li>
<p>
Veja <A HREF="#GCCUNIX"> Como compilar o 3proxy com o GCC no Unix / Linux </A>, use o Makefile.ccc em vez do Makefile.unix.
</ p>
</ ul>
<hr>
<li> <A NAME="INSTALL"> Instalação e remoção do servidor proxy </A>
<p>
<ul>
<li> <A NAME="INSTNT"> Como instalar / remover o 3proxy no Windows NT / 2000 / XP </A>
<p>
Descompacte 3proxy.zip em qualquer diretório, por exemplo
c: \ Arquivos de programas \ 3proxy. Se necessário, crie um diretório para armazenar arquivos de log,
Fontes ODBC, etc. Crie 3proxy.cfg no diretório de instalação 3proxy (Veja <A HREF="#SERVER"> Configuração do servidor </A>).
Se você usa 3proxy antes de 0.6 Adicionar
<pre>
serviço
</ pre>
string em 3proxy.cfg. Agora, inicie o prompt de comando (cmd.exe).
Mude o diretório para a instalação do 3proxy e execute 3proxy.exe --install:
<pre
<h3>Porquê ... não funciona?</h3>

<p><i>P: Porque é que nada funciona?</i></p>
R: Um ficheiro de configuração é necessário.

<p><i>P: Porquê restricções (redirecionamentos, limites, etc) não funcionam?</i></p>
R: Muito provávelmente: 'auth none' ou não auth está ser usado. Para qualquer função básica ACL de 'iponly', 'nbname' ou 'strong' auths são necessárias. A sequencia de comandos pode ser invalida. Commandos são executados um de cada vez e 'proxy', 'tcppm', 'socks' ou qualquer outro comando têm de seguir um ficheiro valido de configuração. Invalidas sequencias de ACLs. Primeiro confirme que ACL é igual ao usado (excepto redirecionamentos internos, Ver Abaixo). Se o ACL contem pelo menos um registo o programa assumerá 'deny *'.

<p><i>P: Porquê que o 3proxy funciona como um serviço no Windows?</i></p>
Razões possíveis:
<ul>
<li>A ausência do ficheiro de configuração no comando 'service'. O comando é necessário para que o 3proxy.exe se torne num serviço de sistema nas versões superiores à 3proxy 0.5.2.
<li>Existe alguns caminhos relativos no ficheiro de configuração que incluí por exemplo ficheiros incluídos, ficheiros de registo (log), etc. Sempre utilize caminhos absolutos. Por exemplo $"c:\3proxy\networks.local" em vez de $networks.local. Para depuração remova 'service' e 'daemon', registe em stdout e tente executar o 3proxy apartir da linha de comandos
<li>A conta de SYSTEM poderá não ter previlégios de execução ou acesso aos ficheiros de configuração ou ficheiros de registo (log), etc.
<li>O ficheiro de configuração não está localizado no caminho normal (3proxy.cfg no mesmo directório 3proxy.exe). Para usar um ficheiro de configuração alternativo use
<pre>
3proxy --install full_path_to_configuration_file
</pre>
<li>o utilizador não têm direitos para instalar ou começar o serviço
<li>O serviço está instalado ou iniciado

</ul>

<p><A NAME="INTEXT"><i>P: Porquê é que os comandos internos ou externos não funcionam como expectável</i></A></li></p>
R: Verifique as suas expectativas primeiro.
Ambos os IPs internos e externos do são executados pelo 3proxy.
Esta é a opção de configuração na situação que o 3proxy está a correr com duas ou mais ligações: exemplo: LAN e WAN com diferentes IPs
<pre>
     Conneção LAN  +-------------+ Conneção Internet
LAN <-------------->| 3proxy host |<-------------------> INTERNET
                   ^+-------------+^
	           |               |
              IP Interno       IP Externo
</pre>
Se o 3proxy for usado no host com conexão única, tanto interno quanto
externos são geralmente mesmo IP.
<br> Interna deve existir e ser UP no momento em que o 3proxy é iniciado e
nunca deve ser desconectado / DOWN. Se esta interface é periodicamente
desconectado (por exemplo, link direto entre dois hosts), não especificar
endereço ou use 0.0.0.0 em vez disso. Nesse caso, se você tiver 2 ou mais
interfaces você deve usar firewall (preferencialmente) ou ACLs 3proxy para evitar
situação de proxy.
<br>
IP externo (se especificado) deve existir no momet 3proxy
serve solicitação do cliente. Se a interface externa não for especificada (ou 0.0.0.0),
sistema selecione IP externo. Pode ser possível acessar recursos internos
rede, para evitar isso use as ACLs. Além disso, o SOCKSv5 não suportará o BIND
operação, necessária para conexões de entrada (esta operação é muito raramente
implementado em clientes SOCKSv5 e geralmente não é necessário). No caso de
endereço dinâmico, não especificar externo ou usar externo 0.0.0.0 ou, se
endereço externo é necessário, crie um script para determinar
IP e salve-o no arquivo, e use "$ path_to_file" externo com o comando "monitor"
para recarregar automaticamente a configuração na mudança de endereço.

<p><i>P: Por que o log de ODBC não funciona?</i></p>
R: Verifique se você usa DSN do sistema.
Verifique se a solicitação da SQL é válida.
A melhor maneira de verificar é fazer log de arquivo ou stdout, obter solicitação SQL do arquivo de log ou console e executar essa solicitação manualmente.
No Unix, você também pode querer ajustar o parâmetro 'stacksize'.

<p> <i> P: Por que o IPv6 não funciona? </ i> </ p>
R: O proxy não pode acessar o destino diretamente pelo IPv6 se o cliente solicitar o endereço IPv4.
Para acessar o destino IPv6, o endereço IPv6 ou o nome do host deve ser usado na solicitação.
A melhor solução é habilitar a opção para resolver nomes de host via proxy no lado do cliente.
<p> <i> P: Por que o proxy falha no processamento de solicitações? </a> </ i> </ p>
<i> A: </ i> o tamanho padrão de stacksize pode ser insuficiente, se alguns plugins não padrão
  são usados ​​(por exemplo, PAM e ODBC no Linux) ou se compilados em algumas plataformas com
  valores definidos pelo sistema inválido (poucos versionds do FreeBSD em amd64).
  O problema pode ser resolvido com o comando 'stacksize' ou com a opção '-S' iniciando o 3proxy 0.8.4.


<p> <i> P: Por que a autenticação APOP / CRAM-MD5 não funciona com o proxy POP3? </ i> </ p>
R: Qualquer autenticação de desafio-resposta exige que o desafio seja transmitido do servidor. Pop3p não sabe qual servidor usar antes da autenticação, isso torna impossível obter desafio. Você pode criptografar suas comunicações POP3 com TLS (ou seja, stunnel) ou IPSec.

<h3> Redirecionamento para proxy local </ h3>

<p> <i> Q: O que é isso? </ i> </ p>
R: Ter controle baseado em solicitação e ter URLs e outros parâmetros específicos do protocolo a serem registrados.

<p> <i> Q: Quais são as restrições? </ i> </ p>
R: É difícil redirecionar serviços para portas não padrão; O Internet Explorer suporta somente o SOCKSv4 sem autenticação de senha (o Internet Explorer envia o nome de usuário, mas não a senha), pois somente a autenticação de senha em texto puro do SOCKSv5 é suportada.

<p> <i> Q: Quais são as vantagens? </ i> </ p>
R: Você precisa apenas configurar o proxy SOCKS nas configurações do navegador. Você pode usar o socksifier, ou seja, FreeCAP ou SocksCAP com o aplicativo que não reconhece o proxy.

<p> <i> Q: Como configurar? </ i> </ p>
R: Você deve especificar o proxy pai com o IP de 0.0.0.0 e a porta 0. Exemplos:
<pre>
auth iponly
permitir * * * 80,8080-8088
pai 1000 http 0.0.0.0 0
permitir * * * 80,8080-8088
#redirect portas 80 e 8080-8088 para o proxy HTTP local
A segunda permissão é necessária, porque as ACLs são verificadas
# duas vezes: primeira vez por meias e segundo por proxy HTTP.

permitir * * * 21,2121
pai 1000 ftp 0.0.0.0 0
permitir * * * 21,2121
#redirect portas 21 e 2121 para local
#ftp proxy


permitir *
#allow rest of connections diretamente

meias
#now deixa o servidor de meias para começar
</ pre>

<p> <i> P: Como isso afeta as diferentes regras da ACL? </ i> </ p>
R: Depois que as regras de redirecionamento locais são aplicadas novamente à solicitação em nível de protocolo. A regra de redirecionamento é ignorada. Isso torna possível redirecionar a solicitação novamente no proxy externo, dependendo da própria solicitação.
<pre>
<<<<<<< HEAD
allow * * * 80,8080-8088
parent 1000 http 0.0.0.0 0
#redirect http traffic to internal proxy

allow * * $c:\3proxy\local.nets 80,8080-8088
#allow direct access to local.nets networks
allow * * * 80,8080-8088
parent 1000 http proxy.3proxy.org 3128
#use parent caching proxy for rest of the networks

allow *
#allow direct connections for rest of socks
#requests
</pre>

<h3>Can I ...?</h3>

<p><i>Q: Is it possible to resolve names through parent proxy?</i></p>
A: Yes, use 'proxy', 'connect+', 'socks4+' or 'socks5+' as parent proxy type.
3proxy itself requires name resolutions for ACL checks, so, if it's impossible
to resolve names from 3proxy host, use
=======
permitir * * * 80,8080-8088
pai 1000 http 0.0.0.0 0
#redirect http tráfego para proxy interno

permitir * * $ c: \ 3proxy \ local.nets 80,8080-8088
#permite acesso direto a redes locais.nets
permitir * * * 80,8080-8088
pai 1000 http proxy.3proxy.ru 3128
# use proxy de cache pai para o resto das redes

permitir *
#permite conexões diretas para o resto das meias
#solicitações de
</ pre>

<h3> Posso ...? </ h3>

<p> <i> P: É possível resolver nomes através de proxy pai? </ i> </ p>
R: Sim, use 'proxy', 'connect +', 'socks4 +' ou 'socks5 +' como tipo de proxy pai.
3proxy em si requer resoluções de nomes para verificações de ACL, portanto, se for impossível
para resolver nomes do host 3proxy, use
>>>>>>> origin/master
<pre>
fakeresolve
</ pre>
comando. O Fakeresolve resolve qualquer nome para 127.0.0.2.


<p> <i> P: Posso usar o 3proxy como proxy FTP? </ i> </ p>
R: Existem dois tipos de proxy FTP suportados: suporte FTP sobre HTTP (conhecido como proxy FTP dentro do Internet Explorer, Mozilla e outros navegadores) e proxy FTP real (utilizável em clientes FTP distantes e diferentes). Ambos são suportados no 3proxy: primeiro um como parte do 'proxy' HTTP e o segundo como 'ftppr'.

<p> <i> P: Posso vincular qualquer serviço 3proxy a uma porta não padrão? </ i> </ p>
A: proxy -p8080

<h3> Por que então ...? </ h3>

<p> <i> P: Por que a contabilidade de tráfego está incompleta? É diferente para o que meu provedor (ou outro aplicativo de contabilidade) mostra para mim? </ I> </ p>
A: 3proxy contabiliza o tráfego em nível de protocolo. O provedor conta o canal ou o tráfego em nível de IP com cabeçalhos de rede e transporte. Além disso, o 3proxy não conta com resoluções, pings, floods, scans, etc. do DNS. 10% de diferença. É por isso que você deve ter 15% de reserva se usar o 3proxy para limitar seu tráfego. Se a diferença com o seu provedor estiver significativamente acima de 10%, você deve procurar tráfego evitando o servidor proxy, por exemplo, conexões através de NAT, tráfego originado do host com proxy instalado, tráfego de aplicativos de servidor, etc.

<p> <i> P: Por que a configuração é tão difícil e não intuitiva? </ i> </ p>
R: O formato de configuração é criado de uma maneira que é fácil de analisar e corresponde às estruturas internas do 3proxy. Além disso, há algumas coisas mais antigas para que a compatibilidade seja limpa na versão 3proxy. E por fim, acho que é fácil e intuitivo.

<p> <i> P: Por que o código é tão difícil e não intuitivo? </ i> </ p>
A: Primeiro, não sou programador. Em segundo lugar, o 3proxy foi 'prova de conceito' em resposta a algum post da conferência. A solicitação foi para escrever o servidor proxy em 100 linhas de código. A primeira versão do 3proxy tinha menos, com HTTP e

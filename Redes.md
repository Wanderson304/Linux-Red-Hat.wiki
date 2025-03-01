**Redes**

[Doc Networking](https://access.redhat.com/documentation/pt-br/red_hat_enterprise_linux/8/html-single/configuring_and_managing_networking/index) <br>

[Configurando IP estático no CentOS 8 com NMTUI](https://wit-it.com.br/tech/2021/10/14/configurando-ip-estatico-no-centos-8-com-nmtui/) <br>
[How to Restart Network Interface in Linux](https://www.cyberciti.biz/faq/linux-restart-network-interface/) <br>
[Como saber o Gateway da rede usando o console no Linux](https://devblog.drall.com.br/como-saber-o-gateway-da-rede-usando-o-console-no-linux) <br>
[How to Install netstat Command in Linux](https://www.tecmint.com/install-netstat-in-linux/) <br>
[Exemplos de comando Linux ip](https://www.cyberciti.biz/faq/linux-ip-command-examples-usage-syntax/) - [[Exibir informações de rede]] <br>

**Outros**

Exibir interfaces de rede <br>
_ifconfig -a_

Reiniciar placa de rede <br>
_systemctl restart NetworkManager_

Exibir gateway de cada rede do computador <br>
_netstat -nr_

Exibir se uma determinada porta esta sendo usada <br>
- netstat -nlp | grep [Port]

Exibir as portas que estão sendo usadas <br>
- netstat -tulpn | grep LISTEN 

Verificar se uma portas especifica está sendo usada<br>
- netstat -an | grep :161

Verificar programas ou serviços que estão aguardando Conexões <br>
- ss -tnlp 
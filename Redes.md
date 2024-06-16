**Redes**

[Doc Networking](https://access.redhat.com/documentation/pt-br/red_hat_enterprise_linux/8/html-single/configuring_and_managing_networking/index) <br>

[Configurando IP estático no CentOS 8 com NMTUI](https://wit-it.com.br/tech/2021/10/14/configurando-ip-estatico-no-centos-8-com-nmtui/) <br>
[How to Restart Network Interface in Linux](https://www.cyberciti.biz/faq/linux-restart-network-interface/) <br>
[Como saber o Gateway da rede usando o console no Linux](https://devblog.drall.com.br/como-saber-o-gateway-da-rede-usando-o-console-no-linux) <br>
[How to Install netstat Command in Linux](https://www.tecmint.com/install-netstat-in-linux/) <br>

**SELinux**

[An Introduction to SELinux Part 01](https://www.digitalocean.com/community/tutorials/an-introduction-to-selinux-on-centos-7-part-1-basic-concepts) <br>
[An Introduction to SELinux Part 02](https://www.digitalocean.com/community/tutorials/an-introduction-to-selinux-on-centos-7-part-2-files-and-processes) <br>
[An Introduction to SELinux Part 03](https://www.digitalocean.com/community/tutorials/an-introduction-to-selinux-on-centos-7-part-3-users) <br>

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

**Erros do dia a dia**

[[Error:]] [EDR: Yum error: "Error: No Matching Packages to list"](https://community.carbonblack.com/t5/Knowledge-Base/EDR-Yum-error-quot-Error-No-Matching-Packages-to-list-quot/ta-p/65418) <br>
[[Error:]] [Connection Refused”](https://kinsta.com/knowledgebase/ssh-connection-refused/) <br>
[[Error:]] [Error: Failed to add the host to the list of know hosts](https://stackoverflow.com/questions/17668283/failed-to-add-the-host-to-the-list-of-know-hosts)<br>
[[Error:]] [Failed to add the host to the list of know hosts](https://stackoverflow.com/questions/17668283/failed-to-add-the-host-to-the-list-of-know-hosts) <br>
[[Error:]] - [How To Fix the Authenticity of Host Can’t Be Established - 8 Methods](https://kinsta.com/knowledgebase/the-authenticity-of-host-cant-be-established/) <br>
[[Error:]]- [ssh: The authenticity of host 'hostname' can't be established](https://stackoverflow.com/questions/3663895/ssh-the-authenticity-of-host-hostname-cant-be-established) - [[desbilitar a opção de validar a key]] <br>
[[Error:]] - [Resolva “Este sistema não está registrado em um servidor de direitos”](https://cloudspinx.com/solve-this-system-is-not-registered-with-an-entitlement-server/) <br>
[[Error:]] - [Como corrigir SSH Client_loop: send disconnect: Broken pipe Error](https://www.tecmint.com/client_loop-send-disconnect-broken-pipe/) - Solução para desconta toda hora - [[TOP]]<br> 

[[Configurações adicionais:]] 

Execute o comando: ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no <br>
No arquivo /etc/ssh/ssh_config faça as seguintes alterações: <br>
 - liberará acessos a todos os hosts. deixando a linha Host *
 - StrictHostKeyChecking=no


**Gestão de Processos**

[Doc processos]() <br>
[Doc Sinais de kill](https://learn.microsoft.com/pt-br/training/modules/bash-introduction/5-exercise-terminate-process) - [[IMPORTANTE]] <br>

[Trabalhando com processos](https://www.udemy.com/course/terminal-linux-do-zero-ao-gerenciamento-de-redes/learn/lecture/8464802#overview) <br>
[Como Gerenciar e Listar Processos no Linux Usando os Comandos ps, top, htop e atop](https://www.hostinger.com.br/tutoriais/como-gerenciar-processos-no-linux-usando-linha-de-comando) <br>
[Gerenciamento de processos no Bash](https://caiosantesso.dev/bash-gerenciamento-de-processos/) <br>
[Como usar o ps, kill e nice para gerenciar processos no Linux](https://www.digitalocean.com/community/tutorials/how-to-use-ps-kill-and-nice-to-manage-processes-in-linux-pt) <br>

**Comandos**

Exbir os processos em execução <br>
- top

Exbir os processos e o caminho dos arquivos em execução <br>
- ps -ef

Exbir os processos em modo arvore <br>
- ps -ef --forest

Exbir informações de um processo <br>
- ps -p NumeroProceso

Filtrar os processo pelo nome do recurs/app/software<br>
- ps -ef | grep [NomeDoProcesso]

Exbir informações de um processo com pid, cpu e memoria<br>
- ps -p NumeroProceso -o pid,ppid,%cpu,%mem,command,stat

Matar um processo <br>
- kill -STOP [ID_Processo] <br>
ou <br>
- kill -9 [ID_Processo]


Exibir os processos parados <br>
- jobs

Retomar/iniciar todos os processos parados <br>
- fg

Retomar/iniciar um processos em especifico <br>
- fg NomedoProcesso

Retomar/iniciar em Background um processos em especifico <br>
id do processo na lista, após execução do comando jobs <br>
- bg IDdoProcesso

**Outros**

[Comando Kill: Como Matar Processos no Linux](https://www.hostinger.com.br/tutoriais/comando-kill-linux) <br>





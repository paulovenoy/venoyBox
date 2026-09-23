# ⚡ 74 Comandos Essenciais do Windows (CMD & PowerShell)

Guia completo e direto ao ponto com os comandos mais poderosos do prompt de comando e terminal para sysadmins, analistas de segurança da informação, suporte técnico e usuários avançados.

---

## 🌐 Rede & Conectividade

| Comando | Descrição / Utilidade |
| :--- | :--- |
| `ipconfig /all` | Exibe todas as configurações detalhadas de rede (IP, Gateway, DNS, MAC). |
| `ipconfig /flushdns` | Limpa o cache de resolução DNS do sistema operacional. |
| `ipconfig /release` & `ipconfig /renew` | Libera e renova o contrato de endereço IP via DHCP. |
| `ping -t <alvo>` | Testa a conectividade com envio contínuo de pacotes ICMP. |
| `tracert <alvo>` | Rastreia a rota e saltos até o destino de rede. |
| `pathping <alvo>` | Combina ping e traceroute fornecendo análise detalhada de perda por nó. |
| `netstat -ano` | Lista conexões de rede ativas com portas e PID do processo associado. |
| `nslookup <dominio>` | Consulta registros de servidores DNS para um domínio ou IP reverso. |
| `arp -a` | Exibe a tabela de mapeamento ARP (IP para endereço MAC físico). |
| `route print` | Exibe a tabela de roteamento de pacotes do Windows. |
| `netsh interface show interface` | Mostra os adaptadores de rede físicos e virtuais ativos. |
| `netsh wlan show profiles` | Lista todas as redes Wi-Fi salvas no computador. |
| `netsh wlan show profile name="NOME" key=clear` | Exibe a senha em texto claro de uma rede Wi-Fi salva. |
| `nbtstat -n` | Exibe nomes NetBIOS registrados localmente. |
| `getmac` | Obtém o endereço físico (MAC Address) dos adaptadores de rede. |

---

## 🛡️ Segurança, Usuários & Auditoria

| Comando | Descrição / Utilidade |
| :--- | :--- |
| `net user` | Lista todos os usuários locais cadastrados na máquina. |
| `net user <usuario>` | Detalha privilégios, último logon e políticas do usuário informado. |
| `net localgroup administrators` | Lista todos os usuários com privilégios de Administrador. |
| `net localgroup administrators <usuario> /add` | Adiciona um usuário ao grupo restrito de Administradores. |
| `whoami /all` | Informa dados de segurança completos: SID, privilégios e grupos do usuário atual. |
| `whoami /priv` | Lista privilégios e permissões de segurança ativas no token do processo. |
| `gpresult /r` | Exibe o Resumo da Política de Grupo (GPO) aplicada ao usuário/máquina. |
| `secedit /export /cfg backup.inf` | Exporta a configuração atual de diretivas locais de segurança. |
| `auditpol /get /category:*` | Consulta o status de auditoria de eventos do Windows. |
| `klist` | Lista tíquetes de autenticação Kerberos em cache na sessão atual. |
| `net share` | Lista todas as pastas e recursos compartilhados na rede local. |
| `net session` | Exibe as conexões e sessões ativas abertas de outras máquinas na rede. |

---

## 💻 Sistema, Diagnóstico & Hardware

| Comando | Descrição / Utilidade |
| :--- | :--- |
| `systeminfo` | Relatório abrangente: OS, Hotfixes instalados, memória, BIOS e placa-mãe. |
| `wmic bios get serialnumber` | Obtém o número de série da placa-mãe / máquina. |
| `wmic cpu get name,NumberOfCores,NumberOfLogicalProcessors` | Detalhes do processador e núcleos. |
| `wmic memorychip get capacity,speed,manufacturer` | Especificações e velocidade dos pentes de memória RAM. |
| `powercfg /batteryreport` | Gera relatório completo de saúde da bateria (para notebooks) em HTML. |
| `powercfg /energy` | Analisa a eficiência de energia e problemas de consumo do hardware. |
| `driverquery /v` | Lista todos os drivers de dispositivos instalados e seus status. |
| `hostname` | Exibe o nome de rede configurado para este computador. |
| `dxdiag /t relatorio.txt` | Exporta diagnóstico do DirectX e placa de vídeo em arquivo de texto. |

---

## ⚙️ Processos & Gerenciamento de Serviços

| Comando | Descrição / Utilidade |
| :--- | :--- |
| `tasklist` | Lista todos os processos em execução na memória. |
| `tasklist /v /fi "STATUS eq running"` | Filtra processos que estão ativamente em execução no momento. |
| `tasklist /m <dll>` | Descobre quais processos carregaram uma determinada DLL. |
| `taskkill /pid <PID> /f` | Força encerramento imediato de um processo pelo PID. |
| `taskkill /im <processo.exe> /f /t` | Encerra processo e toda sua árvore de subprocessos dependentes. |
| `sc query` | Lista o status de execução de todos os serviços do sistema. |
| `sc start <servico>` | Inicia um serviço específico do Windows via terminal. |
| `sc stop <servico>` | Encerra com segurança um serviço do Windows. |
| `sc config <servico> start= disabled` | Desativa permanentemente a inicialização automática de um serviço. |
| `schtasks /query /fo LIST /v` | Audita todas as tarefas agendadas no sistema operacional. |

---

## 📁 Discos, Arquivos & Integridade do Sistema

| Comando | Descrição / Utilidade |
| :--- | :--- |
| `sfc /scannow` | Verifica e repara arquivos essenciais do sistema corrompidos. |
| `dism /online /cleanup-image /restorehealth` | Repara a imagem de componentes do Windows via Windows Update. |
| `chkdsk C: /f /r` | Analisa o volume, corrige erros no sistema de arquivos e recupera setores defeituosos. |
| `diskpart` | Utilitário avançado de partição de discos e gerenciamento de volumes. |
| `wmic diskdrive get model,status,size` | Verifica a integridade SMART e modelo dos discos instalados. |
| `cipher /w:C:\caminho` | Sobrescreve com zeros o espaço não alocado para destruição segura de arquivos. |
| `compact /c /s /a /i /f C:\diretorio\*` | Aplica compactação nativa do NTFS economizando espaço em disco. |
| `fsutil fsinfo drives` | Lista todas as letras de unidades de disco presentes no computador. |
| `fsutil dirty query C:` | Verifica se o sistema operacional marcou o volume como inconsistente/sujo. |
| `robocopy <origem> <destino> /MIR /MT:16` | Cópia espelhada ultrarrápida com 16 threads paralelas de alta performance. |
| `attrib +h +s <arquivo>` | Define atributos de oculto e arquivo de sistema protegido. |
| `takeown /f <caminho> /r /d y` | Assume a propriedade administrativa de arquivos e pastas recursivamente. |
| `icacls <caminho> /grant administrators:F /t` | Concede privilégio de controle total a administradores recursivamente. |

---

## ⚡ Produtividade, Automação & Atalhos Úteis

| Comando | Descrição / Utilidade |
| :--- | :--- |
| `clip < arquivo.txt` | Copia o conteúdo direto de um arquivo para a área de transferência (Ctrl+V). |
| `shutdown /s /t 0` | Desliga o computador imediatamente sem contagem regressiva. |
| `shutdown /r /t 0` | Reinicia o computador imediatamente. |
| `shutdown /r /o /t 0` | Reinicia o sistema diretamente no menu de Opções Avançadas de Inicialização. |
| `cleanmgr /sageset:1` & `cleanmgr /sagerun:1` | Automatiza limpeza de disco profunda com configurações salvas. |
| `assoc` | Exibe e configura extensões de arquivos vinculadas a programas. |
| `ftype` | Mostra o tipo de arquivo e o comando de inicialização associado. |
| `where <executavel>` | Localiza o caminho exato de um executável referenciado no PATH. |
| `cls` | Limpa a tela do terminal. |
| `echo %PATH%` | Imprime as variáveis de ambiente registradas no PATH. |
| `set` | Lista todas as variáveis de ambiente ativas na sessão. |
| `winget search <app>` | Busca pacotes e softwares oficiais no repositório nativo do Windows. |
| `winget upgrade --all` | Atualiza automaticamente todos os programas instalados na máquina. |
| `tree /f /a` | Desenha a árvore completa de pastas e arquivos no terminal. |

---

💚 **Dica Pro:** Para executar a maioria das tarefas avançadas de rede, disco e permissões, sempre abra o Terminal como **Administrador** (`Win + X` -> *Terminal como Administrador*).

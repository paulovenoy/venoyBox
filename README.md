<div align="center">

<img src="./assets/banner.jpg" alt="VENOY TECH HUB BANNER" width="100%" style="border-radius: 12px; max-width: 850px; box-shadow: 0 8px 32px rgba(100, 255, 0, 0.25);" />

<br/><br/>

<img src="./assets/logo.png" alt="Venoy Studio Logo" width="110" />

# ⚡ VENOY TECH TOOLBOX & DEV CHEAT SHEET ⚡
### *O Arsenal Definitivo de Comandos, Otimizações, Segurança & Sysadmin*

<p align="center">
  <a href="https://instagram.com/paulovenoy"><img src="https://img.shields.io/badge/Instagram-@paulovenoy-00C853?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram Paulo Venoy" /></a>
  <a href="https://instagram.com/venoystudio"><img src="https://img.shields.io/badge/Studio-@venoystudio-2E7D32?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram Venoy Studio" /></a>
  <a href="#"><img src="https://img.shields.io/badge/Status-Ativo%20&%20Atualizado-00E676?style=for-the-badge&logo=git&logoColor=black" alt="Status" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-1B5E20?style=for-the-badge" alt="License" /></a>
</p>

<p align="center">
  <strong>Curadoria técnica de scripts, comandos essenciais de terminal, hardening, ativações, pós-instalação e utilitários de alta performance.</strong>
</p>

---

</div>

## 📌 Sumário Navegável

- [⚡ 74 Comandos Essenciais de CMD & Terminal](#-74-comandos-essenciais-de-cmd--terminal)
- [🪟 Windows & Office Toolkit](#-windows--office-toolkit)
- [🐧 Guia Supremo Fedora 44 KDE & Linux](#-guia-supremo-fedora-44-kde--linux)
- [🐙 Git & GitHub Pro Mastery](#-git--github-pro-mastery)
- [🐳 Docker & Containers Toolbox](#-docker--containers-toolbox)
- [🛡️ Segurança Cibernética, Hardening & Pentest](#️-segurança-cibernética-hardening--pentest)
- [🎬 Media Tools (yt-dlp & FFmpeg)](#-media-tools-yt-dlp--ffmpeg)
- [🖥️ Virtualização (VMware & Hyper-V)](#️-virtualização-vmware--hyper-v)
- [🌐 Tags de Idiomas BCP47 Windows LTSC](#-tags-de-idiomas-bcp47-windows-ltsc)
- [🎮 Emulação & Gaming](#-emulação--gaming)
- [📱 Redes Sociais & Contato](#-conecte-se-conosco)

---

## ⚡ 74 Comandos Essenciais de CMD & Terminal
> 📄 Acesse o arquivo completo: [`74 Comandos CMD.md`](./74%20Comandos%20CMD.md)

| Categoria | Comandos Chave | Objetivo Principal |
| :--- | :--- | :--- |
| 🌐 **Rede** | `ipconfig /flushdns`, `netstat -ano`, `tracert` | Diagnóstico de pacotes, rotas e conexões abertas |
| 🛡️ **Segurança** | `whoami /all`, `net user`, `gpresult /r` | Auditoria de privilégios, tokens e diretivas |
| ⚙️ **Processos** | `tasklist /v`, `taskkill /f /t /im`, `sc query` | Monitoramento e eliminação cirúrgica de tarefas |
| 📁 **Integridade** | `sfc /scannow`, `dism /online /cleanup-image`, `chkdsk` | Correção profunda de arquivos do SO corrompidos |
| ⚡ **Performance**| `winget upgrade --all`, `robocopy /MIR /MT:16`, `compact` | Automação e produtividade máxima de disco |

---

## 🪟 Windows & Office Toolkit
> 📄 Acesse o arquivo completo: [`Ativacao-Windows-Office.md`](./Ativacao-Windows-Office.md)

- 🟢 **Microsoft Activation Scripts (MAS)**: Ativação vitalícia HWID e permanente Ohook para Office via PowerShell:
  ```powershell
  irm https://massgrave.dev/get | iex
  ```
- 🟢 **Conversão para Windows 11 IoT Enterprise LTSC 2024**: Receba suporte estendido por **10 anos** (até 2034):
  ```cmd
  sc config licensemanager start= auto & net start licensemanager
  sc config wuauserv start= auto & net start wuauserv
  changepk.exe /ProductKey CGK42-GYN6Y-VD22B-BX98W-J8JXD
  ```
- 🟢 **Upgrade de Edição (Home para Pro)**:
  ```cmd
  changepk.exe /ProductKey VK7JG-NPHTM-C97JM-9MPGT-3V66T
  ```
- 🟢 **Restauração da Microsoft Store no LTSC**:
  ```powershell
  wsreset -i
  ```
- 🟢 **Desbloqueio do Plano de Energia Desempenho Máximo (Ultimate Performance)**:
  ```cmd
  powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
  ```

---

## 🐧 Guia Supremo Fedora 44 KDE & Linux
> 📄 Acesse o arquivo completo: [`GUIA FEDORA 44 KDE.md`](./GUIA%20FEDORA%2044%20KDE.md)

O guia definitivo de pós-instalação e tuning:
- 🟢 **Download Turbinado no DNF**: `max_parallel_downloads=10` e `fastestmirror=True`.
- 🟢 **Codecs Multimídia Completos**: RPM Fusion Free & Non-Free + aceleração gráfica VA-API (AMD/Intel).
- 🟢 **Flathub & Gamemode**: Suporte a Flatpaks nativo no Discover e Steam pronta para jogos de última geração.
- 🟢 **Dual-Boot Clock Fix**: Correção de discrepância de hora entre Windows e Linux com um único comando.

---

## 🐙 Git & GitHub Pro Mastery
> 📄 Acesse o arquivo completo: [`Git-GitHub-Pro-Mastery.md`](./Git-GitHub-Pro-Mastery.md)

- 🟢 Comandos essenciais de clonagem rasa (`--depth 1`) para downloads instantâneos.
- 🟢 Truques de **`git reflog`** para resgatar commits e branches que pareciam perdidos.
- 🟢 Aliases de alta velocidade para terminal.
- 🟢 Modos de descarte cirúrgico de alterações (`git restore .` e `git reset --soft HEAD~1`).

---

## 🐳 Docker & Containers Toolbox
> 📄 Acesse o arquivo completo: [`Docker-Dev-Toolbox.md`](./Docker-Dev-Toolbox.md)

- 🟢 Workflow rápido de contêineres e imagens.
- 🟢 Subida de infraestrutura com Docker Compose em segundo plano.
- 🟢 Comando definitivo de faxina para recuperar espaço em disco:
  ```bash
  docker system prune -a --volumes -f
  ```

---

## 🛡️ Segurança Cibernética, Hardening & Pentest
> 📄 Acesse os arquivos completos: [`Cybersecurity-Hardening-Pentest.md`](./Cybersecurity-Hardening-Pentest.md) e [`Comandos Kaspersky.md`](./Comandos%20Kaspersky.md)

- 🟢 Varredura de hosts e portas locais com Nmap (`-sV -sC`).
- 🟢 Análise forense de processos e portas de escuta suspeitas via PowerShell e Bash.
- 🟢 Validação de integridade de arquivos com hashes SHA-256.
- 🟢 Automação de varreduras via script de linha de comando (`avp.com`).

---

## 🎬 Media Tools (yt-dlp & FFmpeg)
> 📄 Acesse o arquivo completo: [`Media-Power-Tools-yt-dlp-ffmpeg.md`](./Media-Power-Tools-yt-dlp-ffmpeg.md)

- 🟢 Baixar vídeos em qualidade máxima sem limites ou propagandas:
  ```bash
  yt-dlp -f "bv*+ba/b" --merge-output-format mp4 "URL"
  ```
- 🟢 Extrair áudio direto em MP3 320kbps:
  ```bash
  yt-dlp -x --audio-format mp3 --audio-quality 0 "URL"
  ```
- 🟢 Conversões e cortes ultrarrápidos no FFmpeg sem perda de qualidade.

---

## 🖥️ Virtualização (VMware & Hyper-V)
> 📄 Acesse o arquivo completo: [`Virtualizacao-VMware-HyperV.md`](./Virtualizacao-VMware-HyperV.md)

- 🟢 VMware Workstation Pro gratuito oficial para uso pessoal.
- 🟢 Ativação do Hyper-V Tipo 1 nativo no Windows via terminal.
- 🟢 Otimizações de CPU e memória RAM para laboratórios de testes.

---

## 🌐 Tags de Idiomas BCP47 Windows LTSC
> 📄 Acesse a tabela: [`Tags-BCP47-Traducao-Windows-11-LTSC.md`](./Tags-BCP47-Traducao-Windows-11-LTSC.md)

Tabela completa com todos os códigos de internacionalização oficial para localização de imagens Windows (DISM / unattend).

---

## 🎮 Emulação & Gaming
> 📄 Acesse o arquivo: [`Emulacao-Gaming-Guide.md`](./Emulacao-Gaming-Guide.md)

- 🟢 Guia de configuração e links de referência para emuladores modernos (Ryujinx / Ryubing e DuckStation PS1).
- 🟢 Dicas para extrair 60+ FPS e renderização em 1440p/4K.

---

## 🏷️ Tags & Tópicos Recomendados para o Repositório

Para máxima indexação e relevância no GitHub, configure estas tags na seção **About** do seu repositório:

`windows-11` • `sysadmin` • `cheatsheet` • `powershell` • `cmd` • `bash` • `fedora` • `linux` • `docker` • `git` • `cybersecurity` • `ffmpeg` • `yt-dlp` • `performance` • `ltsc` • `developer-tools` • `curated-list` • `devops`

---

## 💚 Conecte-se Conosco!

Desenvolvido e mantido por **Paulo Venoy** e **Venoy Studio**. Siga para mais novidades, ferramentas e atualizações:

<p align="left">
  <a href="https://instagram.com/paulovenoy">
    <img src="https://img.shields.io/badge/Instagram-@paulovenoy-00C853?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram Paulo Venoy" />
  </a>
  &nbsp;&nbsp;
  <a href="https://instagram.com/venoystudio">
    <img src="https://img.shields.io/badge/Instagram-@venoystudio-2E7D32?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram Venoy Studio" />
  </a>
</p>

---

<div align="center">
  <sub>Distribuído sob licença MIT. Se este repositório te ajudou, não esqueça de deixar uma 🌟 no topo da página!</sub>
</div>

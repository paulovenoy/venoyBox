# ⚡ Windows & Office Toolkit • Ativação, Otimização e Conversão LTSC

Guia de manutenção, conversão de edições, licenciamento oficial e pós-instalação para Windows 10, Windows 11 e Microsoft Office.

---

## 🟢 1. Microsoft Activation Scripts (MAS)

O método open-source padrão da indústria para ativação de licenças digitais HWID (permanente vinculada à placa-mãe), Ohook (Office permanente) e KMS38.

### 🚀 Execução Direta via PowerShell
Abra o **PowerShell como Administrador** (`Win + X` -> *Terminal / PowerShell como Administrador*) e execute:

```powershell
irm https://massgrave.dev/get | iex
```

### 📋 Métodos Suportados:
- **HWID (Hardware ID)**: Ativação digital permanente para Windows 10 e 11. Não expira após formatação.
- **Ohook**: Ativação permanente para Office 2016 / 2019 / 2021 / 2024 / M365 Apps.
- **KMS38**: Ativação válida até o ano 2038 para Windows Server e edições Enterprise LTSC.

---

## 🟢 2. Conversão Windows 11 Enterprise LTSC ➡️ IoT Enterprise LTSC

A edição **Windows 11 IoT Enterprise LTSC 2024** recebe suporte oficial e atualizações da Microsoft por **10 anos** (até 2034), enquanto a LTSC normal recebe apenas 5 anos.

### 🛠️ Passo a Passo no Terminal (Admin):

```cmd
:: 1. Ativar serviços necessários
sc config licensemanager start= auto & net start licensemanager
sc config wuauserv start= auto & net start wuauserv

:: 2. Aplicar a chave da edição IoT Enterprise
changepk.exe /ProductKey CGK42-GYN6Y-VD22B-BX98W-J8JXD
```

Após executar, reinicie a máquina para que o Windows faça a transição de componentes.

### 🔑 Chaves GVLK Oficiais para Conversão de Edição LTSC:
- **IoT Enterprise LTSC**: `CGK42-GYN6Y-VD22B-BX98W-J8JXD`
- **IoT Enterprise LTSC Subscription**: `KBN8V-HFGQ4-MGXVD-347P6-PDQGT`
- **Enterprise LTSC Standard**: `M7XTQ-FN8P6-TTKYV-9D4CC-J462D`

---

## 🟢 3. Migração de Edições (Home ➡️ Pro / Pro for Workstations)

Troque a versão do Windows sem formatar nem reinstalar:

```cmd
changepk.exe /ProductKey VK7JG-NPHTM-C97JM-9MPGT-3V66T
```

### 🔑 Tabela de Chaves Genéricas de Mudança de Edição:
| Edição Alvo | Chave Genérica da Microsoft |
| :--- | :--- |
| **Windows 10/11 Pro** | `VK7JG-NPHTM-C97JM-9MPGT-3V66T` |
| **Windows 10/11 Pro for Workstations** | `DXG7C-N36C4-C4HTG-X4T3X-2YV77` |
| **Windows 10/11 Enterprise** | `XGVPP-NMH47-7TTHJ-W3FW7-8HV2C` |
| **Windows 10/11 Pro Education** | `8PTT6-RNW4C-6V7J2-C2D3X-MHBPB` |
| **Windows 10/11 Home** | `YTMG3-N6DKC-DKB77-7M9GH-8HVX7` |
| **Windows 10/11 Home Single Language** | `BT79Q-G7N6G-PGBYW-4YWX6-6F4BT` |

---

## 🟢 4. Restauração da Microsoft Store no Windows 11 LTSC

O Windows 11 LTSC vem por padrão sem bloatware e sem a loja de aplicativos. Caso precise dela:

1. Abra o **PowerShell como Administrador**.
2. Digite o comando nativo:
```powershell
wsreset -i
```
3. Aguarde cerca de 1 a 2 minutos enquanto o Windows baixa e instala a biblioteca nativa da Store em segundo plano.

---

## 🟢 5. Otimizações de Desempenho & Desbloqueio

### ⚡ Ativar Plano de Energia "Desempenho Máximo" (Ultimate Performance):
```cmd
powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
```

### 🛡️ Desativar UAC (Controle de Conta de Usuário) Completamente:
Execute no prompt de comando administrativo:
```cmd
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v EnableLUA /t REG_DWORD /d 0 /f
```
*(Reinicie o computador após aplicar)*. Para reativar, mude o valor final para `1`.

---

## 🟢 6. Repositório e ISOs Limpas Oficiais

- **Windows 11 Enterprise LTSC 2024 pt-BR**: [massgrave.dev/windows_ltsc_links](https://massgrave.dev/windows_ltsc_links)
- **Windows 11 Versão Atual (24H2/25H2)**: [massgrave.dev/windows_11_links](https://massgrave.dev/windows_11_links)
- **Windows 10 22H2**: [massgrave.dev/windows_10_links](https://massgrave.dev/windows_10_links)
- **Office 2024 / M365 Installer**: [gravesoft.dev/download_windows_office](https://gravesoft.dev/download_windows_office/office_c2r_links/)

# ⚡ Como Criar a Partição de Recuperação (WinRE) no Windows

Guia prático para reconstruir, formatar e reativar a partição de recuperação oficial do Windows 10 e 11 através do `diskpart` e `reagentc`.

---

## 🟢 1. Verificar Status Atual do WinRE

Abra o Prompt de Comando (CMD) ou PowerShell como **Administrador**:

```cmd
:: Verificar se a partição existe e se está ativa
reagentc /info

:: Desabilitar temporariamente para manutenção
reagentc /disable
```

---

## 🟢 2. Criação do Volume com Diskpart

Abra o utilitário de disco:
```cmd
diskpart
```

Dentro do prompt do `DISKPART>`:
```cmd
list disk
select disk 0
:: (Substitua 0 pelo número do disco principal onde está o Windows)

list partition
list volume
```

### 🔹 Para Discos com Tabela GPT (Padrão UEFI):
*(Verifique se há um `*` na coluna GPT no `list disk`)*

```cmd
create partition primary
format quick fs=ntfs label="Recovery"
set id="de94bba4-06d1-4d40-a16a-bfd50179d6ac"
gpt attributes=0x8000000000000001
```

### 🔹 Para Discos com Tabela MBR (BIOS Legacy):
```cmd
create partition primary id=27
set id=27
```

Confirmar criação e sair:
```cmd
list volume
exit
```

---

## 🟢 3. Reativar e Testar o Ambiente de Recuperação

Após copiar os arquivos de imagem de recuperação (`winre.wim`) para o caminho `C:\Windows\System32\Recovery\`:

```cmd
:: Reativa a partição de recuperação
reagentc /enable

:: Valida se o status retornou como 'Enabled'
reagentc /info
```

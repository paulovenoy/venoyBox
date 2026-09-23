# ⚡ Git & GitHub Pro Mastery • Cheat Sheet Definitivo

Comandos práticos, truques de produtividade, recuperação de commits perdidos e fluxo de trabalho profissional com Git e GitHub.

---

## 🟢 1. Configuração Inicial e Credenciais

```bash
# Configurar identidade global
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@dominio.com"

# Definir branch principal padrão como main
git config --global init.defaultBranch main

# Habilitar cores expressivas no terminal
git config --global color.ui auto

# Salvar credenciais no gerenciador seguro do Windows
git config --global credential.helper manager
```

---

## 🟢 2. Fluxo Diário e Produtividade

```bash
# Iniciar repositório local
git init

# Clonar com profundidade mínima (economiza tempo e banda em repositórios grandes)
git clone --depth 1 https://github.com/usuario/repo.git

# Adicionar arquivos e comitar com mensagem limpa
git add .
git commit -m "feat: implementa nova funcionalidade"

# Enviar para o repositório remoto
git push origin main
```

---

## 🟢 3. Gerenciamento de Branches & Stash

```bash
# Criar e alternar para uma nova branch imediatamente
git switch -c feature/nova-tela
# (ou no git tradicional: git checkout -b feature/nova-tela)

# Listar todas as branches locais e remotas
git branch -a

# Guardar alterações temporárias sem comitar (stash)
git stash save "alteracoes-em-progresso"

# Restaurar as alterações guardadas
git stash pop

# Deletar branch que já foi mergeada
git branch -d feature/nova-tela
```

---

## 🟢 4. Visualização de Logs & Histórico Avançado

```bash
# Gráfico visual limpo em linha única
git log --graph --oneline --decorate --all

# Ver quais arquivos foram alterados nos últimos commits
git log --stat -n 5

# Ver quem alterou cada linha de um arquivo específico
git blame caminho/do/arquivo.ext
```

---

## 🟢 5. Desfazer, Corrigir e Salvar o Dia (Emergency Fixes)

```bash
# Corrigir a mensagem ou arquivos do último commit (sem criar outro commit)
git add arquivo_esquecido.txt
git commit --amend --no-edit

# Desfazer o último commit mantendo todas as modificações nos arquivos
git reset --soft HEAD~1

# Descartar alterações não comitadas em um arquivo específico
git restore arquivo.txt

# Descartar todas as alterações não comitadas no projeto inteiro
git restore .

# Salva-vidas: recuperar um commit ou branch apagada por engano
git reflog
# Localize o hash do commit desejado no reflog e faça:
git checkout <commit_hash>
```

---

## 🟢 6. Aliases Recomendados para o seu `.gitconfig`

Adicione ao seu terminal para digitar menos e produzir o dobro:

```bash
git config --global alias.s "status -s"
git config --global alias.c "commit -m"
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

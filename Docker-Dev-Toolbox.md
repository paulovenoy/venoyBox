# ⚡ Docker & Container Dev Toolbox

Comandos essenciais e workflows práticos para Docker e Docker Compose, focados em desenvolvimento ágil e administração de ambientes.

---

## 🟢 1. Ciclo de Vida de Contêineres

```bash
# Rodar contêiner em background mapeando porta e volume
docker run -d --name meu-app -p 8080:80 -v $(pwd):/app nginx:alpine

# Listar contêineres ativos (adicione -a para ver parados)
docker ps

# Ver logs em tempo real com timestamp
docker logs -f --tail 100 meu-app

# Executar terminal bash interativo dentro do contêiner
docker exec -it meu-app sh

# Parar e remover contêiner
docker stop meu-app && docker rm meu-app
```

---

## 🟢 2. Gerenciamento de Imagens & Dockerfile

```bash
# Construir imagem a partir do Dockerfile atual com tag
docker build -t venoy/api:latest .

# Listar imagens armazenadas localmente
docker images

# Remover imagens não utilizadas / dangling
docker image prune -f
```

---

## 🟢 3. Docker Compose Rápido

```bash
# Subir toda a infraestrutura em segundo plano
docker compose up -d

# Ver status dos serviços orquestrados
docker compose ps

# Acompanhar logs de todos os serviços
docker compose logs -f

# Derrubar serviços removendo volumes e redes temporárias
docker compose down -v
```

---

## 🟢 4. Faxina Completa de Disco (Clean Up)

Recupere gigabytes de espaço ocupados por imagens órfãs, contêineres e volumes parados:

```bash
# Limpeza geral do Docker
docker system prune -a --volumes -f
```

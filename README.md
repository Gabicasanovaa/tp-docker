# TP Final – Docker Compose

Trabalho final de Docker (Professor Andrew – UNISANTA).

Este projeto contém:
- Um container **NGINX** com *imagem customizada* usando um `Dockerfile`
- Um container **Python HTTP Server** (`server.py`)
- Um arquivo `docker-compose.yml` que orquestra os dois serviços

---

## 📁 Estrutura

tp-docker/
├── site/
│ ├── index.html
│ └── Dockerfile
├── api/
│ └── server.py
└── docker-compose.yml


---

## 🚀 Como executar

```bash
docker compose up --build

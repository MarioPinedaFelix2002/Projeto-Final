[README.md](https://github.com/user-attachments/files/29521650/README.md)
# Assistente Inteligente para a Gestão do Conhecimento Interno

Projeto de licenciatura — Universidade Autónoma de Lisboa, 2026.

Sistema RAG (Retrieval-Augmented Generation) construído em Laravel 11
que permite consulta de documentos internos em linguagem natural.

## Início rápido

Ver **`INSTALACAO.md`** para instruções passo a passo.

Resumo:

```bash
cp .env.example .env
# editar OPENAI_API_KEY no .env com a chave OpenAI
docker compose up -d --build
docker compose exec php composer install
docker compose exec php php artisan key:generate
docker compose exec php php artisan migrate --seed
```

Aceder a http://localhost:8000 com `admin@assistente.local` / `admin1234`.

## Stack

- **Backend:** Laravel 11 (PHP 8.2)
- **Base de dados:** MySQL 8
- **Frontend:** Blade + Bootstrap 5
- **IA:** OpenAI (gpt-4o-mini + text-embedding-3-small)
- **Conteinerização:** Docker Compose

## Equipa

Cristiano · Mário · Ana · Tiago

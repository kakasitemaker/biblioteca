# Biblioteca

Projeto da API REST da biblioteca do campus desenvolvido para a Segunda Avaliacao (P2) da disciplina Laboratorio de Programacao Back End.

## Aluno

- Nome completo: Cauã Gouvea Dionisio
- Matricula: 202423645

## Links

- Repositorio GitHub: https://github.com/kakasitemaker/biblioteca
- Imagem Docker Hub: https://hub.docker.com/r/kakasitemaker/biblioteca-web

## Tecnologias

- Django
- Django REST Framework
- PostgreSQL 17
- Docker e Docker Compose

## Como executar

1. Clone o repositorio:

   ```bash
   git clone https://github.com/kakasitemaker/biblioteca.git
   cd biblioteca
   ```

2. Crie o arquivo de ambiente a partir do exemplo:

   ```bash
   cp .env.example .env
   ```

   No Windows PowerShell, use:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Suba os containers:

   ```bash
   docker compose up --build
   ```

4. Acesse a API em:

   - Livros: http://localhost:8000/api/livros/
   - Leitores: http://localhost:8000/api/leitores/
   - Emprestimos: http://localhost:8000/api/emprestimos/
   - Emprestimos ativos: http://localhost:8000/api/emprestimos/ativos/
   - Django Admin: http://localhost:8000/admin/

## Executar com a imagem do Docker Hub

```bash
docker pull kakasitemaker/biblioteca-web:v1
```

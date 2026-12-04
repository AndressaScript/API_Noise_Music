# NOISE — Frontend React (`MusicBank`)

Frontend em **React + TypeScript + Vite + Tailwind CSS** inspirado na arquitetura do projeto **Plot** e integrado à **MusicBank.WebAPI**, com a identidade visual **NOISE**.

## Como rodar no VS Code

### 1. Iniciar a API (.NET WebAPI)
Na pasta raiz (`MusicBank.WebAPI-main`), certifique-se de ter executado o script `MusicBankDatabase.sql` no SQL Server / LocalDB e inicie a API:

```powershell
dotnet run --launch-profile https
```

A API ficará disponível em `https://localhost:7148` (e o proxy do Vite redireciona `/api` automaticamente para ela).

### 2. Iniciar o Frontend (NOISE React)
Abra um novo terminal na pasta `noise-react` e execute:

```powershell
npm.cmd install
npm.cmd run dev
```

Acesse: **http://localhost:3000** (porta configurada para o CORS da `MusicBank.WebAPI`).

## Rotas Principais

- `/home` — Banner principal NOISE, busca, filtro por gênero, destaque e catálogo completo
- `/login` — Login e cadastro de conta (`ana@email.com` / `admin123` para Admin padrão do SQL)
- `/detalhes/:id` — Detalhes da música com player embutido de clipe (YouTube)
- `/musicas` — CRUD completo de músicas e gêneros musicais (requer login)
- `/perfil` — Edição dos dados do usuário autenticado (requer login)
- `/usuarios` — Gerenciamento de usuários (exclusivo para `Admin`)

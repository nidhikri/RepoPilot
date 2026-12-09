# RepoPilot

RepoPilot is an AI-powered GitHub repository exploration application. It uses Next.js, Spring Boot, GitHub OAuth, PostgreSQL with pgvector, and Google's Gemini Developer API through Spring AI.

## Stack

- Frontend: Next.js / React
- Backend: Java 17 / Spring Boot
- AI chat: Gemini (`gemini-2.5-flash` by default)
- Embeddings: Gemini `text-embedding-001` (768 dimensions)
- Vector storage: PostgreSQL + pgvector
- Authentication: GitHub OAuth2

## Prerequisites

- Java 17 JDK
- Node.js 20+
- Docker Desktop
- GitHub account
- Google AI Studio API key

## 1. Configure Gemini

Create a Gemini API key in [Google AI Studio](https://aistudio.google.com/).

The backend reads `GEMINI_API_KEY`. It does not require an Gemini API key or Gemini billing.

For PowerShell (current terminal session):

```powershell
$env:GEMINI_API_KEY="your_gemini_api_key"
```

Optional model overrides:

```powershell
$env:GEMINI_CHAT_MODEL="gemini-2.5-flash"
$env:GEMINI_EMBEDDING_MODEL="gemini-embedding-001"
```

The availability and free quota of Gemini models depend on your Google AI Studio project, region, and current Google terms/limits. Check the AI Studio usage page before indexing large repositories. Gemini Pro consumer subscription does not itself grant API quota.

## 2. Configure GitHub OAuth

Create a GitHub OAuth App in GitHub Developer Settings.

For local development:
- Homepage URL: `http://localhost:3000`
- Authorization callback URL: `http://localhost:8080/login/oauth2/code/github`

Set these in PowerShell:

```powershell
$env:GITHUB_CLIENT_ID="your_github_oauth_client_id"
$env:GITHUB_CLIENT_SECRET="your_github_oauth_client_secret"
```

The application requests `read:user`, `user:email`, and `repo` scopes so it can list and read repositories the user authorizes.

## 3. Configure token encryption

Generate a long random password and a 32-character hexadecimal salt. Keep both private and stable; changing them can prevent the app from decrypting previously stored GitHub tokens.

PowerShell example to generate a random salt:

```powershell
-join ((1..16 | ForEach-Object { '{0:x2}' -f (Get-Random -Maximum 256) }))
```

Set the values:

```powershell
$env:TOKEN_ENCRYPTOR_PASSWORD="use-a-long-random-secret"
$env:TOKEN_ENCRYPTOR_SALT="replace_with_32_hex_characters"
```

## 4. Start PostgreSQL + pgvector

From the project root:

```powershell
docker compose up -d
docker compose ps
```

PostgreSQL is exposed on host port `5433`; inside Docker it listens on `5432`.

Database defaults for local development:
- Database: `repopilot`
- Username: `postgres`
- Password: `postgres`

These defaults are for local development only. Use strong secrets in deployment.

## 5. Start the backend

Open a PowerShell terminal:

```powershell
cd backend
.\mvnw.cmd -version
.\mvnw.cmd spring-boot:run
```

Backend base URL: `http://localhost:8080`.

## 6. Start the frontend

Open a second terminal:

```powershell
cd client
Copy-Item .env.local.example .env.local
npm install
npm run dev
```

Open `http://localhost:3000`.

## Environment variables summary

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Gemini chat and embedding API |
| `GITHUB_CLIENT_ID` | GitHub OAuth app identifier |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth app secret |
| `TOKEN_ENCRYPTOR_PASSWORD` | Encrypts stored GitHub access tokens |
| `TOKEN_ENCRYPTOR_SALT` | Salt for token encryption |
| `NEXT_PUBLIC_API_BASE_URL` | Browser-visible backend URL |

## Important notes

- Never commit `.env`, `.env.local`, API keys, OAuth secrets, or encryption secrets.
- The Gemini Pro subscription and Gemini Developer API are separate products. API free-tier availability and limits are not guaranteed by the consumer subscription.
- The Google embedding model used here returns 768-dimensional vectors. The pgvector dimension is configured to match.
- If you previously created a `vector_store` table with a different embedding dimension, the schema must be migrated/recreated before mixing models. Do not drop a database volume unless you have backed up data and explicitly intend to erase it.
- This package has been updated for Gemini and Java 17, but it still needs to be built and run in your local environment. Dependency resolution and live OAuth / Gemini calls must be verified on your machine.

## Deployment

Deploy the backend and frontend as separate services. Configure the same environment variables in the hosting provider's secret settings, update:
- `FRONTEND_URL`
- `CORS_ALLOWED_ORIGINS`
- `NEXT_PUBLIC_API_BASE_URL`
- `GITHUB_REDIRECT_URI`

The GitHub OAuth callback URL must exactly match the deployed backend callback URL. Use managed PostgreSQL with pgvector for production and persist encryption secrets across deployments.

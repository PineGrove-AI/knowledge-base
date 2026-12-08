# PineGrove Knowledge Base

Docker images of PineGrove's knowledge base, which stores documents and searches them by meaning and by keyword.
This repository has no source code. The images are on the [releases page](../../releases).

| Image | What it is |
|---|---|
| `ghcr.io/pinegrove-ai/pinegrove-app-knowledge-base` | The API, on port 5259 |
| `ghcr.io/pinegrove-ai/pinegrove-app-knowledge-base-web` | The web app, on port 3004 |

They run on linux/amd64 and linux/arm64 (v0.53.0 on amd64 only) and can be downloaded without a login. Each
release gives the images' digests: use them to be sure you always run the same build. There is no `latest`.

## What it needs

- PostgreSQL with the pgvector extension
- S3-compatible storage, such as SeaweedFS
- An OpenAI-compatible API with an embedding model, and optionally a reranker
- Optionally Docling, to read PDF and Office files

It is configured with environment variables: `KB_DATABASE_CONNECTION_STRING`, `KB_STORAGE_*`, `MODELS_*`,
`PINEGROVE_*` and `DOCLING_BASE_URL` for the API, and `VITE_*` for the web app.
[PxWeb with AI search](https://github.com/PineGrove-AI/pxweb-ai-search) runs it this way, in
`deploy/docker-compose.yml`.

**With `PINEGROVE_AUTH_MODE=single-tenant` there is no sign-in: anyone who can reach the API or the web app can
use it.** Keep them on a private network.

## Licence

The images are free to run under Pinegrove ApS's terms in [LICENSE](LICENSE). They contain open-source
components under their own licences: each release lists them, with their licence texts, in
`THIRD-PARTY-NOTICES.txt`.

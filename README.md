# brAIn.gAIm

Scroll, learn, play — your own notes turned into a feed of short videos and mini-games.

## About

brAIn.gAIm is a learning app that feels like a social video feed. Instead of re-reading lecture notes, you upload your study material and the app generates short videos and small AI-written mini-games from it, mixing them into an endless scroll. It tackles the problem that studying is boring and passive: by wrapping your own content in something as easy to pick up as a feed, revision becomes a habit rather than a chore.

## Architecture

- **frontend/** — the web client: a vertical feed that interleaves videos with sandboxed mini-games, plus a game hub, study-project uploads and an avatar wardrobe. Built with Angular and served through nginx.
- **backend/** — the API behind the app: accounts and auth, the personalised feed, game generation and scoring, and metadata storage. Written in Python with FastAPI, SQLAlchemy and PostgreSQL, using an LLM service to author the games.
- **cdn/** — a small file-delivery service that stores uploaded videos, audio, models and scripts in S3-compatible storage and streams them back with range requests and caching. Written in Go.
- **infra/** — Docker Compose setups for everything the services depend on: PostgreSQL, RustFS object storage, Piper text-to-speech, a local llama.cpp language model and a Glances monitor, plus a stack that runs the whole prototype.
- **slides/** — the hackathon presentation deck, written in Markdown and Vue components with Slidev.

## Getting started

You need Docker with Compose. The whole stack runs from the infra folder:

1. `cd infra`
2. `docker compose up -d` — this builds and starts the databases, storage, speech and language-model services, the CDN, backend and frontend, and a one-off job that creates a demo user and loads the games. The first start downloads a language model of roughly 1 GB, so give it a few minutes.
3. Open the app at http://localhost:8080 and log in as `braingain` with password `braingain`.
4. The API docs are at http://localhost:3000/docs, and the CDN answers on port 8081.

To work on a single service, see the README inside its folder. The slides run with `npm install` and `npm run dev` in `slides/`.

## Team & credits

Built by team brAIn.gAIm at Hackathon Fulda 2026 — see the original organisation at https://github.com/brAIn-gAIm.

## My role

**Frontend Engineering**

- Built the video upload feature (Angular/TypeScript): upload page, file validation, and upload to the CDN and backend, with unit tests
- Added a Wordle mini-game to the game hub
- Fixed an issue blocking large video uploads

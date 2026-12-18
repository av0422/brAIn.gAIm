# brAIn.gAIm

brAIn.gAIm is a short-video learning feed in the style of TikTok. Users scroll through videos matching their interests, and every few videos a short interactive JavaScript mini-game or quiz appears in the feed. The Angular frontend serves the feed, a game hub with leaderboards, study projects with file uploads, and a customizable zombie avatar. The FastAPI backend handles auth, the feed, game rounds and storage on PostgreSQL. The infra repo contains the Docker Compose stacks (PostgreSQL, S3-compatible storage, text-to-speech, LLM serving, monitoring) that run the full prototype locally.

Built at **[HACKATHON NAME, DATE]**.

## Repository layout

This monorepo combines three repositories with their full commit history preserved:

| Folder | Original repository |
| --- | --- |
| [`backend/`](backend/) | https://github.com/brAIn-gAIm/Backend |
| [`frontend/`](frontend/) | https://github.com/brAIn-gAIm/Frontend |
| [`infra/`](infra/) | https://github.com/brAIn-gAIm/Infra |

Original GitHub organisation: https://github.com/brAIn-gAIm

## Team

Contributors across the three repositories (names as in the commit history; GitHub username where it could be determined from the history):

- Avantika Ajit (av0422)
- Khushi Shah (khushis142)
- Moritz Bengel (RealPotatoe)
- Maximilian Reiter
- Maik Jökel
- Swaggeroo
- Justin Troemel
- Jo (charging1948)
- casuallymax

## My contribution

_TODO: describe what I worked on._

# FeedbackApp

FeedbackApp helps the site owner collect feedback from colleagues, spot recurring themes, and decide what to keep doing or change. The API currently serves a sample weather forecast. Check the implementation before assuming feedback submission, storage, or review is available.

## Working in this repository

- Read [README.md](README.md) for local setup and the project reference diagram.
- For API changes, follow [backend/AGENTS.md](backend/AGENTS.md). For website changes, follow [frontend/AGENTS.md](frontend/AGENTS.md). Read both when changing an API contract used by the website.
- Keep edits focused on the request. Preserve unrelated staged and unstaged work, including file moves.
- Treat feedback as private. Use fictional examples in tests and documentation. Keep feedback text, identifying details, and secrets out of logs and source control. Avoid promising anonymity unless the implementation supports it.

## Before finishing

- Run the relevant checks for each area you changed. Report what you verified and any checks you could not run.
- If project paths or references change, check the solution, Dockerfile, and root `compose.yaml` together. Run `docker compose config --quiet` from the repository root to validate Compose configuration. Use `docker compose build` to verify image build changes.
- Update the README when setup, sample requests, or the dependency diagram changes.

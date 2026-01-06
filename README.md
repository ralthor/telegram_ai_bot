# Telegram AI bot

## Deployment overview
This repository is deployed via GitHub Actions on every push to `main`. The workflow builds a Docker image, pushes it to GHCR, and deploys only this bot by SSHing into the VM and running `docker compose` **from the bot directory only**.

The compose stack uses `IMAGE_TAG` for the image reference so you can roll back to any previously built image without impacting other services on the VM.

## Runtime configuration
The bot reads configuration from a `.env` file in the bot directory on the VM. The CI/CD workflows write this file at deploy time using GitHub Secrets. A `.env.example` file is included in the repo for reference.

Runtime keys:
- `OPENAI_API_KEY`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_BOT_ALLOWED_USERS` (comma-separated list of Telegram user IDs)
- `TELEGRAM_BOT_PASSWORD`

## Required GitHub Secrets
### A) VM/SSH secrets
- `SSH_HOST` — VM hostname or IP (e.g., `203.0.113.10`)
- `SSH_USER` — SSH username for the deploy user (e.g., `deploy`)
- `SSH_PRIVATE_KEY` — private key for SSH auth (PEM format)
- `BOT_DEPLOY_PATH` — absolute path to the bot directory on the VM (e.g., `/srv/telegram_ai_bot`)
> Note: SSH password auth is intentionally not supported; only key-based auth is used.

### B) Registry secrets
- `IMAGE_REPO` — full image repository (e.g., `ghcr.io/owner/telegram_ai_bot`)
- `REGISTRY_USERNAME` — registry username (e.g., `owner`)
- `REGISTRY_PASSWORD` — registry token or password (for GHCR, use a PAT with `read:packages` and `write:packages`)

### C) App runtime secrets
- `OPENAI_API_KEY` — OpenAI API key
- `TELEGRAM_BOT_TOKEN` — Telegram bot token
- `TELEGRAM_BOT_ALLOWED_USERS` — comma-separated list of Telegram user IDs
- `TELEGRAM_BOT_PASSWORD` — reserved/unused password value

## Rollback
Use the **Rollback** workflow in GitHub Actions and provide `IMAGE_TAG` (a commit SHA tag). The deploy workflow prints the deployed tag in logs as `Deployed IMAGE_TAG=<sha>` for easy copy/paste.

## Bot directory path configuration
The workflows use `BOT_DEPLOY_PATH` to change into the bot directory before running any `docker compose` commands. This ensures other compose stacks on the VM are not affected.

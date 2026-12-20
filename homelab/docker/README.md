# Docker (DD-Docker)

Ubuntu host running containers via Docker Compose. Each service lives in its own folder.

| Stack | Port(s) | Notes |
|-------|---------|-------|
| [pihole](pihole/) | 53, 80 | Primary DNS for all clients |
| [open-webui](open-webui/) | 3000 | Front end for the Ollama VM |

## Deploying a stack

```bash
cd docker/<stack>
cp .env.example .env    # then fill in real values
docker compose up -d
```

## Rules

- Real `.env` files stay on the host only (gitignored).
- Persistent data goes in named volumes or `./data/` (gitignored).
- Pin image tags once a stack is stable.

# actions-hero

HTTP API for dispatching and tracking GitHub Actions workflows from platform self-service actions.

## Getting Started

```bash
npm install
npm start
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GITHUB_TOKEN` | Token used to call the GitHub API | Yes |
| `PORT` | HTTP port (default: 3004) | No |

## API

- `POST /workflows/dispatch` — Queue a workflow run (`workflow`, `ref`, optional `inputs`)
- `GET /workflows/:id` — Get workflow run status
- `GET /health` — Liveness check

# Interview Agent - BFF

NestJS Backend-for-Frontend for the AI Interview Practice System. Validates uploads, normalizes resume sections, owns the frontend API contract, and proxies streaming interview traffic to the LangGraph runtime.

## Architecture

The BFF sits between the Vue frontend and the Python LangGraph runtime:

```
Frontend (Vue 3) → BFF (NestJS) → LangGraph Runtime (Python)
```

### Modules

| Module | Path | Responsibility |
|--------|------|----------------|
| Auth | `src/modules/auth/` | Demo authentication with basic auth |
| Resume | `src/modules/resume/` | Resume upload validation, Markdown parsing, skill extraction |
| Agent | `src/modules/agent/` | Interview start contract, SSE proxy to LangGraph runtime, outcome retrieval |

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/resume/upload` | Upload and parse resume |
| `POST` | `/api/agents/interview-agent/stream` | Proxy streaming interview to LangGraph |
| `GET` | `/api/interviews/:threadId/report/status` | Get report generation status |
| `GET` | `/api/interviews/:threadId/report/markdown` | Get generated report |
| `POST` | `/api/interviews/:threadId/report/read` | Mark report as read |
| `POST` | `/api/interviews/:threadId/feedback` | Submit interview feedback |

## Configuration

Environment variables (defaults defined in `src/config.ts`):

```env
PORT=3000
AGENT_RUNTIME_PROVIDER=python         # python (default) or mastra (archived)
MASTRA_BASE_URL=http://localhost:4111
PY_AGENT_BASE_URL=http://localhost:8011
RESUME_MAX_FILE_SIZE_BYTES=2097152
DEMO_USERNAME=demo
DEMO_PASSWORD=demo123
```

## Development

```bash
npm install
npm run start:dev       # Start with ts-node (port 3000)
npm test                # Run unit tests
npm run test:coverage   # Run tests with coverage (95% threshold)
npm run build           # Compile TypeScript
npm start               # Start compiled JS
```

## Docker

```bash
docker build -t interview-agent-bff .
docker run -p 3000:3000 --env-file .env interview-agent-bff
```

## Sibling Repositories

| Repository | Description |
|------------|-------------|
| [Interview Agent - Frontend](https://github.com/TobeNext/interview-agent-frontend) | Vue 3 frontend application |
| [Interview Agent - Langgraph](https://github.com/TobeNext/interview-agent-langgraph) | Python LangGraph interview runtime |
| [Interview Agent - Mastra](https://github.com/TobeNext/interview-agent-mastra) | Archived legacy Mastra runtime |

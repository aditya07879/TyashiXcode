# TYASHI

**AI-Powered GitHub Pull Request Code Review**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Inngest](https://img.shields.io/badge/Inngest-1E1E2E?style=for-the-badge&logo=inngest&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub_API-181717?style=for-the-badge&logo=github&logoColor=white)

> Catch bugs before they reach production.

Tyashi automatically analyzes GitHub Pull Requests and surfaces actionable issues in bugs, security, logic, performance, and maintainability — posting structured review comments directly on the PR so developers stay in GitHub.

Inspired by tools like CodeRabbit, Tyashi is scoped as a focused, buildable MVP rather than a full-featured replacement: **PR → Diff → AI Analysis → Review → GitHub Comment.**

---

## Table of Contents

- [How It Works](#how-it-works)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [GitHub Integration](#github-integration)
- [AI Review Engine](#ai-review-engine)
- [Data Model](#data-model)
- [MVP Scope](#mvp-scope)
- [Security & Limitations](#security--limitations)
- [Roadmap](#roadmap)
- [Getting Started](#getting-started)

---

## How It Works

**Automate the first review. Keep humans in control.**

| Step | Description |
|---|---|
| 1. Developer creates PR | Standard GitHub PR with diff, description, and CI status. |
| 2. Tyashi detects PR | Webhook triggers an async review job; fast `200 OK` returned to GitHub. |
| 3. AI analyzes diff | Context-builder collects changed files + repo context; AI produces structured findings. |
| 4. Comments posted | Tyashi posts line-level comments + a PR summary. Developers review and act. |

---

## System Architecture

```
GitHub Webhook
      ↓
  Next.js API
      ↓
  Inngest Jobs
      ↓
   AI Engine
      ↓
 GitHub Comments
```

The end-to-end review flow is **asynchronous**:

- GitHub Webhook triggers the Next.js API, which queues an Inngest job.
- The AI Engine analyzes the pull request in the background.
- GitHub Comments are posted back automatically once analysis completes.

**Design principles:**
- Fast webhook acknowledgement keeps GitHub responsive.
- Background jobs handle review work without blocking the request.
- Structured outputs can power UI rendering, severity sorting, and future analytics.

---

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nextjs/nextjs-original.svg" width="20"/> Frontend / Full Stack | **Next.js 16** | Full-stack framework powering the dashboard and server routes |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="20"/> Language | **TypeScript** | Type safety across the codebase |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="20"/> UI | **Shadcn UI** | Dashboard and interface components |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg" width="20"/> Background Processing | **Inngest** | Event-driven background processing for asynchronous reviews |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/openai/openai-original.svg" width="20"/> AI / LLM | **AI SDK + OpenRouter** | Provider routing layer for LLM requests |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/prisma/prisma-original.svg" width="20"/> Database ORM | **Prisma** | Type-safe ORM mapping app models to PostgreSQL |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="20"/> Database | **Neon (PostgreSQL)** | Persistent review history and metadata storage |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/apachekafka/apachekafka-original.svg" width="20"/> Repository Intelligence | **Pinecone** | Semantic vector search for repository context *(post-MVP)* |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original.svg" width="20"/> GitHub Integration | **Octokit** | Canonical GitHub API client for diffs and review comments |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" width="20"/> Local Development | **ngrok** | Exposes local webhook endpoint to GitHub during development |

> Next.js handles the full application/API layer — no separate Express server.

---

## GitHub Integration

### OAuth Flow
1. User clicks **Continue with GitHub**
2. GitHub authorizes scopes
3. Tyashi stores the token encrypted
4. User selects repositories to connect

*Use least-privilege scopes and rotate tokens regularly.*

### Webhook Setup
1. Install the GitHub App
2. Configure the webhook URL
3. Select `pull_request` events
4. Tyashi receives events at `POST /api/webhooks/github`

`ngrok` is used during local development to expose the webhook endpoint securely.

### Octokit
Centralizes all GitHub interactions:
- Listing repositories
- Fetching diffs and file blobs
- Creating review comments
- Submitting the review

All actions are auditable and stored in the database.

---

## AI Review Engine

```
PR Diff & Files → Context Builder → AI Analysis → Structured JSON
```

- **Input:** changed files, diff, and relevant repo snippets
- **Context Builder:** collects relevant repository context
- **AI Analysis:** LLM processes the review via AI SDK + OpenRouter
- **Output:** structured findings with severity, file, and line number

The AI checks for:
- Bugs
- Logic errors
- Security vulnerabilities
- Missing error handling
- Performance issues
- Code-quality / maintainability problems

Tyashi prioritizes meaningful issues over harmless formatting complaints.

### Example Output

```json
{
  "summary": "Authentication has 2 potential issues.",
  "issues": [
    {
      "severity": "high",
      "file": "auth.js",
      "line": 42,
      "title": "Possible null reference",
      "description": "user may be null before accessing user._id",
      "suggestion": "Validate user existence first."
    }
  ]
}
```

### What the Developer Sees

| Severity | Location | Finding | Suggestion |
|---|---|---|---|
| `CRITICAL` | `L42` | Possible null reference — if the user lookup returns null, accessing `user._id` may throw | Validate `user` before creating the token |
| `WARNING` | `L57` | Missing error handling — the async request path can fail without a clear fallback response | Wrap the call in a try/catch and return a structured error |
| `INFO` | `L88` | Performance improvement — the query loads unnecessary fields | Select only the fields required for the auth flow |

The developer never leaves GitHub to receive the review.

---

## Data Model

```
User ──< Repository ──< PullRequest ──< Review ──< ReviewComment
```

| Entity | Key Fields |
|---|---|
| **User** | `githubId`, `email` |
| **Repository** | `name`, `owner` |
| **PullRequest** | `number`, `title`, `diff` |
| **Review** | `findings`, `severity`, `timestamp` |
| **ReviewComment** | `line`, `suggestion` |

Built with **Prisma + PostgreSQL (Neon)**.

**Repository context (post-MVP):** a PR diff alone may lack enough context. Files are chunked, embedded, and stored in **Pinecone** for semantic retrieval, giving the AI relevant code from across the repo — not just the diff.

---

## MVP Scope

**In MVP**
- GitHub OAuth & repository selection
- Webhook-based PR detection
- Diff extraction and context builder
- AI code review producing structured JSON
- GitHub review comments via Octokit
- Review history / basic dashboard

**Not in MVP**
- Full code graph / deep repository intelligence (Pinecone is optional, later)
- Multi-agent autonomous fixing or automatic PR merges
- IDE plugins, CLI, enterprise SSO/audit controls
- Guaranteed vulnerability detection — AI output is advisory only

> **Build the core loop first.**

---

## Security & Limitations

**Security**
- Encrypt OAuth tokens at rest with strict key management
- No persistent code storage — PR context is processed ephemerally
- Rate-limit GitHub API and LLM calls; handle retries carefully
- Private repos only for the initial release
- Verify webhook signatures; validate all AI output as untrusted before use

**Known Limitations**
- LLMs can produce false positives or miss edge-case bugs
- Large/monolithic PRs may exceed model context limits
- AI-based security analysis is complementary, not a replacement for dedicated scanners
- Review quality depends on the selected LLM/provider

> Tyashi assists developers — it does not replace engineering judgment.

---

## Roadmap

| Phase | Focus |
|---|---|
| **Phase 1 (MVP)** | AI PR review — automated first-pass reviews directly in GitHub |
| **Phase 2** | Repository-aware analysis — deeper context from the surrounding codebase |
| **Phase 3** | Code graph & dependencies — map relationships, impacts, architectural risk |
| **Phase 4** | Security-focused scanning — identify vulnerabilities, harden reviews |
| **Later** | Automatic fix suggestions, AI-generated fix PRs, IDE integration, CLI, team-defined rules, enterprise analytics |

---

## Getting Started

> **Note:** Setup instructions below assume the standard stack described above. Update commands/env vars once the codebase structure is finalized.

### Prerequisites
- Node.js 18+
- A GitHub account with permission to install a GitHub App
- A Neon PostgreSQL database
- An OpenRouter API key
- `ngrok` (for local webhook testing)

### Environment Variables

```env
DATABASE_URL=
GITHUB_APP_ID=
GITHUB_APP_PRIVATE_KEY=
GITHUB_WEBHOOK_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
OPENROUTER_API_KEY=
PINECONE_API_KEY=
```

### Installation

```bash
git clone <repo-url>
cd tyashi
npm install
npx prisma migrate dev
npm run dev
```

### Local Webhook Testing

```bash
ngrok http 3000
```

Use the generated `ngrok` URL as your GitHub App's webhook URL, pointing to `/api/webhooks/github`.

---

## Vision

Tyashi's vision is to become the AI-native layer for pull request intelligence — helping teams ship faster, review smarter, and catch issues earlier, without replacing human judgment.

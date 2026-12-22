# LearnGPT Agent Skill

A portable Agent Skill (`SKILL.md`) that turns **Antigravity, Claude Code, Codex, Cursor, Windsurf, Gemini CLI, or GitHub Copilot** into an interactive study coach powered by your own flashcards (self-created & downloaded decks) and curated ML systems research papers from [LearnGPT](https://learn.leesiyuan.com), with optional session, paper, and revision-time tracking and analytics.

## Install

### Option 1: One-command CLI install (`npx skills`)

Works across Antigravity, Claude Code, Cursor, Codex, Windsurf, Gemini CLI, and Copilot:

```bash
npx skills add lsyurea/learngpt-skill --skill learngpt-study-coach
```

To update an existing installation manually at any time:

```bash
npx skills update learngpt-study-coach
```

The skill also performs a non-intrusive version check via `GET /api/llm/meta` (`skill.latest_version` / `skill.min_version`) and prompts before running `npx skills update` when a newer version is published.

### Option 2: Install via prompt inside your AI CLI

Paste this directly into your coding agent:

> Install the LearnGPT Study Coach skill by running `npx skills add lsyurea/learngpt-skill --skill learngpt-study-coach`, then load it and quiz me on my downloaded flashcards and recent serving research papers.

### Option 3: Custom presets & Web LLMs (ChatGPT / Claude / Gemini)

Visit the [LearnGPT Agent Skills Hub](https://learn.leesiyuan.com/skills) to build a tailored preset (deck, downloaded-only filter, due-for-revision filter, paper area, coaching mode), mint or revoke scoped `lg_sk_...` tokens, download a custom `SKILL.md`, or import the [OpenAPI 3.1 schema](https://learn.leesiyuan.com/api/llm/openapi.json).

## Mandatory Authentication & RFC 8628 OAuth 2.0 Device Flow

Every LearnGPT Study API endpoint (`/api/llm/meta`, `/api/llm/flashcards`, `/api/llm/papers`, `/api/llm/quiz`, `/api/llm/sessions*`, `/api/llm/analytics`) requires an authenticated LearnGPT user with a scoped Bearer token (`lg_sk_...`):

| Access | Flashcards | Research papers | Study tracking & analytics | Max items / call | Daily budget | Rate limit |
|---|---|---|---|---:|---:|---:|
| **Authenticated LearnGPT User** (`lg_sk_...`) | Your personal & downloaded decks (`origin=all\|downloaded\|created`, `due_only=true`) + community decks | Full curated arXiv feed + papers you added (`mine=true`) | Read-only by default (`llm:study:read`); opt-in `llm:study:write` logs study sessions, papers, revisions & duration | 10–20 | 300 items / day · 50 sessions / day | 40/min · 300/hr |

- **Zero-copy CLI login:** The skill uses **RFC 8628 OAuth 2.0 Device Flow** (`POST /api/oauth/device/code` with `"scope":"llm:study:read llm:study:write"` → sign into LearnGPT and approve at [`/oauth/device`](https://learn.leesiyuan.com/oauth/device), where you can also uncheck write tracking for read-only access → receive a scoped `lg_sk_...` Bearer token).
- **Manual token management:** Mint or revoke tokens anytime at [`/skills#tokens`](https://learn.leesiyuan.com/skills#tokens) and export `LEARNGPT_TOKEN`.
- **CLI sign-out / immediate revocation:** Call `POST /api/oauth/revoke` with `Authorization: Bearer $LEARNGPT_TOKEN` to immediately invalidate the token across all servers.

## What the Skill Does

1. **Discovers your study catalog** (`GET /api/llm/meta`) — sees your created and downloaded flashcard decks, topics, due-for-revision counts, granted scopes, and research paper categories.
2. **Queries sanitized flashcards & papers** (`GET /api/llm/flashcards`, `GET /api/llm/papers`, `GET /api/llm/quiz`) with session deduplication (`exclude_ids`) and seeded shuffling (`seed`).
3. **Tracks study time, papers & revisions automatically** (with opt-in `llm:study:write`) — Bearer fetches automatically start/update an active session and auto-settle after 30 minutes of inactivity; explicit `POST /api/llm/sessions` + `POST /api/llm/sessions/{id}/finish` record exact duration, mastery scores, and deck `lastRevised` timestamps. View combined Pomodoro + Skill analytics at [`/analytics`](https://learn.leesiyuan.com/analytics) or `GET /api/llm/analytics`.
4. **Tests you interactively** in four study styles:
   - **Active Recall Drill** — one flashcard at a time without spoiling the answer, Socratic hints on request, 1–5 mastery grading, and missed-card re-queuing.
   - **Paper Defense & Critique** — seminar-style questioning on arXiv ML papers covering motivation, mechanism, systems trade-offs, ablations, and failure modes.
   - **Spaced Repetition Check-In** — prioritizes decks due for revision (5+ days stale) and builds a focused review checklist.
   - **Concept Synthesis** — bridges concepts from your flashcards with recent arXiv papers through applied transfer questions.

## Security & Privacy

- **Bring your own LLM:** Runs on your own agent/model — no Gemini, OpenAI, Anthropic, or personal API keys are ever sent to LearnGPT.
- **Scoped access:** Skill tokens (`lg_sk_...`) default to read-only `llm:study:read`. Opt-in `llm:study:write` only logs study sessions, paper snapshots, and owned-deck `lastRevised` timestamps — it can never edit or delete notes, tasks, timers, or account settings. Tokens are SHA-256 hashed at rest and revocable in one click at `/skills#tokens`.
- **Prompt-injection hardened:** Flashcards and paper abstracts are stripped of ASCII control, zero-width, and Unicode bidi override characters, bounded in length, and wrapped in an explicit `untrusted_external_data` envelope.
- **Transparent & inspectable:** Plain Markdown (`SKILL.md`) with zero bundled scripts or hidden remote execution.

## License

[MIT](LICENSE)

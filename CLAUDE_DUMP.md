# CLAUDE_DUMP — Examinator planning session

All the key points from the first planning session. Use this to pick the work back up.

- **Status:** planning only. No code written yet.
- **Plan approval:** the plan below was **turned down without a note**. Treat it as a **draft**: ask the user what to change before building.

---

## 1. Original request (summary)

- A tool that makes **interactive multiple-choice exams** from the contents of a **Gemini Notebook**.
- **Save good questions** for reuse when the user rates them good.
  - Answers are **shuffled** each time a saved question comes back.
- **Gemini itself** should write the questions.
- Keep the **app footprint small**. Add resources only when they help (e.g. a Postgres Docker container if a DB is needed).
- **Frontend:** Angular + Angular Material.
  - Default **dark** theme, **cyan/orange**.
  - Users can pick any other default theme.
  - Users can set their own **primary/accent** colours.
- **Backend:** TypeScript if needed. Pick a small framework.
- **Database:** Postgres if needed.
- **Hosting:** home server or cloud. Not decided yet.
- Plan first and ask questions when something blocks the plan.

## 2. How the user wants to work

- Lightly in-character: an Adeptus Mechanicus machine spirit talking to an Archmagos. Some MST3K-style humour. No flattery.
- ADHD-friendly writing:
  - Give the answer first.
  - Short sentences, **bold** key terms.
  - Lists of short fragments.
  - No filler words.
- Coding pace:
  - Small chunks: **at most 2–3 files or about 100 lines** per pass.
  - **Stop after each chunk.** Sum up the chunk in 2–3 bullets.
  - Name the next steps, then ask: *"Should I proceed with the next chunk, modify these changes, or pivot?"*
  - Never change more than 3 files in one pass without the user's OK.
- Side topics go into a **Parking Lot** section.

## 3. Research findings

- **NotebookLM was renamed "Gemini Notebook"** in July 2026.
  - Notebooks in the Gemini app sync with it. A source added in one shows up in the other.
- There is an **official Gemini Notebook API**, but it is in **public preview** (pre-GA).
  - Auth is **OAuth 2.0 only**. No API keys.
  - Scopes:
    - `https://www.googleapis.com/auth/notebook`: read/write.
    - `https://www.googleapis.com/auth/notebook.readonly`: read only.
  - Works with **personal Google accounts only**. Workspace accounts get a 403 (`WORKSPACE_ACCOUNT_NOT_SUPPORTED`).
  - Methods found: CreateNotebook, GetNotebook, ListNotebooks, UpdateNotebook, CreateSource, GetSource, ListSources.
  - **No chat / "ask the notebook" / generate endpoint.**
  - **Not confirmed:** whether `sources.get` returns a source's full text.
    - developers.google.com could not be reached from the sandbox, so the docs pages were not read directly.
  - Quickstart: enable `notebook.googleapis.com`, then run `gcloud auth application-default login` with the notebook scope.
  - There is also a remote MCP server (its tools were not checked).
  - The API may change in ways that break older code.
- **Enterprise API** (Google Cloud, `google.cloud.notebooklm.v1alpha`): separate product with paid licences. Not a good fit.
- **Unofficial / third-party options** (useapi.net, reverse-engineered CLIs/MCPs): offer chat and full-text access, but **can break without notice**. Not used.
- **Exporting from Gemini Notebook:**
  - Notes → Google Docs.
  - Reports → Docs.
  - Data tables → Sheets.
  - **No one-click export of the sources themselves.**

Sources:
- https://developers.google.com/notebook/docs
- https://developers.google.com/notebook/docs/authentication
- https://developers.google.com/notebook/docs/quickstart
- https://developers.google.com/notebook/reference/rest
- https://support.google.com/gemini/answer/16972047
- https://autocontentapi.com/blog/does-notebooklm-have-an-api
- https://useapi.net/docs/articles/notebooklm-api-options

## 4. Decisions made by the user

| Topic | Decision |
|---|---|
| Getting content/questions in | **All three:** prompt hand-off (main path), file upload (backup), Notebook API (**marked Experimental in the UI**) |
| Other AI models | **Yes.** Other providers can write questions when the server has an API key for them |
| Users | **A few people** |
| Sign-in | **Google sign-in** + an email allowlist |
| API keys | **Each user brings their own key.** The admin can let chosen users **use the server's keys** |
| Database | **Postgres in Docker** |
| Exam feedback | **The user picks per exam:** Study mode (feedback after each question) or Exam mode (feedback at the end) |

- The user asked for an option that is **easy for non-technical users**. Answer: the **prompt hand-off** (two copy/paste steps, no API key, no Google login, uses the notebook's own grounding).

## 5. Draft plan

### Architecture
- **Backend needed:** yes. Reasons: secrets (API keys, OAuth tokens), data for several users, AI calls.
- **Backend framework:** **Hono** + `@hono/node-server`. Tiny and built for TypeScript.
- **ORM:** **Drizzle** + the `postgres` driver.
- **Validation:** **Zod**. One set of schemas shared by the server and Angular.
- **AI layer:** **Vercel AI SDK** (`ai`, `@ai-sdk/google`, `@ai-sdk/openai`, `@ai-sdk/anthropic`, `@ai-sdk/openai-compatible`).
  - `generateObject()` + a Zod schema returns structured questions from any provider.
  - PDF file parts work with Gemini, Anthropic and OpenAI.
  - The OpenAI-compatible provider covers Ollama, OpenRouter and Mistral.
- **Auth:** `arctic` for Google OIDC, a session cookie, and a sessions table.
- **Frontend:** Angular (standalone components, signals) + Angular Material (M3).
- **Deploy:** one app image (Hono also serves the built Angular app) + a Postgres container, run with `docker-compose.yml`.

### Repo layout (npm workspaces)
- `apps/server/`: Hono API, Drizzle schema, AI providers.
- `apps/web/`: the Angular app.
- `packages/shared/`: Zod schemas (question, import format) and shared types.
- Root files: `docker-compose.yml`, `Dockerfile`, `.env.example`, `README.md`.

### Data model (`apps/server/src/db/schema.ts`)
- `users`: email, name, role (admin|user), `use_server_keys`, `theme_prefs` (jsonb).
- `sessions`: id, user_id, expires_at.
- `allowed_emails`: the allowlist. The `ADMIN_EMAILS` env var seeds the admins.
- `user_api_keys`: user_id, provider, key **encrypted with AES-256-GCM** (`MASTER_KEY` env var).
- `google_tokens`: encrypted refresh token for the Notebook API (experimental).
- `subjects`: owner, name, description, `shared` flag.
  - **Assumption, not confirmed:** subjects belong to one user and can be shared with everyone.
- `documents`: subject_id, filename, mime, bytes (bytea), size.
- `questions`: subject_id, stem, choices (jsonb `[{text, correct}]`), explanation, difficulty, origin (handoff|upload|notebook), model, status (pending|saved|discarded), stats (seen, correct).
- `exams`: user_id, subject_id, mode (study|exam), started/completed, score.
- `exam_items`: exam_id, question_id, position, `choice_order` (int[]), selected, correct.
- **Shuffle:** each exam item gets a new `choice_order`. It is stored so the review shows exactly what the user saw.

### Core flows
- **Prompt hand-off** (main path):
  1. The user picks a subject, number of questions, difficulty and a focus topic.
  2. The app builds a prompt: strict JSON schema, "use only notebook sources", and one example.
  3. **Copy prompt** → paste into the Gemini Notebook chat → copy the reply.
  4. Paste the reply into the app. A lenient parser takes the ```json block or the first `[...]`, then validates it with Zod.
  5. A preview shows the valid questions to import and the errors for the invalid ones.
- **File upload generation:**
  - Drag PDF/DOCX/TXT/MD files into a subject (stored in `documents`).
  - Pick a provider and model → the server calls `generateObject()`.
  - Which key is used: the user's own key first → the server key if `use_server_keys` is on → otherwise ask the user to add a key.
- **Notebook API (Experimental badge):**
  - **Connect Gemini Notebook** asks Google for the extra `notebook.readonly` consent.
  - Lists notebooks and sources. Pulls the text if available, then sends it to AI generation.
  - This phase **starts with a short test** to confirm that source text can be read.
  - Behind the feature flag `NOTEBOOK_API_ENABLED`.
- **Exam:**
  - Choose a subject, the number of questions, the mix (% saved questions vs new) and the mode.
  - **Study mode:** answer → right/wrong + explanation straight away → 👍 save / 👎 discard.
  - **Exam mode:** answer everything → score → review screen with save/discard for each question.
  - New questions stay `pending` until rated.
- **Admin page:**
  - Manage the allowlist and roles.
  - Turn `use_server_keys` on or off per user.
  - See which server providers are set up.

### Theming
- Default: **dark, cyan/orange** (Angular Material's prebuilt M3 pairing).
- Presets: every prebuilt M3 pairing/palette (azure-blue, rose-red, magenta-violet, etc.).
- Custom: pick a **primary** and an **accent (M3 tertiary)** colour, plus light/dark/system.
- How it works: `@material/material-color-utilities` builds a colour scheme from the chosen colours and sets the `--mat-sys-*` CSS variables at runtime. No separate CSS file per theme.
- Saved in `users.theme_prefs` and cached in localStorage so the page loads in the right theme straight away.

### Phases (review stop after each)
1. **Scaffold:** workspaces, Angular + Material, Hono health route, Postgres in compose.
   - The CLI generates many files, so this phase needs the user's OK to go past the 3-file limit.
2. **DB:** Drizzle schema + first migration.
3. **Auth:** Google sign-in, allowlist, sessions, and a dev-only login bypass for tests.
4. **Theming:** theme service + settings UI.
5. **Subjects + hand-off import:** shared Zod schema, prompt builder, parser, preview.
6. **Exam engine:** both modes, shuffle, rating, results/review.
7. **AI providers + upload:** provider list, encrypted key storage, admin grant for server keys.
8. **Notebook API (experimental):** short test first, then the connector.
9. **Ship:** production Dockerfile and a README (Google OAuth client setup, env vars, backups).

### Verification
- **Unit tests (Vitest, server):**
  - The hand-off parser on messy Gemini output.
  - Shuffle.
  - Key encryption.
  - Which key gets used.
- **API tests:** Hono `app.request()` against a test Postgres (compose).
- **E2E (Playwright):** dev login → import pasted questions → take a study exam and an exam-mode exam → save → a new exam shows the saved question reshuffled → switch theme.
- **Manual:** a real Gemini Notebook hand-off round trip, and real provider keys. These need the user's Google OAuth client and keys.

### ⚠️ Risks / notes
- The Notebook API preview may change. Keep it in its own module behind a feature flag.
- Keep the Google OAuth app in **Testing** mode (up to 100 test users). That's enough for a few people and avoids Google's verification.
- The cloud sandbox may not reach Google APIs. Real OAuth and AI tests must run on the user's machine or server.

## 6. Open items

- **Why the plan was turned down** (no feedback given). Ask first.
- Subject ownership/sharing: per-user with a share toggle is an **assumption**.
- Hosting target: still undecided.
- Whether the Notebook API returns full source text: check with a live test.

## Parking Lot
- (empty)

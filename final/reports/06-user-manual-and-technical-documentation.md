## Part A — User Manual

### 1. What Shopping Copilot does

Shopping Copilot is an Arabic-first shopping assistant. The shopper types a request in Egyptian Arabic, English, Franco-Arabic or a mix of them, and the Copilot carries it out in front of the shopper's eyes: it searches the catalogue, opens products, adds items to the cart with the right size and colour, removes or swaps items, and walks to the checkout page. Every step is visible in the store beside the chat, every cart change can be undone for ten seconds, and the two risky actions (emptying the cart and checkout) always wait for the shopper to press **تأكيد** (Confirm). The store is a controlled demonstration storefront with fictional products, accounts, orders and payment; no real money moves.

It is meant for shoppers who prefer to ask rather than browse, for evaluators who want to see a controlled AI-driven browser agent at work, and for the DEPI examiners who will try the live demo.

### 2. Getting access to the live demo

Access is by invitation only. The invitation code is given privately to each evaluator; it is never published.

| Step | What you do | What you see |
| ---- | ----------- | ------------ |
| 1 | Open the startup page: `https://djlnacpannb9q.cloudfront.net` | A waiting page. The server may be asleep, so waking it takes 1 to 2 minutes. |
| 2 | Enter your invitation code on the startup page. | The page shows progress while the server starts, then a link to the shop. |
| 3 | Follow the link to `https://app.scpilot.tech`. | The store on one side and the Copilot panel on the other. |
| 4 | Enter the invitation code again in the Copilot panel. | The chat box becomes active. |

Access rules:

- The demo is open until **31 December 2026, 23:59 Cairo time**. After that the startup page refuses new requests.
- Each code works in **two browsers** at most. Use the same code in a second browser only if you need to.
- The server stops by itself after **60 idle minutes** to save cost. If the shop stops answering, return to the startup page (step 1); it wakes the server again.
- Use a current desktop Chromium-based browser (Chrome or Edge) for the full experience.

### 3. Using the Copilot

#### 3.1 How to write a request

Write naturally, as you would to a shop assistant. Arabic, English, Franco-Arabic ("3ayez kootshi...") and mixed sentences are all understood. Name the product with its **type first**, for example «كوتشي خطوة سريعة» or «كوتشي ماراثون القاهرة». When you can, write the product name and the colour in the same request; the Copilot asks a short question if something is missing.

#### 3.2 Example requests and what happens

| # | Request | What the Copilot does |
| - | ------- | --------------------- |
| 1 | `عاوز كوتشي للجري بأقل من ٢٠٠٠` | Searches the catalogue and shows advice cards for running shoes under EGP 2,000, separating exact matches from alternatives. |
| 2 | `3ayez kootshi running ta7t 2,000 EGP` | Same request in Franco-Arabic; same cards. |
| 3 | `Show unavailable bags newest first` | Applies the availability and sorting filters on the bags page. |
| 4 | `ضيف كوتشي خطوة سريعة مقاس ٤٢ لون أبيض` | Opens the product, selects the size and colour, adds it to the cart. A 10-second Undo appears. |
| 5 | `ضيف الكوتشي ده` (no product named) | Asks «تقصد كوتشي خطوة سريعة؟» and waits for your answer before adding anything. |
| 6 | `غيّر لون كوتشي خطوة سريعة للأبيض` | A colour change is done in two visible steps: add the new colour, then remove the old line. Each step has its own Undo. |
| 7 | `شيل كوتشي ماراثون القاهرة من السلة` | Removes only that product; other cart lines are untouched. |
| 8 | `افتح كوتشي ماراثون القاهرة` | Navigates to that product page. |
| 9 | `Add the marathon shoes size 43 and open my cart` | A multi-step request: a checklist appears and ticks off each step as it completes. |
| 10 | `شيل الحاجة اللي فالسلة كلها` | Asks for confirmation; the cart is emptied only after you press **تأكيد**. |
| 11 | `اعمل checkout` | Navigates to checkout and waits for **تأكيد** before the guarded step. |
| 12 | `عاوز شنطة تلبس مع الكوتشي الأبيض` | Shows styling suggestions drawn only from the catalogue. |

#### 3.3 Controls

| Control | Behaviour |
| ------- | --------- |
| **Undo** | After any reversible cart change an Undo button is shown for **10 seconds** and restores the exact previous cart. |
| **تأكيد (Confirm)** | Required for emptying the cart and for checkout. The confirmation belongs to that one action and expires after 60 seconds, when the cart changes, or when the page is refreshed. |
| **Stop** | Cancels the running task at once. It stays reachable on mobile. |
| **Refresh** | After a browser refresh the page and the conversation return as they were. Shopper state is kept on the server for **7 days**. A change whose result could not be verified is never repeated automatically; the Copilot hands control back to you. |
| **Take over this task** | Only one browser tab controls the Copilot at a time. When you open the Copilot in a new tab, click **Take over** to move control there. |
| Microphone | Where the browser supports speech recognition, speech becomes editable text; you still press send. |

#### 3.4 Placing the order

The Copilot takes you to the checkout page and stops. **Placing the order is left to you.** Payment is fictional: you type the dummy card details yourself. The Copilot never types into password, card or other sensitive fields.

### 4. Troubleshooting

| Symptom | What to do |
| ------- | ---------- |
| The site does not open or the page times out. | The server is asleep. Open the startup page, enter the code and wait 1 to 2 minutes. |
| The invitation code is refused. | Check for typing errors and extra spaces. A code works in two browsers; a third is refused. After 31 December 2026, 23:59 Cairo time no code is accepted. |
| A message says the service is busy or the usage limit is reached. | The demo has a fixed model-usage allowance and a cap on simultaneous sessions. Wait a few minutes and try again; if it persists, contact the team. |
| The Copilot says another tab took over. | Click **Take over this task** in the tab you want to use. |
| The shop and chat look out of step. | Refresh the page. The conversation and page come back; nothing is replayed. |
| Nothing happens after sending a request. | Wait up to 90 seconds (the model may be slow), press **Stop**, then send it again with the product type and name written out. |
| The Copilot asks a question. | Answer it in the chat; the task resumes. |
| The cart does not match what you expected after a refresh. | Check the cart before any new change; the Copilot does not repeat an uncertain change by itself. |

---

## Part B — Technical Documentation

### 5. System architecture

Shopping Copilot is a monorepo of five cooperating components. The governing rule is: **the language model only interprets intent from a sanitised page snapshot; deterministic code validates, executes and verifies every browser action.** The model's output never directly authorises an action.

| Component | Technology | Responsibility |
| --------- | ---------- | -------------- |
| Panel (`panel/`) | TypeScript, Vite, port 4100 | Chat interface, task status, shopper decisions (Undo, Confirm, Stop, Take over), event-stream reconnection and refresh recovery. Embeds the store. |
| Bridge (`bridge/`) | TypeScript | Runs inside the storefront page: builds a compact semantic Snapshot, executes one Action at a time, blocks off-origin navigation, excludes sensitive fields, treats page text as untrusted data. |
| Storefront (`store/`) | Node 24, Express, port 4000 | Controlled shop: catalogue pages, cart, 10-second Undo, fictional login and checkout; private catalogue and shopper-link APIs; persistent shopper state. |
| Agent (`agent/`) | Python 3.12, FastAPI, port 8000 | Sessions, task state machine, intent validation, planning, confirmation, admission control, speech endpoint, language-model adapters. |
| Language-model provider | OpenRouter, Gemini 3.5 Flash-Lite (`google/gemini-3.5-flash-lite`) | Interprets the shopper's wording into structured intent. A scripted deterministic provider is the default for local development and CI. |
| Catalogue | SQLite with FTS5 full-text index | Product facts used for search, advice and grounding. |

Request flow: the shopper writes a request in the Panel; the Panel sends it to the Agent (HTTP, with a Server-Sent Events stream back); the Bridge reports a Snapshot of the page; the Agent asks the model for structured intent, validates it against the Snapshot and catalogue facts, and emits one Action; the Panel passes it to the Bridge (origin-checked messages); the Bridge executes it and returns an Action Result with a fresh Snapshot; the Agent verifies the result before advancing or reporting completion.

![System context](../../milestones/2026-11-06/diagrams/01-context.png)

![Containers](../../milestones/2026-11-06/diagrams/02-containers.png)


### 6. Data stores and schema

The project keeps no relational server database. State is held in four SQLite files on the host and one DynamoDB control table.

#### 6.1 Catalogue (SQLite, `store/src/catalogue-db.ts`)

| Table / record | Key | Main fields | Purpose |
| -------------- | --- | ----------- | ------- |
| `catalogue_meta` | `id` (always 1) | `schema_version`, `revision` | Version of the schema and a revision counter used for response ETags and freshness checks. |
| `products` | `id` | `ordinal`, `revision`, `document`, `absent_features`, `absent_uses`, `category`, `product_type`, `price_minor`, `available`, `added_at` | One row per product; prices are stored in minor units. |
| `product_attributes` | (`product_id`, `kind`, `value`) | `present` | Normalised attributes (such as colour, size) per product; cascades on delete. Indexed by (`kind`, `value`, `present`, `product_id`). |
| `product_fts` (FTS5 virtual table) | `id` (unindexed) | `text` (tokenizer `porter unicode61`) | Full-text search over product text. |
| index `products_filter` | `category`, `available`, `price_minor` | n/a | Fast category, availability and price filtering. |

The catalogue is seeded by an explicit import command; the storefront only reads it.

#### 6.2 Shopper state (SQLite, `store/src/shopper-state-store.ts`)

| Table | Key | Main fields | Purpose |
| ----- | --- | ----------- | ------- |
| `shopper_state` | `key` (text) | `value` (JSON text), `revision` (integer), `expires_at` | Per-shopper commerce state (cart, Undo, fictional orders) with optimistic revisions and expiry. Expired rows are deleted on read. Record lifetime is 7 days. |

#### 6.3 Agent session state (SQLite, `agent/state_store.py`)

| Table | Key | Main fields | Purpose |
| ----- | --- | ----------- | ----------- |
| `state` | `key`, e.g. `agent#session#<session id>` | `value` (JSON), `revision`, `expires_at` | Persists each Copilot session (conversation, task, pending questions) so a refresh or restart can restore it. Session lifetime is 7 days. Expired rows are purged on open. |

#### 6.4 Inference ledger (SQLite, `agent/inference/ledger.py`)

| Table | Key | Main fields | Purpose |
| ----- | --- | ----------- | ------- |
| `policy` | `identity` (UUID) | `version` (=1), `allowance`, `enabled` | Fixed spending allowance for model calls and an on/off flag. The ledger is created once, outside releases, and its identity is checked on every transaction. |
| `attempts` | `id` | `reservation`, `charged`, `settled` | One row per model-call attempt: an amount is reserved before the call and settled afterwards, so spending can never exceed the allowance even when a call's result is uncertain. |

The ledger runs with full synchronous writes and immediate transactions, has a bounded size, and refuses inference (fail closed) if any integrity check fails.

#### 6.5 DynamoDB control table (`agent/admission/dynamodb.py`, `agent/lifecycle/dynamodb.py`, `agent/lifecycle/operating.py`)

All records share the partition key `pk` (a namespace) and a sort key `sk`.

| Record (`sk`) | Main fields | Purpose |
| ------------- | ----------- | ------- |
| `meta` | `schema`, `identity`, `issued`; plus references to the lifecycle identity and the operating policy | Binds the table to one deployment and counts invitations issued (capped). |
| `invitation#<id>` | `id`, `hash`, `starts`, `ends`, `redemptions`, `sessions`, `used_redemptions`, `created_sessions`, `revoked` | One invitation: a validity window of at most 31 days, up to 2 redemptions in this deployment and a session ceiling, with usage counters. Only a SHA-256 hash of the code is stored. |
| `code#<hash of code>` | `invitation` | Lookup from a presented code to its invitation, without storing the code. |
| `grant#<subject>` | `invitation` | Binds one browser (subject) to the invitation it redeemed. |
| `lifecycle#host` | `schema`, `identity`, `revision`, `generation`, `state`, `observed`, `activity`, `deadline`, `changed`, `grace`, `invitation`, `leases`, `command`, `recoverable`, `healthy` | The host state machine (`stopped`, `starting`, `ready`, `draining`, `stopping`, `unhealthy`, `failed`) with last-activity time, work leases and the pending start or stop command. |
| `operating#window` | `operation`, `manifest_sha256`, `instance`, `opens`, `closes` | The finite operating grant: which release manifest, which EC2 instance and which time window the demo may run. Missing, changed or expired, it refuses admission. |

Writes use conditional expressions and transactions (compare-and-swap) so that closing the window races safely with admission.

### 7. API documentation

#### 7.1 Agent HTTP API (`agent/app.py`; shopper identity routes in `agent/shopper_http.py`)

The Agent is reached by the Panel through the same public origin as the Panel (`app.scpilot.tech`), behind the proxy; the proxy removes any service-secret header from browser traffic. Requests are subject to invitation admission and rate limits.

| Method | Path | Purpose | Auth |
| ------ | ---- | ------- | ---- |
| GET | `/health` | Liveness check. | None |
| POST | `/shopper/bootstrap`, `/shopper/challenge`, `/shopper/link`, `/shopper/admission` | Anonymous shopper identity, link between the Panel and store origins, invitation admission. | Browser challenge or invitation code |
| POST | `/shopper/activity` | Reports shopper activity (keeps the host awake). | Shopper identity |
| GET | `/speech/availability` | Tells the Panel whether speech transcription is available. | Admission |
| POST | `/speech/transcribe` | Converts `audio/webm` to text (size-limited). | Admission |
| POST | `/sessions` | Creates (or resumes) a Copilot session; 201. | Admission, shopper identity |
| POST | `/sessions/{id}/messages` | Submits a shopper request and starts a task; 202. | Session owner, tab lease |
| POST | `/sessions/{id}/tasks/{task}/answers` | Answers a question or confirmation from the Copilot; 202. | Session owner |
| POST | `/sessions/{id}/tasks/{task}/retry` | Retries a failed task; 202. | Session owner |
| POST | `/sessions/{id}/action-results` | The Bridge's Action Result with fresh Snapshot; 202. 409 on stale or mismatched results. | Session owner, tab lease |
| POST | `/sessions/{id}/stop` | Cancels the active task; 202. | Session owner, tab lease |
| GET | `/sessions/{id}/state` | Returns the restorable session state for a tab; 410 if expired. | Session owner |
| POST | `/sessions/{id}/reconcile` | Reconciles the current page Snapshot after a refresh. | Session owner, tab lease |
| POST | `/sessions/{id}/takeover` | Moves tab ownership to the calling tab. | Session owner |
| GET | `/sessions/{id}/events` | Server-Sent Events stream (`after`, `once`, `tab_id` query parameters; resumes after the last event number). | Session owner |
| POST | `/step` and `/__test/*` | Evaluation-only routes, disabled in production and blocked by the proxy. | Evaluation mode only |

Server-Sent Events types received by the Panel: `task_started`, `narration`, `action`, `suggestions`, `done`, `cancelled`, `error`, and the plan events `plan_created`, `plan_step_started`, `plan_step_finished`, `plan_paused`, `plan_resumed`. A disconnected stream reconnects and resumes from its last event number; an application `error` event does not reset the shopper.

#### 7.2 Storefront API

Public pages (used by the browser and the Bridge):

| Method | Path | Purpose |
| ------ | ---- | ------- |
| GET | `/`, `/c/:category`, `/p/:productId` | Home, category listing (with filters and sorting), product page. |
| GET | `/cart`, `/cart/state` | Cart page and cart state. |
| POST | `/cart/items`, `/cart/clear`, `/cart/<operation>` | Add item, clear cart, quantity and removal operations (guarded operations need a bound confirmation). |
| GET, POST | `/checkout`, `/checkout/submit` | Fictional checkout and order submission. |
| GET | `/order/complete/:orderId`, order history, `/account` | Fictional order result and history. |
| GET, POST | `/login` | Fictional login. |

Private service API (reachable only on the loopback interface, never through the public proxy; every call needs the service secret header, compared in constant time):

| Method | Path | Purpose |
| ------ | ---- | ------- |
| POST | `/__internal/catalogue/search` | Bounded catalogue search with filters; responses carry an ETag derived from the catalogue revision, and `If-None-Match` returns 304. |
| POST | `/__internal/catalogue/details` | Product details for a list of ids. |
| POST | `/__internal/link/redeem`, `/__internal/shopper/validate` | Redeem a one-time link ticket (valid 60 seconds) and validate a shopper binding. |
| POST | `/__internal/confirmations`, `/__internal/manual-confirmation` | Create or consume a single-use bound confirmation for a guarded action. |
| POST | `/__internal/link-ticket` | Issue a link ticket binding the Panel and store origins to one shopper. |

#### 7.3 Bridge message protocol (`protocol/v1`, `bridge/src/types.ts`)

Messages are versioned (`v: 1`), checked strictly (unknown fields are rejected) and exchanged between the Panel and the Bridge with origin-checked `postMessage`. Shared fixtures in `protocol/v1/fixtures/` (valid and invalid) are tested by both TypeScript and Python.

| Message | Main fields | Purpose |
| ------- | ----------- | ------- |
| Snapshot | `v`, `url`, `title`, `lang`, `viewport` (`w`, `h`, `scrollY`), `truncated`, `elements[]` (`id`, `role`, `name`, `visible`, optional `href`, `form_action`, `mutation_state`, `value`, `options`, `checked`, `group`, `region`, `disabled`, `level`, `sensitive`) | A compact semantic view of the page. Sensitive field values are never included. |
| Action (common) | `v`, `type`, `task_id`, `action_id`, `sequence_number`, `narration` | Identity of one step; stale or duplicate identifiers are rejected. |
| Action types | `navigate` (`url`), `click` (`id`), `guarded_click` (`id`, `confirmation_id`, `mutation_kind` = `clear_cart` or `submit_checkout`, `target_signature`, `state_signature`, `cart_revision`, `effect`), `type` (`id`, `text`, `submit`), `select` (`id`, `option`), `scroll_to` (`id`), `spotlight` (`id`, `message`), `ask_shopper` (`question`, `options`, optional `kind`), `done` (`summary`) | The nine things the Copilot can do. |
| ActionResult | `v`, `task_id`, `action_id`, `sequence_number`, `status`, `snapshot` | Outcome with fresh Snapshot. `status` is one of `ok`, `not_found`, `blocked`, `navigated`, `timeout`, `cancelled`, `stale`. |

### 8. Installation and local execution

#### 8.1 System requirements

| Item | Requirement |
| ---- | ----------- |
| Python | 3.12 |
| Node.js | 24.13.0 (any 24.x from 24.13) |
| pnpm | 11.19.0 (declared in `package.json`; use `corepack pnpm` if the shim is missing) |
| Browser | Chromium installed through the pinned Playwright package (for tests) |
| Optional | GNU Make for `make ci`; on Windows use the equivalent commands |
| Network | None needed in the default scripted mode; internet and an OpenRouter key for live-model mode |

#### 8.2 Install

Windows (PowerShell), from the repository root:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.lock
pnpm install --frozen-lockfile
Copy-Item .env.example .env
python scripts/init_local_identity.py
pnpm --filter @shopping-copilot/store exec tsx scripts/catalogue-import.ts
python -m playwright install chromium
```

Linux or macOS: the same steps with `python3.12 -m venv .venv`, `source .venv/bin/activate` and `cp .env.example .env`. `make install` performs the dependency steps.

#### 8.3 Configuration

Copy `.env.example` to `.env` (never overwrite an existing one). The default `scripted` provider needs no key. Variable names (values are set by the operator and never committed):

| Group | Variables |
| ----- | --------- |
| Model provider | `LLM_PROVIDER`, `LLM_MODEL`, `LLM_TIMEOUT_SECONDS`, `LLM_REASONING_EFFORT`, `OPENROUTER_API_KEY`, `OPENROUTER_TOTAL_CAP_DOLLARS`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `GROQ_BASE_URL`, `NVIDIA_API_KEY`, `NVIDIA_STREAM` |
| Service identity and origins | `COPILOT_SERVICE_SECRET` (injected in deployment), `COPILOT_ENV`, `COPILOT_PANEL_ORIGIN`, `COPILOT_STORE_ORIGIN`, `COPILOT_STORE_PRIVATE_URL` |
| Catalogue | `COPILOT_CATALOGUE_DB`, `CATALOGUE_RETRIEVAL_ENABLED`, `CATALOGUE_RANKING`, `CATALOGUE_MODEL_CACHE` |
| Admission | `ADMISSION_DB_PATH`, `ADMISSION_DB_ID`, `ADMISSION_MAX_REQUEST_BYTES`, `ADMISSION_REQUESTS_PER_MINUTE`, `ADMISSION_BROWSER_REQUESTS_PER_MINUTE`, `ADMISSION_MAX_ACTIVE_REQUESTS`, `ADMISSION_MAX_STREAMS`, `ADMISSION_MAX_SESSIONS`, `ADMISSION_MAX_BROWSER_SESSIONS` |
| Cloud | `AWS_REGION` |

`scripts/init_local_identity.py` writes a local service credential to an ignored file; both services refuse to start without it. For the live model use `LLM_PROVIDER=openrouter`, `LLM_MODEL=google/gemini-3.5-flash-lite` and a key limited to the configured total spending cap (default 0.25 USD, maximum 2 USD).

#### 8.4 Run locally

Start three terminals from the repository root (activate the Python environment in the Agent terminal):

| Service | Command | Address |
| ------- | ------- | ------- |
| Storefront and Bridge | `pnpm run store` | http://localhost:4000 |
| Agent | `python -m uvicorn agent.app:app --host 127.0.0.1 --port 8000` | http://localhost:8000/health |
| Panel | `pnpm run panel` | http://localhost:4100 (open this one) |

The Panel embeds the store and talks to the Agent. Each browser profile has its own cart, Undo, orders and sessions.

#### 8.5 Tests and evaluation

Stop any running demo services first; the browser tests start their own on ports 4000, 4100 and 8000.

| Purpose | Command |
| ------- | ------- |
| Complete quality gate | `make ci` |
| Without Make | `pnpm format:check`, `pnpm lint`, `pnpm test`, `pnpm build` |
| Python tests only | `python -m pytest agent/tests eval/tests` (project virtual environment) |
| Browser evaluation runner | `pnpm eval:browser` |

The latest full run (24 November 2026) passed 2,412 Python tests (13 skipped because an optional pinned Caddy binary was absent) and 288 TypeScript tests, plus formatting, lint and build; CI is green. Ordinary CI uses the scripted provider and makes no paid model calls.

### 9. Deployment

The demo runs in AWS Stockholm (`eu-north-1`) and is built to cost nothing while nobody uses it.

| Element | Role |
| ------- | ---- |
| CloudFront + Lambda startup page | Always-on, tiny front door. It checks the invitation, asks the control table for a start decision, and shows progress until the host reports ready. |
| DynamoDB control table | Invitations, lifecycle state of the host and the finite operating window (section 6.5). |
| One EC2 `t3.small` host | Runs everything else. Started on demand, stopped when idle. |
| Caddy | Terminates HTTPS with automatic certificates for `app.scpilot.tech` (Panel and Agent) and `store.scpilot.tech` (Storefront). Allow-lists routes, refuses `/__internal`, `/__test` and `/step`, strips secret headers, and disables buffering for the event stream. |
| systemd services | Separate units for the Storefront, Agent and proxy, grouped in one target. Each has a restricted file-system view: the Agent writes only to `/var/lib/shopping-copilot/agent` and the Storefront only to `/var/lib/shopping-copilot/store`. |
| Releases | Each release is an immutable directory built from a packaging step and hashed into a manifest with SHA-256; changing any file after packaging fails verification. Provider credentials and service secrets stay outside releases. |
| Signed readiness | The host reports readiness with a signed message; the startup page only offers the shop link once it is verified. |
| Idle stop | After 60 minutes without meaningful shopper activity the controller drains and stops the host. |
| Run ceiling | A private guard checks every five minutes: operating authority, daily AWS observations and an 8-hour uninterrupted-run limit. A scheduled stop at closing time is a separate path. The guard can stop the host but never start it. |
| Admission | Ten invitation codes at most, 2 redemptions each, 100 sessions per code, at most 8 simultaneous sessions; 100 durable host start slots in total. |
| Spend caps | The OpenRouter key has a non-resetting cap of USD 2 and the durable ledger (6.4) exposes only a small allowance above the spend recorded; AWS credit and traffic are watched by the guard. |
| Persistent state | Shopper state and Agent sessions live on the host's encrypted disk under `/var/lib/shopping-copilot/{agent,store}`, so a refresh or a stop and start keeps the shopper's page and conversation (7 days). |

### 10. Security and safety controls

| Control | What it does |
| ------- | ------------ |
| Intent versus execution | The model interprets wording from a sanitised Snapshot; deterministic code validates operation, target ids, quantities and prices, executes, and verifies the result. |
| Origin boundary | The Bridge blocks navigation to any other origin; Panel and Bridge messages are origin-checked. |
| Sensitive fields | Password, card and similar field values are never put in a Snapshot, and the Copilot cannot type into them. The shopper types the fictional payment details. |
| Untrusted page text | Store text is treated as data and cannot change the task or the action policy. |
| Bound confirmation | Emptying the cart and checkout need a single-use confirmation bound to the task, the exact action and the cart state; it expires after 60 seconds, on a state change or on refresh. |
| Action identity | Task id, action id and sequence number reject stale or duplicate work. |
| Uncertain outcomes | After a refresh, an unverified cart or checkout change is not replayed; control returns to the shopper. |
| Tab ownership | One tab controls a session; others must explicitly take over. |
| Private routes | Internal and test routes require a service secret and are unreachable through the public proxy. |
| Invitation admission | Hashed codes, limited redemptions and sessions, request-rate and stream limits, finite operating window. |
| Spending limits | Reservation-based inference ledger, provider key cap, host run ceiling and idle stop. |
| Isolation | Each browser profile is an isolated anonymous shopper with its own cart and sessions. |

These controls are tested against the controlled storefront; they are not a claim of production security.

### 11. Repository map

| Path | Contents |
| ---- | -------- |
| `agent/` | FastAPI service: sessions, tasks, intent validation, planning, confirmation, admission (`admission/`), host lifecycle (`lifecycle/`), inference and ledger (`inference/`), tests. |
| `bridge/` | TypeScript browser bridge: observation, actions, safety checks. |
| `panel/` | TypeScript/Vite chat interface. |
| `store/` | Express storefront, catalogue database code, shopper state, import scripts. |
| `protocol/v1/` | Shared Snapshot, Action and ActionResult fixtures. |
| `eval/` | Python/Playwright evaluation and browser regression suite. |
| `deploy/` | Release packaging, host and Lambda code, Caddy configurations, systemd units. |
| `docs/` | Specifications, design records, evaluation and launch results, diagrams. |
| `scripts/` | Setup and utility scripts (for example `init_local_identity.py`). |
| `Makefile`, `package.json`, `pyproject.toml`, `requirements.lock` | Build, test and dependency definitions. |

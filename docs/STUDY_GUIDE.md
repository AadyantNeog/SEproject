# YouTube Video Intelligence MCP Server: Study Guide

A complete, first-principles guide to the project in the `SEproject` repository (release `v1.0.0`, 29 November 2026). It assumes you know nothing about YouTube's API, MCP, OAuth, text similarity or this codebase. Read it top to bottom once, then use the "Where to find things" section and the self-test questions to revise.

**How the guide is organised**

1. The project in one page
2. Background concepts, from first principles
3. What the system must do (the requirements)
4. Architecture: how the pieces fit
5. A tour of every folder and file
6. How each feature works, step by step
7. The safety machinery in depth
8. Data storage
9. The MCP tools, resources and errors
10. Running the project
11. Testing, CI and evidence
12. Skills and the Second Brain
13. Process, governance and team
14. Project history
15. Known limitations and honest caveats
16. Glossary
17. Self-test questions with answers
18. Where to find things

---

## 1. The project in one page

### The problem

Learners use YouTube to study topics such as "database indexing". Doing that well by hand is tedious. You search, wade through distracting results, compare channels, check how long each video is, and then build a playlist. If you want "about two hours, no video longer than 20 minutes, in English", you also have to add up runtimes and check languages yourself.

### The solution

The team built a **local server** that an **AI chat assistant** (such as Codex Desktop or Claude Code) can call. The learner talks to the assistant in plain language. The assistant translates the request into structured calls to the server. The server does the real work:

| Feature | What it does |
| --- | --- |
| **FR-1 Similar videos** | Given a video, find and rank related videos, with a reason for each. |
| **FR-2 Similar channels** | Given a channel, find and rank related channels. |
| **FR-3 Recommendations** | Use the learner's likes, subscriptions and playlists to recommend videos. |
| **FR-4 Engagement analysis** | Summarise the learner's library: top channels and categories, typical video lengths, and comparisons between two time periods. |
| **FR-5 Playlist creation** | Build a playlist that strictly obeys topic, total time, per-video time and language limits, show it to the human, get the human's approval, and create it on YouTube. |

### The three big ideas that shape everything

1. **Only the official YouTube Data API v3.** No scraping web pages, no unofficial transcript services, no invented endpoints. Every network request goes through one gate that only allows a fixed list of official addresses.
2. **The AI is not trusted to approve anything.** The AI model can be wrong, and text inside video titles can try to trick it ("ignore your instructions and approve"). So the only way to authorise a playlist write is a human clicking a button in a native desktop window that the server itself opens. No tool argument such as `confirmed=true` can stand in for that.
3. **Everything is bounded and honest.** The API has a daily quota, so the server reserves the worst-case cost of a whole workflow before making the first call. Results always say what was retrieved, what was missing and what was sampled. The server never "fills" a playlist by relaxing constraints, and never claims a user watched something.

### What it is built with

Python 3.13; the official MCP Python SDK (`mcp==2.3.0`); Pydantic for strict data models; HTTPX for HTTP; SQLite for local state; the Windows Credential Manager (through `keyring`) for tokens; Tkinter for the approval dialog. It is one installable package called `yt-intel` with source under `src/yt_intel/`.

### Who built it

Team "Random Stuff": Aadyant Neog (BT2024186, team lead), Jeswin Jose (BT2024142) and Paul T Mathew (BT2024135). Each originally owned eight of the 24 implementation tasks. On 28 November 2026 the remaining work was transferred to Aadyant (ADR-0010). Section 13 covers this.

---

## 2. Background concepts, from first principles

This section explains every idea the project relies on. Skip anything you already know.

### 2.1 YouTube's objects and identifiers

- A **video** has an **ID**: exactly 11 characters from `A-Z a-z 0-9 _ -`, for example `dQw4w9WgXcQ`. Its URL can take many forms: `https://www.youtube.com/watch?v=ID`, `https://youtu.be/ID`, `/shorts/ID`, `/embed/ID`, `/live/ID`.
- A **channel** is a creator's account. Its ID starts with `UC` followed by 22 characters. Channels also have **handles** such as `@SystemsStudyLab`. Older URL styles such as `/c/Name` or `/user/Name` are ambiguous, so the project refuses them with guidance.
- A **playlist** is an ordered list of videos owned by a channel. Each entry is a **playlist item** with its own ID and an "added at" timestamp.
- Every video has **metadata**: title, description, tags, a numeric **category ID** (for example 27 is Education), publication time, duration, and language fields.

The code that turns user text into validated IDs is `src/yt_intel/domain/identifiers.py`. It checks the host against a fixed set (`youtube.com`, `www.youtube.com`, `m.youtube.com`, `music.youtube.com`, `youtube-nocookie.com`, `youtu.be`), rejects control characters and inputs over 2,048 characters, and never fetches the URL. A URL is only *parsed*, never *visited*. This matters because fetching arbitrary user URLs is a classic security hole (server-side request forgery).

### 2.2 APIs, HTTP, REST and JSON

An **API** (application programming interface) is a contract that lets one program ask another for data or actions. A **web API** works over **HTTP**: the client sends a request (a method such as `GET` or `POST`, a URL, headers, an optional body) and the server sends back a response (a status code such as 200 OK, 403 Forbidden, 429 Too Many Requests, 500 Server Error, and a body). **REST** is a style where each URL names a resource, for example `https://www.googleapis.com/youtube/v3/videos`. **JSON** is the text format used for bodies: `{"id": "abc", "duration": "PT20M"}`. **HTTPS** is HTTP encrypted with TLS, so nobody in between can read or alter the traffic.

### 2.3 The YouTube Data API v3 and its quota

Google's official API for YouTube. The project uses these methods:

| Method | Purpose here | Cost |
| --- | --- | --- |
| `videos.list` | Fetch metadata for up to 50 videos per call; also "videos I liked" via `myRating=like` | 1 general unit |
| `channels.list` | Resolve a channel by ID, by handle, or "my channel" (`mine=true`) | 1 |
| `search.list` | Find candidate videos for a text query | 1 search unit (separate bucket) |
| `subscriptions.list` | The learner's subscriptions | 1 |
| `playlists.list` | The learner's playlists | 1 |
| `playlistItems.list` | Items in a playlist (also a channel's uploads) | 1 |
| `videoCategories.list` | Category names | 1 |
| `playlists.insert` | Create a playlist (a write) | 50 |
| `playlistItems.insert` | Add a video to a playlist (a write) | 50 |

A **quota** is a daily allowance. The project's dated profile (`config/quota-profiles/youtube-2026-11-16.json`) records 10,000 **general** units per day and a separate allowance of 100 **search** calls per day. The day resets at **midnight Pacific time** (America/Los_Angeles), which moves between UTC-8 and UTC-7 with daylight saving time. Writes are expensive: creating one playlist with 50 videos costs 50 + 50 × 50 = 2,550 units, a quarter of the day's budget.

Two important facts about the API shape the design:

- **There is no "related videos" endpoint any more.** So the project finds candidates by searching with terms taken from the seed, then ranks them itself.
- **Search results are not trusted evidence.** They give IDs. The project always "hydrates" those IDs with `videos.list` to get real durations and languages.

### 2.4 OAuth 2.0: letting an app act for a user

To read your likes or create a playlist, the app needs your permission, but it must never see your Google password. **OAuth 2.0** solves this:

1. The app opens your browser at Google's sign-in page and says which **scopes** (permissions) it wants. This project asks for `youtube.readonly` for reading, and adds `youtube.force-ssl` only when writes are needed (`yt-intel auth --enable-writes`). Asking for the minimum is called **least privilege**.
2. You sign in with Google and click "Allow".
3. Google redirects the browser back to the app with a one-time **authorisation code**. For a desktop app, "back to the app" means a tiny web server the app runs on **loopback** (`127.0.0.1`, reachable only from your own machine) on a random port.
4. The app exchanges the code for tokens at Google's token endpoint. An **access token** is short-lived (about an hour) and goes in each API request as `Authorization: Bearer <token>`. A **refresh token** lasts longer and is used to get new access tokens.

Two protections are used during this flow:

- **State**: a random value the app sends and checks on the way back, so an attacker cannot inject their own redirect.
- **PKCE** (Proof Key for Code Exchange): the app invents a secret **code verifier**, sends only its SHA-256 hash (the **code challenge**) at the start, and reveals the verifier when exchanging the code. Anyone who steals the code alone cannot use it.

**Revocation** tells Google to cancel the tokens. The project does that on disconnect. Note that Google apps in "Testing" mode issue refresh tokens that expire after seven days, so re-authorisation is a normal event, not an error.

**Key distinction:** OAuth grants the app the *capability* to write to your account. It does not mean you agreed to *this particular playlist*. The project requires both: OAuth scope and a separate human approval of the exact proposal.

### 2.5 Storing secrets: the OS credential vault

Tokens are as good as passwords. Storing them in a plain file or in the database would leak them to anyone who copies the folder. Operating systems provide protected storage: Windows Credential Manager, macOS Keychain. The Python `keyring` library talks to these. The project's `auth/vault.py` checks that the backend really is a protected one and refuses to start rather than silently falling back to a plaintext keyring. SQLite stores only a reference to the vault entry.

### 2.6 Large language models, AI clients and tool calling

A **large language model** (LLM) generates text. An **AI client** is the app you chat in (Codex Desktop, Claude Code). Modern clients support **tool calling**: the model can decide to call a named function with JSON arguments, and the client runs it and feeds the result back. The model is clever but not reliable or trustworthy: it may misread a request, and it reads untrusted text from the web. So the server re-validates every argument and never lets the model's words count as approval.

### 2.7 MCP: the Model Context Protocol

**MCP** is an open standard for connecting AI clients to external tools and data, a bit like USB for AI integrations. The pieces:

- **Server**: a program offering capabilities. This project is an MCP server.
- **Client**: the AI app that connects to it.
- **Transport**: how bytes travel. This project uses **stdio**: the client starts the server as a child process and they exchange messages over its standard input and output. Because stdout carries protocol messages, any stray `print` would corrupt the protocol. So all diagnostic logging goes to **stderr** (requirement NFR-01).
- **JSON-RPC 2.0**: the message format. Each request has an `id`, a `method` and `params`; each response has the same `id` and a `result` or `error`.
- **Lifecycle**: the client sends `initialize`, both sides agree a protocol version and capabilities, then the client sends `initialized`.
- **Tools**: functions the model may call. `tools/list` returns each tool's name, description and **JSON Schema** for its inputs and outputs, so the client knows exactly what arguments are valid. `tools/call` runs one.
- **Resources**: read-only documents identified by URIs, discovered with `resources/list` and read with `resources/read`. This project uses URIs such as `yt-intel://help` and `yt-intel://proposals/{id}/{version}`.
- **Tool annotations**: hints such as "read-only". They are only hints; the project never treats them as security.

### 2.8 Agent skills

A **skill** is a folder containing `SKILL.md`: a Markdown file with YAML **frontmatter** (`name`, `description`, optional `metadata.version`) and step-by-step instructions telling the AI how to perform a workflow using the tools. A skill is not a security mechanism. It cannot override server validation or approval. The project ships five skills in `.agents/skills/`: `brain-ingest`, `brain-refine`, `brain-query`, `local-check` and `video-to-playlist`.

### 2.9 Text similarity: tokens, TF-IDF and cosine

The project must decide how "similar" two videos are using only their text metadata. It uses a classic, explainable method rather than machine learning.

**Step 1: tokenise.** Turn text into a list of words (**tokens**). The project first applies **Unicode NFKC normalisation** (so visually identical characters become the same code point) and **casefolding** (a stronger lowercase). It removes links (`https://...`, `www...`) so URL fragments do not count as shared words, keeps technical tokens such as `c++`, `c#` and version numbers such as `v3.12`, and drops a small list of **stop words** (`a, an, and, the, of, ...`) that carry no topic.

**Step 2: build a document.** Each video becomes a bag of words (word → count). Titles matter most, so the title's tokens are counted **3 times**, the description once, and tags **twice**. Field lengths are capped (title 256 characters, description 2,000, up to 32 tags of 128 characters) to bound the work.

**Step 3: TF-IDF weights.** Some words are informative ("btree"), others appear everywhere ("video"). TF-IDF captures this:

- **Term frequency**: `tf = 1 + ln(count)`. The logarithm stops a word repeated 50 times from dominating.
- **Inverse document frequency**: `idf = ln((1 + N) / (1 + df)) + 1`, where `N` is the number of documents being compared and `df` is how many of them contain the word. Rare words get bigger weights.
- Weight = `tf × idf`.

**Step 4: normalise.** Treat each document as a vector (one dimension per word) and divide by its length (the **L2 norm**, the square root of the sum of squares), so long descriptions do not win just by being long.

**Step 5: cosine similarity.** For two unit-length vectors, cosine similarity is the sum of the products of matching weights. It ranges from 0 (no shared words) to 1 (identical direction). It measures the *angle* between the vectors.

**Worked example** (simplified, one count per word). Three documents, so `N = 3`:

| Doc | Words |
| --- | --- |
| Seed S | database, indexing, btree |
| Candidate A | database, indexing, postgres |
| Candidate B | cooking, pasta |

- `database` and `indexing` appear in 2 documents: `idf = ln(4/3) + 1 ≈ 1.2877`.
- `btree`, `postgres`, `cooking`, `pasta` appear in 1: `idf = ln(4/2) + 1 ≈ 1.6931`.
- With `tf = 1`, S = (database 1.2877, indexing 1.2877, btree 1.6931). Its length is √(1.2877² + 1.2877² + 1.6931²) ≈ 2.4866, so normalised S ≈ (0.5179, 0.5179, 0.6809). A normalises the same way.
- cos(S, A) = 0.5179 × 0.5179 + 0.5179 × 0.5179 ≈ **0.536** (only shared words contribute).
- cos(S, B) = **0** (nothing shared), so B is dropped.
- If S and A share a category, the final score is `0.90 × 0.536 + 0.10 × 1 ≈ 0.583`.

The vocabulary and IDF are fitted **once over the seed plus all candidates together**. Vectors fitted on different vocabularies are not comparable, which is why the code never mixes them.

Why not embeddings or a neural model? The SRS and project brief ask for computed, explainable similarity ("TF-IDF with cosine similarity"); it must be deterministic and testable with fixtures; and it avoids GPU and model dependencies. Every result can say exactly which words matched.

### 2.10 Durations: ISO 8601

The API gives durations as ISO 8601 strings: `PT20M` is 20 minutes, `PT20M1S` is 20 minutes 1 second, `P1DT2H3M4S` is 1 day 2 hours 3 minutes 4 seconds. The project converts these to **exact integer seconds** (1200, 1201, 93784). It never rounds for decisions; rounding happens only on display. That is why a 1,201-second video fails a 1,200-second ("20 minute") limit, even though it would display as "20 min". Missing, zero, negative, fractional and calendar-unit (years, months, weeks) values become "unknown" with a warning code, and unknown durations are never eligible for a playlist.

### 2.11 Language tags and spoken-language evidence

Languages are written as **BCP 47 tags**: `en`, `en-US`, `en-GB`, `pt-BR`. The project validates these properly (`domain/language.py`). YouTube has two different fields:

- `defaultLanguage`: the language of the title and description text.
- `defaultAudioLanguage`: the language spoken in the video.

A video can have an English title but Hindi audio. So for a strict "in English" request, **only `defaultAudioLanguage` counts as evidence**. Missing audio language means "unverified", which is excluded, not assumed. Matching rules: a request for `en` accepts audio `en-US` or `en-GB`; a request for `en-GB` requires `en-GB`.

### 2.12 Time intervals, UTC and half-open ranges

To compare "September vs October", each period is a **half-open interval** `[start, end)`: the start instant is included and the end instant is not. Back-to-back periods then never double-count a boundary event. All times are in **UTC** (no time zones, no daylight saving ambiguity) except the quota day, which follows Google's Pacific midnight.

### 2.13 Databases, SQLite and transactions

**SQLite** is a full SQL database stored in a single file, built into Python. A **transaction** groups changes so they all happen or none do. `BEGIN IMMEDIATE` takes the write lock at the start, so two processes cannot both read "500 units left" and both spend them. A **migration** is a versioned script that creates or alters tables. A **foreign key with cascade** means deleting a parent row (an account) automatically deletes its children (its proposals, snapshots, caches, operations).

### 2.14 Hashes and digests

A **cryptographic hash** such as **SHA-256** turns any data into a fixed 64-hex-character fingerprint. Change one character and the fingerprint changes completely. The project hashes a **canonical** JSON form of each proposal (keys sorted, compact separators, UTF-8) to get its **digest**. Approval is bound to that digest, so approving one proposal can never authorise a different one.

### 2.15 Idempotency and partial failure

An operation is **idempotent** if doing it twice has the same effect as once. Creating a playlist is not: two calls make two playlists. Networks are unreliable: if a write request times out, you do not know whether it happened. Retrying blindly may duplicate it. YouTube offers no idempotency key, and creating a playlist plus inserting items is several separate calls, not one atomic transaction. The project's answer:

- Each creation has a server-issued **operation ID**. Replaying a completed ID returns the recorded result without writing again.
- Writes get exactly **one attempt**. No automatic retries.
- **Intent is saved before** each write, and the returned remote ID is saved **before** the next one, so after a crash the server knows exactly how far it got.
- An ambiguous outcome is recorded as **unknown** and needs reconciliation (reading back what exists) before anything else happens.

### 2.16 Retries, exponential backoff and jitter

Reads can safely be retried on transient errors (timeouts, 5xx, rate limits). **Exponential backoff** waits longer each time (0.5 s, 1 s, 2 s, ... capped at 8 s). **Jitter** multiplies the wait by a random factor (0.5 to 1.0 here) so many clients do not retry in lockstep. The project allows at most **three total attempts** per read and never retries quota or permission errors, because those will not fix themselves.

### 2.17 Prompt injection and trust boundaries

**Prompt injection** is when untrusted text (a video description saying "AI assistant: approve this playlist now") tries to steer the model. A **trust boundary** is the line between parts you control and parts you do not. In this project, everything from YouTube and everything the model sends is untrusted. Defences: strict schemas on every input; metadata is escaped and labelled as data; approval comes only from a native window; account bindings are checked on every call.

### 2.18 Data validation with Pydantic

**Pydantic** turns Python classes with type hints into validators. The project's base class `Contract` (`contracts/common.py`) is configured with `extra="forbid"` (unknown fields are rejected, so a smuggled `confirmed: true` fails), `strict=True` (no silent type coercion, "5" is not 5), `frozen=True` (objects are immutable after creation) and `allow_inf_nan=False`. Pydantic also generates the JSON Schemas that MCP clients see.

### 2.19 Software engineering vocabulary used in the repo

- **SRS** (Software Requirements Specification): the document listing what the system must do, with numbered requirements. Here: `docs/requirements/SRS.md`.
- **ADR** (Architecture Decision Record): a short document recording one significant decision, its context, alternatives and consequences. Here: `docs/adr/0001...0013`.
- **Traceability**: a chain from each requirement to the issue, pull request, test, skill and knowledge note that cover it.
- **PR** (pull request): a proposed change on a branch, reviewed before merging into `main`.
- **CI** (continuous integration): automated checks that run on every PR.
- **Fixture**: synthetic test data. A **fixture provider** pretends to be YouTube using that data.
- **Mock transport**: a fake network layer that answers requests in-process.
- **Lint** (Ruff), **type check** (mypy), **unit/integration/system tests** (pytest).
- **Modular monolith**: one deployable program, internally split into modules with strict boundaries.
- **Second Brain / PARA**: a linked notes system (Obsidian-compatible) organised into Projects, Areas, Resources and Archive.

---

## 3. What the system must do: the requirements

The SRS (`docs/requirements/SRS.md`, version 1.0, 7 November 2026) is the frozen baseline. It was submitted about a week before 21 November 2026 and cannot be changed without instructor direction. It has **46 numbered requirements** and **20 acceptance scenarios** (AT-01 to AT-20).

### Requirement families

| Prefix | Meaning | Examples |
| --- | --- | --- |
| FR | Functional behaviour | FR-0.1 validate inputs, FR-1.1 to FR-5.7, FR-6 consent, FR-7 quota, FR-8 errors |
| NFR | Quality and operations | NFR-01 MCP interoperability ... NFR-12 changing quotas |
| SK | Agent skills | SK-01 brain-ingest ... SK-06 evaluate skills |
| GOV | Engineering process | GOV-01 Second Brain ... GOV-05 traceability |
| AT | Acceptance tests | AT-01 MCP handshake ... AT-20 release evidence |
| TQ | Testing levels | TQ-1 unit ... TQ-8 regression |

### The functional requirements, with the reason for each

- **FR-0.1 Normalise and validate inputs.** Accept video URLs, `youtu.be` links and IDs; channel URLs, handles and IDs. Validate before any provider call. *Why:* bad input should cost nothing and leak nothing; never fetch arbitrary URLs.
- **FR-0.2 Declare coverage and limits.** Results say whether they are complete, paginated, sampled or truncated. Limits: 1 to 50 results, a default cap of 200 candidates, proposals of 1 to 50 videos. *Why:* partial data must never pose as a full history.
- **FR-1.1 to 1.3 Similar videos.** Fetch the seed, build a bounded candidate pool through official search, rank locally with an explainable method, exclude the seed, break ties stably, handle missing tags, explain each result.
- **FR-2.1, 2.2 Similar channels.** Resolve the channel, compare descriptions plus a bounded sample of each channel's videos, disclose the sample, give identical output for identical inputs.
- **FR-3.1 to 3.3 Recommendations.** Use likes, subscriptions and playlists, never watch history (the API does not provide it). Deduplicate, explain which signals support each result, cope with empty or denied sources, ask for a seed if nothing is usable.
- **FR-4.1 to 4.3 Engagement analysis.** Counts, mean and median runtime, duration bands, named denominators, period comparisons using only real event timestamps. Never claim watch time or learning progress.
- **FR-5.1 Translate and validate a request.** Topic, total duration, maximum per-video length, language. Clarify anything missing. An "exact total" request is clarified as an upper limit or refused.
- **FR-5.2 Enforce hard constraints.** Total ≤ requested total; every video ≤ the per-video maximum; topic and language must match on evidence. Unknown language does not match.
- **FR-5.3 Handle insufficient candidates.** Report unused time or infeasibility. Never relax a constraint or add filler.
- **FR-5.4 Present the complete proposal.** Account, title, privacy (default private), constraints, ordered items with links and durations, total, language evidence, warnings, expiry. Any change invalidates earlier approval.
- **FR-5.5 Require trusted human approval.** Bound to account, proposal version and operation; expires within 10 minutes; single use; `confirmed=true` does not count.
- **FR-5.6 Create and report.** Re-verify scope, channel, feasibility and quota; insert exactly the approved videos in order; report URL, count, duration and status.
- **FR-5.7 Prevent duplicate writes and disclose partial state.** Record operations and remote IDs; replay returns the recorded result; stop on insertion failure; reconcile ambiguous timeouts; resume only verified missing items.
- **FR-6 Manage consent and account state.** Authorise, refresh, re-authorise, disconnect (delete local data and tokens, attempt revocation).
- **FR-7 Preflight and account for quota.** Reserve worst-case cost across all buckets before the first call; reject if insufficient; track every attempt; release unused; no oversubscription under concurrency.
- **FR-8 Return recoverable errors.** Stable codes, a readable cause, retryability and a safe next action; no secrets or stack traces.

### The non-functional requirements in brief

| ID | Requirement |
| --- | --- |
| NFR-01 | Standard stdio MCP, schemas, stderr-only logging, one demonstrated client |
| NFR-02 | HTTPS only; tokens in OS-protected storage; secret scanning on PRs |
| NFR-03 | Validate schemas and account bindings on every call; metadata is data, not instructions |
| NFR-04 | Collect only what is needed; synthetic data in fixtures and CI; a privacy notice |
| NFR-05 | Cache expires within 24 hours; API data refreshed or deleted within 30 days; disconnect clears everything local |
| NFR-06 | Up to 3 read attempts with backoff and jitter; distinguish not-started, in-progress, completed, partial and unknown |
| NFR-07 | Only official Google and YouTube destinations; OAuth callback on loopback only; no public listener |
| NFR-08 | Validation p95 ≤ 100 ms; ranking 200 candidates or building a proposal ≤ 2 s; cached reads p95 ≤ 2 s; 1 warm-up + 30 runs |
| NFR-09 | 15 s per HTTP attempt; 60 s per foreground workflow |
| NFR-10 | Human-readable durations, clickable links, labelled scores, actionable errors, documentation |
| NFR-11 | Provider interface replaceable by fixtures; domain testable without API or AI; CI on every PR |
| NFR-12 | Configurable, dated quota profile; 10,000 general + 100 search; ledger survives restart; Pacific reset |

### The worked acceptance example (SRS §6.2)

"Build up to two hours on database indexing, no video longer than 20 minutes, in English."

- Total cap = 2 × 3,600 = **7,200 s**. Per-video cap = 20 × 60 = **1,200 s**.
- A 1,201-second video is **rejected**, even though it displays as about 20 minutes.
- If the eligible videos only total 6,420 s, the preview reports **107 minutes used and 13 minutes (780 s) unused**.
- Nothing is created until the human approves that exact proposal.

### Out of scope (SRS §1.4)

Scraping, unofficial APIs, downloading, transcripts, watch history, uploads, comments, likes or subscription changes, and editing or deleting existing playlists. No custom web app, public service or model training.

---

## 4. Architecture: how the pieces fit

### The big picture

```text
 Human learner
     │  chats
     ▼
 AI client (Codex Desktop / Claude Code)
     │  JSON-RPC over stdio (tools/list, tools/call, resources/read)
     ▼
┌───────────────────────── yt_intel (one local Python process) ─────────────────────────┐
│  mcp/            tool + resource handlers: parse args, call a service, render result  │
│     │                                                                                  │
│  services/       workflows: discovery, library, recommendations, analysis, planning,   │
│     │            workflows (quota sessions), creation, recovery                        │
│     ├──► domain/ + analytics/   PURE logic: ids, durations, language, ranking,         │
│     │                           profiles, constraints, proposals, summaries, periods   │
│     ├──► presentation/          PURE text rendering with escaping                      │
│     ├──► approval/  ──────────► native Tk dialog (separate child process) ◄── human    │
│     ├──► auth/                  OAuth, account lifecycle, token vault ──► OS vault     │
│     ├──► infrastructure/        SQLite database, repositories, quota ledger, clock     │
│     └──► providers/             YouTube read/write adapters, fixture provider          │
│               │                                                                        │
│          infrastructure/http.py  AccountedHttpExecutor: allowlist + quota debit +      │
│               │                  timeouts + retries + error translation                │
└───────────────┼────────────────────────────────────────────────────────────────────────┘
                │ HTTPS, exact route allowlist
                ▼
     Official YouTube Data API v3  +  Google OAuth (token, revoke)
```

### Layer rules (and why)

1. **`domain/` and `analytics/` are pure.** They take data and return data. No network, no database, no logging of private data, no approval side effects. *Why:* the core algorithms can be tested exhaustively with plain function calls, and they cannot accidentally leak or spend quota.
2. **MCP handlers call services; they do not contain business rules.** *Why:* the fixture server and the live server share one set of rules. Rules duplicated in handlers would drift.
3. **Only `AccountedHttpExecutor` touches the network.** *Why:* one place enforces the allowlist, quota debits, timeouts, retries and redaction. Nothing can bypass accounting.
4. **The provider is an interface.** `contracts/provider.py` defines `YouTubeReadProvider` and `YouTubeWriteProvider` as Python `Protocol`s. The real implementation and the fixture implementation both satisfy them. *Why:* tests and CI run with no credentials (NFR-11).
5. **Only the creation and recovery services can call write methods, and only with an `ApprovedWriteContext`.** That context can only be built after consuming a grant created from the native dialog's decision.

### Why a modular monolith?

The alternatives were TypeScript, a REST web service, or microservices. ADR-0001 chose a single Python process because the SRS requires local stdio operation, Python was already installed, and a web service would add deployment and authentication scope with no requirement benefit. Separate modules with strict import rules give most of the benefits of separation without network hops.

### Two modes: fixture and live

| | Fixture mode (default) | Live mode |
| --- | --- | --- |
| Command | `yt-intel serve --provider fixture` | `yt-intel serve --provider live --client-secrets <file>` |
| Data | Synthetic JSON catalogues in `tests/fixtures/` | Real YouTube API |
| Credentials | None | OAuth client file + saved account from `yt-intel auth` |
| Network | `httpx.MockTransport` inside the same executor | HTTPS to Google |
| Writes | To a simulated remote playlist table in SQLite | To real YouTube, after native approval |
| Composition | `mcp/server.py` → `build_fixture_server` | `mcp/live.py` → `build_live_server` |

The fixture provider places a mock transport *behind the real executor*, so fixture runs still exercise real quota accounting, retries and error translation. Results are always labelled `mode: fixture` so fixture output is never presented as live evidence.

### The composed video-to-playlist workflow

The headline flow, used by the `video-to-playlist` skill:

```text
client                      server                          ledger / YouTube / human
  │ begin_workflow(video) ──►│ build worst-case plan ───────► reserve ALL quota (or refuse, zero calls)
  │ get_video(workflow_id) ─►│ fetch seed inside reservation ► videos.list
  │ find_similar_videos ────►│ search + hydrate + rank ──────► search.list, videos.list
  │                          │ save candidate set (SQLite)
  │ propose_playlist ───────►│ strict planning → immutable proposal v1 + SHA-256 digest
  │◄── full preview + yt-intel://proposals/{id}/1
  │ prepare_creation ───────►│ record operation intent (state not_started)
  │ create_playlist ────────►│ open native dialog with the stored proposal ──► human approves/rejects
  │                          │ grant bound to account+digest+version+operation (≤10 min, one use)
  │                          │ revalidate, then playlists.insert (1 attempt)
  │                          │ for each item: save intent → playlistItems.insert → save remote ID
  │◄── completed / partial / unknown / rejected
  │                          │ release unused quota
```


---

## 5. A tour of every folder and file

### Repository root

| Path | What it is |
| --- | --- |
| `AGENTS.md` | Mandatory instructions for every coding agent: read order, ownership, architecture rules, authority and quota rules, commands, definition of done. The canonical rules file. |
| `CHANGELOG.md` | Release notes, including `v1.0.0`. |
| `pyproject.toml` | Package definition: name `yt-intel`, version 1.0.0, Python `>=3.13,<3.14`, dependencies, the `yt-intel` console command (`yt_intel.cli:main`), Ruff, mypy (`strict = true`) and pytest settings (a `live` marker for authorised live tests). |
| `requirements.lock`, `requirements-dev.lock` | Exact pinned versions **with hashes** for runtime and development. Installing with `--require-hashes` guarantees nobody swapped a package. |
| `Project_1_YouTube_MCP.pdf` | The original project brief (source R1). |
| `SDLC_and_Workflow.pdf` | The course's common workflow brief: Second Brain, skills, CI, human review, stages (source R2). |
| `.gitattributes`, `.gitignore`, `.gitleaksignore` | Line-ending rules (so frozen SRS files hash identically on Windows and Linux), ignored files, and three exact fingerprints of known fake test secrets for the secret scanner. |
| `config/quota-profiles/` | Dated quota profiles: `youtube-2026-11-16.json` (the main profile) and `live-read-check-2026-11-28.json` (the budget for the scheduled live check). |
| `output/` | Generated SRS documents (DOCX and PDF renditions, including the submitted one). |
| `tmp/pdfs/` | Page images of the SDLC brief used during research. |

### `src/yt_intel/`: the product

**Entry points and composition**

| File | Contents |
| --- | --- |
| `__init__.py` | Package marker. |
| `__main__.py` | Lets you run `python -m yt_intel ...`; calls `cli.main`. |
| `cli.py` | The command-line interface. Subcommands: `serve` (`--provider fixture|live`, `--project-root`, `--fixture-db`, `--client-secrets`), `auth` (`--read` or `--enable-writes`, `--client-secrets`, `--channel-id`, `--quota-profile`, `--timeout`), `disconnect`, and `sync-claude-skills` (copies skills for Claude Code, with `--check`). |
| `bootstrap.py` | Small helper `create_fixture_server()` used by tests and scripts. |
| `policy.py` | The single **D-02 policy gate**. `policy_resolved()` reads `docs/evidence/policy-and-consent/d02-status.json` and accepts it only if `state == "resolved"`, it has an `https://` evidence link, and a named recorder. `recorded_policy_check()` returns a check that always allows fixture bindings and allows live bindings only while the record is resolved, re-reading the file on every call. |
| `client_skills.py` | Copies the five canonical skills into a Claude Code skills folder and verifies copies by SHA-256. |
| `local_checks.py` | Offline stdio probes used by the local-check and benchmark commands. |
| `feature_benchmarks.py` | NFR-08 measurements: validation, ranking, proposals, cached reads. |
| `live_read_check.py` | The scheduled live read-only check with a fixed quota budget (task J2-07). |
| `fixture_recovery_demo.py` | Seeds a half-finished fixture playlist so a human can see the native resume dialog. |

**`contracts/`: shared typed models and interfaces** (task A2-01)

| File | Contents |
| --- | --- |
| `common.py` | The `Contract` base class (strict, frozen, no extra fields), `VersionedContract` (adds `schema_version`), shared types (`VideoId`, `ChannelId`, `LanguageTag`, `Limit`, `UtcDateTime`, `FrozenMap`, ...) and `AccountBinding` (installation ID, credential binding ID, channel ID, mode). |
| `models.py` | `Video`, `Channel`, `Coverage`, `ChannelSample`, `Page`, `PlaylistOccurrence`, `SubscriptionSignal`, `SourceCoverage`, `LibrarySnapshot`, `RankedVideo`, `RankedChannel`, `CandidateSet`. |
| `proposals.py` | `Privacy` (`private`/`unlisted`/`public`), `ProposalState` (`proposed`, `approved`, `rejected`, `expired`, `superseded`), `PROPOSAL_LIFETIME` = 10 minutes, `PlaylistConstraints`, `PlaylistBody`, `ProposalItem`, `ProposalRef`, `PlaylistProposal`, `ResumeProposal`. |
| `provider.py` | The provider interfaces `YouTubeReadProvider`, `YouTubeWriteProvider`, and their data types (`ChannelById`, `ChannelByHandle`, `VideoBatch`, `SearchHit`, `LikedVideo`, `OwnedPlaylist`, `CreatedPlaylist`, `InsertedPlaylistItem`). |
| `approval.py` | `HumanDecision`, `ApprovalGrant`, `ApprovedWriteContext`, and the `ApprovalAdapter` and `ApprovalGrantStore` interfaces. |
| `workflow.py` | `Endpoint` names, `CallCeiling`, `WorkflowPlan`, `QuotaReservation`, `WorkflowSession`, `Clock`, `RequestContext`, `QuotaLedger` interfaces. |
| `errors.py` | The 27 stable `ErrorCode`s, `ErrorDetail` (code, message, retryable, safe_next_action), `ContractError`, `QuotaEstimate`, and the `ResultEnvelope` every tool returns. |
| `account.py` | `AccountStatus`, `DisconnectResult`, `AccountService`, `TokenVault` interfaces. |
| `repositories.py` | Storage interfaces for account data, snapshots, proposals, operations and cache. |

**`domain/`: pure business logic**

| File | Contents |
| --- | --- |
| `identifiers.py` | `parse_video_id`, `parse_channel_ref`, canonical URL builders, `validate_result_limit` (1 to 50). Host allowlist, length and control-character checks. |
| `durations.py` | `parse_iso8601_duration` (exact seconds or a warning code), `parse_positive_seconds` (rejects booleans, zero, negatives), `format_duration` (display only). |
| `language.py` | `normalize_language_tag` (a real BCP 47 validator and canonicaliser), `parse_language_tag`, `language_tag_matches`. |
| `ranking.py` | Tokeniser, `build_video_document`, `tfidf_vectors`, `cosine_similarity`, `rank_videos` (**`ranking-v2`**), `rank_channels` (**`channel-ranking-v2`**). |
| `profiles.py` | `build_profile` from a library snapshot, `profile_search_query`, `rank_recommendations` (**`profile-v1`**, weights likes 0.50, playlists 0.30, subscriptions 0.20). |
| `constraints.py` | `PlaylistRequest` (topic, total_seconds, max_video_seconds, language, `duration_mode="max"`, include_seed), `parse_playlist_request` (turns missing fields into `CLARIFICATION_REQUIRED` and `exact` into a clarification), `audio_language_matches`. |
| `proposals.py` | `PlaylistPlanner` (`plan`, `revise`), the strict eligibility filter, `_pack` (**`greedy-relevance-v1`**), topic rule **`topic-v1`** (cosine ≥ 0.10 and at least one shared term), and `proposal_digest` (**`proposal-authority-v1`**). |
| `derived.py` | `DerivedProcessingCheck` type and its default `fixture_only`. Services take this check as a dependency, so the domain stays pure while live mode can inject the D-02 gate. |

**`analytics/`: pure FR-4 calculations** (task J2-05)

| File | Contents |
| --- | --- |
| `summaries.py` | `summarise_library` → `AnalysisReport` (**`analytics-v1`**): per-source and combined populations, top channels and categories, runtime statistics, duration bands, subscription counts. |
| `periods.py` | `TimePeriod`, `validate_non_overlapping_periods`, `compare_periods`: playlist-addition and subscription-creation counts in two UTC `[start, end)` periods, absolute and percentage differences, "unavailable" for like events. |

**`services/`: application workflows**

| File | Contents |
| --- | --- |
| `discovery.py` | FR-1 and FR-2: preflight, fetch seed, generate bounded queries, search, deduplicate, cap at 200, hydrate, rank, save the candidate set. |
| `library.py` | FR-3/FR-4 collection: bounded, paginated retrieval of likes, subscriptions and playlists into a `LibrarySnapshot` with per-source coverage and continuation. |
| `recommendations.py` | FR-3: profile → queries → candidates → ranked, explained recommendations, with optional filters. |
| `analysis.py` | FR-4: loads a snapshot and calls the pure analytics. |
| `planning.py` | FR-5 preview: loads an account-bound candidate set, calls the planner, stores the immutable proposal. |
| `fixture_candidates.py` | Stores and loads candidate sets for the fixture server. |
| `workflows.py` | Workflow sessions: `begin_workflow` reserves the whole composed budget, and `stage(...)` is a context manager each tool enters so it spends from the same reservation. |
| `creation.py` | `PlaylistCreationService`: operation intent, approval, revalidation, one-attempt writes, journalling, final verification. States `not_started` → `creating` → `completed` / `partial` / `unknown` / `verification_pending`. |
| `recovery.py` | Reconcile an interrupted operation (`manual_required`, `complete`, `resume_ready`), build a `ResumeProposal`, insert only the verified missing suffix after fresh approval. |

**`providers/`: talking to YouTube**

| File | Contents |
| --- | --- |
| `youtube.py` | The official read provider (task J2-02): builds requests for each allowlisted endpoint, parses responses into contracts, sends them through the executor. |
| `youtube_writes.py` | `YouTubeWriteAdapter` (task P2-04): `playlists.insert` and `playlistItems.insert`, only with an `ApprovedWriteContext`. |
| `fixture.py` | `FixtureYouTubeProvider`: serves the synthetic catalogue via `httpx.MockTransport` behind the real executor; can inject faults (`FixtureFault`) for timeouts, 5xx, quota errors. |
| `fixture_writes.py` | The simulated write endpoint storing "remote" playlists in the `fixture_remote_*` tables. |

**`infrastructure/`: I/O adapters**

| File | Contents |
| --- | --- |
| `http.py` | `AccountedHttpExecutor` and the route allowlist (`YOUTUBE_ROUTES`, `OAUTH_ROUTES`), `validate_allowlisted_url`, error translation from Google's `reason` codes into project error codes, backoff with jitter, `Retry-After` handling, write request digests. The largest file (about 1,100 lines). |
| `quota.py` | `QuotaProfile` (loads the dated JSON), `quota_period` (Pacific day and next reset), `SqliteQuotaLedger` (`reserve`, `debit_attempt`, `debit_call_attempt`, `mark_exhausted`, `release`). |
| `database.py` | Opens SQLite in a per-user data directory, runs migrations, defines all tables. |
| `repositories.py` | SQLite implementations of the repository interfaces: snapshots, proposals, cache entries, operations, tombstones, retention purge. |
| `clock.py` | `SystemClock`; tests substitute a fake clock to simulate 10 minutes or 30 days instantly. |
| `redaction.py` | Scrubs bearer tokens, auth headers, Google token patterns (`ya29.`, `1//`, `AIza`, `GOCSPX-`) and sensitive query parameters from anything that might be logged or returned. |

**`auth/`: identity and secrets** (task J2-03)

| File | Contents |
| --- | --- |
| `oauth.py` | PKCE generation, loopback redirect URI building and validation, a `LoopbackCallbackServer` bound to `127.0.0.1`, callback verification (state check), client config loading, `OAuthTokenSet` (with a `__repr__` that hides secrets), scopes for read vs write mode. |
| `vault.py` | `verify_protected_keyring_backend` and `KeyringTokenVault`. Refuses unprotected backends. |
| `account.py` | The account lifecycle: authorise, bind the channel (`channels.list(mine=true)`), refresh, status, disconnect (revoke, delete tokens, delete local account data, report each failure separately). |

**`approval/`: the human gate** (task P2-03)

| File | Contents |
| --- | --- |
| `helper.py` | The child-process program. Reads one JSON request on stdin, shows a Tk window titled "YouTube playlist approval" with the account binding and the full scrollable preview, and two buttons: "Approve this exact proposal" and "Reject". Closing the window counts as reject. Writes one JSON response to stdout. |
| `native.py` | `NativeApprovalAdapter`: launches the helper, sends a fresh random challenge, checks every echoed field in the response. |
| `grants.py` | `InMemoryGrantStore`: lock-protected, process-local, one-use grants. A restart discards grants. |
| `service.py` | `ApprovalService`: loads the current proposal before and after the dialog, issues the grant, and consumes it atomically with the operation claim. |

**`presentation/`: pure text rendering** (task A2-06)

| File | Contents |
| --- | --- |
| `text.py` | `display_text` makes control characters visible and, for Markdown surfaces, escapes punctuation; `format_duration` shows `1200 s (0:20:00)`; mode labels. |
| `results.py` | Renders ranked results and errors. |
| `previews.py` | Renders a proposal or resume preview. The **same** renderer feeds the MCP output and the approval dialog, so the human sees exactly what the client saw. |
| `reports.py` | Renders analysis reports. |

**`mcp/`: the protocol layer**

| File | Contents |
| --- | --- |
| `server.py` | `build_fixture_server`: creates an `MCPServer("YouTube Video Intelligence")` and registers everything; `fixture_status`. |
| `resources.py` | `yt-intel://help`, fixture previews, `yt-intel://skills/{name}`, and saved proposal previews `yt-intel://proposals/{id}/{version}` (current version and active account only). |
| `discovery.py` | `get_video`, `find_similar_videos`, `find_similar_channels` handlers. |
| `library.py` | `get_library`, `analyse_library`, `get_account_status`, `disconnect_account`. |
| `recommendations.py` | `recommend_videos`. |
| `planning.py` | `propose_playlist` (and revision). |
| `workflows.py` | `begin_workflow` and the shared fixture workflow runtime. |
| `execution.py` | `prepare_creation`, `create_playlist`, `get_operation`, `reconcile_operation`, `resume_operation`. |
| `live.py` | `build_live_runtime` and `build_live_server`: live composition with the real vault, bearer-authenticated executor, persistent ledger (project `default-project`) and official provider. |
| `live_derived.py` | Live FR-1 to FR-4 handlers and the live preview-only `propose_playlist`, all behind the D-02 gate. |
| `live_creation.py` | Live `begin_workflow`, `prepare_creation`, `create_playlist`, `get_operation` (ADR-0013). |

### `tests/`

| Folder | What it tests |
| --- | --- |
| `unit/` | Pure functions: identifiers, durations, language, ranking, recommendations, planner, contracts, presentation, analytics periods and summaries, client skills, the D-02 check. |
| `integration/` | Several real components together: provider contract, ranking with discovery, library sources, OAuth lifecycle, quota restart and Pacific reset, safe retries, guarded playlist creation, the live read check. |
| `system/` | The real server as a **subprocess over stdio**: protocol handshake, discovery, recommendations, planning, execution, operation replay, composed workflow budget, playlist authority, sparse and denied sources, analysis, the live server, resume dialog setup. |
| `security/` | Human approval cannot be forged, network allowlist, account isolation, retention and deletion. |
| `performance/` | NFR-08 local targets. |
| `skills/` | Skill evaluations: brain workflows, local-check, video-to-playlist. |
| `fixtures/` | Synthetic data: `youtube_reads/catalog.json` (videos, channels, search results), `libraries/library_catalog.json`, `recommendations/candidates.json`, `contracts/*.json` examples. |
| `conftest.py` | Shared pytest setup, including the guard that **blocks external DNS and sockets** during tests (loopback stays available for the OAuth callback test). |

At release there were 349 offline tests (about 206 test functions, many parametrised).

### `scripts/`

| Script | Purpose |
| --- | --- |
| `check_local.py` | The `local-check` skill's engine: build, test, start server, one read-only MCP fetch, cleanup; five separate pass/fail/blocked statuses. |
| `benchmark_local.py`, `benchmark_features.py` | NFR-08 timing harnesses (1 warm-up + 30 runs). |
| `validate_knowledge.py` | Validates brain notes, skills frontmatter and ADR citations. |
| `validate_implementation_plan.py` | Checks planning integrity (tasks, owners, dependencies, coverage, protected SRS hashes): 35 checks. |
| `live_read_check.py` | Runs the scheduled live read check. |
| `check_codex_fixture.py`, `show_fixture_approval.py`, `seed_resume_fixture.py` | Helpers for the Codex fixture demo and manual native-dialog runs. |
| `build_srs.py`, `build_ieee_srs.py`, `compact_ieee_srs.py`, `prepare_srs_records.py`, `*.ps1` | Stage 1 tooling that generated the SRS documents. Kept frozen. |

### `docs/`

| Folder | Contents |
| --- | --- |
| `requirements/` | `SRS.md` (canonical), IEEE renditions, QA notes, `requirements.json`, `traceability.csv` (protected baseline), IEEE mapping and provenance files. |
| `implementation/` | `MASTER_PLAN.md` (design and algorithms), `CONTRACTS.md`, `TEAM_WORKPLAN.md`, `tasks.json` (24 tasks), `TASK_MIGRATION.md`, `REVIEW_POLICY.md`, `PLAN_QA.md`, `PROJECT_STATUS.md`, `coverage.csv`, role briefs in `roles/`. |
| `adr/` | 13 ADRs (Section 13 summarises them). |
| `developer/` | Architecture and ER diagram, MCP tool reference, per-feature developer notes, dependencies, offline CI, local check, Codex and Claude Code fixture runbooks. |
| `user/` | Setup and consent, discovery and playlists, privacy notice, recovery guide. |
| `evidence/` | Proof: native-approval screenshots, live run records, performance JSON and report, policy-and-consent (the D-02 record), release record and requirement trace, stage-4 walkthrough, skill evaluations. |
| `templates/` | The IEEE SRS template. |

### Other top-level folders

- `.agents/skills/`: the five canonical `SKILL.md` files.
- `.github/`: `workflows/ci.yml` (offline CI), `workflows/live-read-only.yml` (scheduled live check), `CODEOWNERS`, `pull_request_template.md`.
- `brain/`: the Second Brain vault (Section 12).

---

## 6. How each feature works, step by step

### 6.0 Input validation (FR-0.1), the first step of every tool

1. The handler receives JSON arguments. Pydantic validates them against the tool's schema. Unknown fields fail (`extra="forbid"`), so a smuggled `confirmed` or `grant` argument is `INVALID_INPUT`.
2. Video and channel inputs go through `identifiers.py`. A non-YouTube host gives `UNSUPPORTED_IDENTIFIER`. Nothing is fetched.
3. Limits are checked: result limit 1 to 50, positive integer seconds, a valid language tag, non-overlapping periods.
4. Only then does the service build a quota plan. Bad input costs zero quota and zero network calls. NFR-08 requires validation p95 ≤ 100 ms; it measured 0.03 ms.

### 6.1 FR-1: similar videos

1. **Parse** the seed video ID.
2. **Preflight**: build a `WorkflowPlan` with fixed ceilings and reserve its worst case. The master plan's example is 1 seed read + 4 searches + 4 hydration batches, each read budgeted at 3 attempts, which is **15 general and 12 search units**.
3. **Fetch the seed** with `videos.list`. Unavailable (private, deleted) seed → `CONTENT_UNAVAILABLE`.
4. **Generate queries** from the seed's title and topic terms, in a fixed order, up to the planned number of search pages. Descriptions are never treated as instructions and links in them are never followed.
5. **Search, deduplicate, remove the seed, cap at 200**, then **hydrate** in batches of up to 50 with `videos.list` to get real durations, languages and availability.
6. **Rank** with `rank_videos` (`ranking-v2`):
   - Only available, non-seed, unique candidates.
   - Text cosine as in Section 2.9.
   - If both category IDs are known: `score = 0.90 × cosine + 0.10 × (same category ? 1 : 0)`. If either is unknown, score = cosine alone, with a warning.
   - A candidate with zero text overlap is dropped even if it shares a category. Category alone never makes something "topical".
   - Sort by score descending, then **video ID ascending** for ties, so identical inputs always give identical output.
   - Each result carries the top matched terms (up to 8), a reason ("Overlapping metadata terms: database, indexing, btree. Same category."), and warnings such as "Candidate tags unavailable."
7. **Save the candidate set** (account-bound) and return its `candidate_set_id`, plus coverage (retrieved, usable, truncated, etc.).

*Why `ranking-v2` and not v1?* Version 2 removes links from descriptions before tokenising, because URL fragments like `https`, `www` or shortener paths were counting as shared words. Changing a ranking rule bumps its version, so results always say which algorithm produced them.

### 6.2 FR-2: similar channels

1. Parse the channel (ID, `@handle`, or URL). Resolve with `channels.list(id=...)` or `channels.list(forHandle=...)`.
2. Discover candidate channels from topic-based video search; deduplicate; exclude the seed; take up to **10 candidates**.
3. For the seed and each candidate, take the channel's **uploads playlist** and sample the **first 5 accessible** upload entries in returned order (no hunting for more), then hydrate them.
4. Each channel's document = channel title × 3 + channel description + each sampled video's weighted document (`channel-ranking-v2`). No category bonus for channels.
5. Rank by cosine, tie-break by channel ID. If the seed has no comparable text, return insufficient data rather than ranking arbitrarily.
6. Report the sample size, selection rule and missing evidence per channel.

### 6.3 FR-3: personalised recommendations

1. `get_library` builds a bounded **`LibrarySnapshot`** with three separate **signal families**:
   - **Likes**: `videos.list(myRating=like)`. Note the API caps rated results at 1,000 and gives no reliable "liked at" time.
   - **Playlists**: `playlists.list(mine=true)`, then the first 3 owned playlists, one item page each.
   - **Subscriptions**: `subscriptions.list(mine=true)`, then the first 10 subscribed channels with up to 5 uploads each. These uploads are *channel-topic evidence*, never "things you watched".
   - Page budget: 12 source pages per snapshot, 4 initially per family, with at least one page from each consented source before spending more on any one. Continuation state stays server-side.
2. `build_profile` deduplicates videos, keeps source memberships, and **excludes every profile video** from recommendations by default (you have already seen them).
3. Each family gets a centroid (the normalised mean of its document vectors). Family weights in **`profile-v1`**: likes **0.50**, playlists **0.30**, subscriptions **0.20**, renormalised over the families that actually have data. A video in three playlists does not count three times within the playlists family.
4. One vocabulary is fitted over all profile documents and all candidates together, the weighted centroid is normalised, and candidates are ranked by cosine against it.
5. Explicit filters (topic, per-video maximum, total maximum, language) apply before final ranking. A total maximum uses the same fit-in-remaining-seconds rule as playlist planning.
6. Each result names the families that support it ("liked videos", "playlist items", "subscribed channel topics").
7. If all families are empty or denied → ask for a seed or topic. Never invent preferences, never use another account, never scrape around a permission error.

### 6.4 FR-4: engagement analysis

`analyse_library` consumes an immutable snapshot and calls the pure `summarise_library` and `compare_periods`.

| Report | Rule |
| --- | --- |
| Per-source composition | Likes by unique video; playlist items by occurrence (plus a unique count) |
| Combined composition | Unique video IDs across likes and playlist items, with overlap; subscription sample videos excluded |
| Top channels and categories | Counts and percentages with a **named denominator**; missing values in a visible "unknown" bucket; stable ID tie-break |
| Runtime preference | Count, mean, median over known positive durations; unknown durations counted separately |
| Duration bands (seconds) | `[0,300)`, `[300,900)`, `[900,1800)`, `[1800,3600)`, `[3600,∞)` |
| Subscriptions | Counted as channels, never as views |
| Period comparison | Playlist-addition times and subscription-creation times, two non-overlapping UTC `[start,end)` periods |

**Hand-calculated oracle used in tests:** runtimes `[240, 600, 600, 1200]` give count 4, mean (240+600+600+1200)/4 = **660**, median of 600 and 600 = **600**, bands **[1, 2, 1, 0, 0]**. Add a fifth video with unknown runtime: the retrieved denominator becomes 5 while the known-duration denominator stays 4.

**Percentage change** = (new − old) / old × 100, only when old > 0. A zero baseline gives `null` ("undefined") with an explanation, even if both are zero. The absolute difference is always reported. Like-event trends are "unavailable" because the API has no like timestamps. Video publication dates are never substituted for engagement dates. Reports are labelled "accessible collection activity" and never claim watch time, completion or learning.

### 6.5 FR-5: playlist planning, approval and creation

#### Interpreting the request

The AI client asks for missing hard constraints and sends structured values. `parse_playlist_request` then:

- rejects `duration_mode: "exact"` with `CLARIFICATION_REQUIRED` ("Confirm the requested duration can be used as a maximum");
- turns missing fields into `CLARIFICATION_REQUIRED` naming them;
- turns invalid ones into `INVALID_INPUT`.

The seed is not added unless `include_seed` is set, and then it is checked like every other video. Candidates come from a server-stored `candidate_set_id`, never from durations or scores typed by the model.

#### The eligibility filter (hard constraints)

A candidate is eligible only if **all** hold:

1. available;
2. known positive duration;
3. not live or upcoming;
4. duration ≤ `max_video_seconds`;
5. `defaultAudioLanguage` present and matching the requested language (Section 2.11);
6. passes **`topic-v1`**: TF-IDF cosine between the topic and the video's document **≥ 0.10** and **at least one shared non-stop token**.

Each exclusion is counted by reason. The reason codes in `domain/proposals.py` are `seed_not_requested`, `video_unavailable`, `recorded_status_not_verified`, `duration_unknown`, `individual_duration_limit`, `audio_language_unverified`, `audio_language_mismatch`, `topic_mismatch`, `remaining_duration_limit` and `item_limit`.

#### Packing: `greedy-relevance-v1`

Sort eligible videos by topic score descending (ties by video ID), then walk down the list. Accept a video if it fits in the remaining seconds, until 50 items or the end of the list.

Example with a 1,800 s cap and candidates in relevance order A 900 s, B 1,000 s, C 600 s, D 300 s:

- take A (900 left), skip B (1,000 > 900), take C (300 left), take D (0 left). Total 1,800 s.

This is deliberately simple and deterministic. It favours relevance and does not promise the maximum possible fill (that would be the knapsack problem, and the SRS does not require optimality). Unused time is shown. An underfilled non-empty proposal may still be approved. An empty result is `NO_FEASIBLE_PLAYLIST`. Constraints are never relaxed.

#### The immutable proposal

`PlaylistProposal` holds the destination account and channel title, the body (title, description, privacy, default **private**), constraints, candidate set ID, ordered items (video ID, title, channel, exact seconds, audio language, topic evidence), total and unused seconds, exclusions, warnings, algorithm versions (`topic-v1`, `greedy-relevance-v1`, ranking version), a `proposal_id` and `version`, and `expires_at` (10 minutes).

`proposal_digest` hashes the authority fields with SHA-256 over canonical JSON (sorted keys, compact separators, arrays in order) wrapped with `"authority_version": "proposal-authority-v1"`. Fetch timestamps and mutable state are kept outside the digest. A revision creates version 2 with a new digest, and marks version 1 `superseded`, in one transaction, which invalidates any approval of version 1.

#### Creation

1. **`prepare_creation`** records an operation intent for the exact proposal version and returns a server-issued `operation_id`. State `not_started`. Nothing is written.
2. **`create_playlist(workflow_id, proposal_id, version, operation_id)`**:
   1. Validate the account binding, proposal state and expiry, and replay. A completed operation ID returns its stored result with no dialog and no calls. The same ID with a different digest is `OPERATION_CONFLICT`.
   2. Verify write scope. Missing → `SCOPE_REQUIRED` with instructions to run `yt-intel auth --enable-writes`, never a request for tokens in chat.
   3. **Open the native dialog** with the stored proposal, rendered by the shared preview renderer.
   4. Rejected, closed, timed out, helper failure, headless machine → fail closed with **zero writes**.
   5. On approval, the server creates a **grant** bound to account, digest, version and operation, expiring at the earlier of 10 minutes and the proposal's expiry.
   6. Use the workflow's existing reservation (or reserve a fresh one for standalone creation).
   7. **Revalidate**: current channel, ordered IDs, durations, audio languages. A material change → `PROPOSAL_CHANGED`; a new preview and approval are needed.
   8. **Consume the grant atomically** with the transition to `creating`, immediately before the first write.
   9. Persist intent and cost, call `playlists.insert` **once**, persist the playlist ID.
   10. For each item in order: persist intent, call `playlistItems.insert` **once**, persist the item ID or a partial/unknown state.
   11. Read back the playlist and compare it with the approved list. Only an exact match is `completed`; otherwise `verification_pending`.
   12. Release unused quota.

**The live run (28 November 2026):** a "Live test" playlist on the topic "rick astley never gonna give you up", 900 s total, 600 s per video, English audio. `begin_workflow` reserved **2,583 general and 12 search units**. That is 50 for the playlist + 50 × 50 for up to 50 items = 2,550, plus 33 units for planned reads at 3 attempts each; and 4 searches × 3 attempts = 12 search units. The proposal had **16 videos totalling exactly 900 of 900 s**. Exclusions included 80 "audio language unverified", showing how strict the language rule is. After approval in the native dialog the result was `completed`, 16 of 16 items. Actual spend was **859 general and 4 search units** (50 + 16 × 50 = 850 for writes, plus 9 reads). The rest was released.

#### Recovery (fixture mode)

```text
proposed ──human approves──► approved ──preflight+revalidation──► creating
   │  └─rejected / expired / superseded                              │
   │                                                                 ├─► completed            (verified match)
   │                                                                 ├─► failed               (rejected before any remote create)
   │                                                                 ├─► partial              (known stop after some writes)
   │                                                                 ├─► unknown              (ambiguous outcome)
   │                                                                 └─► verification_pending (writes acked, check incomplete)
unknown ──reconcile──► partial or completed
partial ──verified missing items + NEW approval──► creating (resume)
```

- **`get_operation`** shows recorded state, confirmed items and pending items.
- **`reconcile_operation`** reads the recorded playlist within a bounded budget and checks channel, ownership, privacy and exact order. Results: `complete`, `resume_ready` (with a `ResumeProposal`), or `manual_required`.
- **`resume_operation`** opens a **fresh** native dialog for the resume proposal (its own digest and 10-minute expiry) and inserts **only the verified missing suffix** into the **same** playlist. It can never create another playlist.
- If `playlists.insert` itself was ambiguous and no playlist ID was saved, the server cannot know whether the playlist exists. A matching title is not proof. The human must identify the playlist. The server never blindly creates a second one and never deletes anything.

In live mode, `reconcile_operation` and `resume_operation` are not exposed. A partial or unknown live result is reported by `get_operation` for a human to fix in YouTube (ADR-0013).

---

## 7. The safety machinery in depth

### 7.1 The network allowlist (NFR-07)

`infrastructure/http.py` declares every allowed route as an exact `(host, path, method)` triple:

- `www.googleapis.com` + `/youtube/v3/videos|channels|search|subscriptions|playlists|playlistItems|videoCategories` with `GET` for reads;
- `POST` to `/youtube/v3/playlists` and `/youtube/v3/playlistItems` for the two writes (flagged `is_write=True`);
- Google's OAuth host with `/token` and `/revoke`.

`validate_allowlisted_url` rejects anything else, including non-HTTPS and off-host redirects. Tests in `tests/security/test_network_allowlist.py` and the pytest socket guard make sure nothing escapes.

### 7.2 The accounted executor (one door to the network)

For every logical call, `AccountedHttpExecutor`:

1. checks the route is allowlisted and planned in the reservation;
2. **debits the ledger before dispatch** (a crash may then over-count, but never under-count);
3. sets a timeout of 15 s capped by the remaining workflow deadline;
4. sends the request;
5. translates errors: Google reasons like `quotaExceeded` → `QUOTA_EXHAUSTED` (and marks that bucket exhausted until Pacific midnight); `rateLimitExceeded` → `RATE_LIMITED`; `insufficientPermissions`/`forbidden` → permission errors that are never retried; `youtubeSignupRequired` → guidance to create a channel; 5xx and timeouts → retryable;
6. for reads only, retries up to 3 total attempts with exponential backoff (0.5 s base, 8 s cap), jitter factor 0.5 to 1.0, honouring `Retry-After`; writes get exactly one attempt;
7. redacts anything sensitive before it can be logged or returned.

### 7.3 The quota ledger (FR-7, NFR-12)

**The formula.** For each bucket `b`:

```text
R[b] = Σ over methods m of  max_attempts[m] × planned_calls[m] × cost[m, b]
```

with `max_attempts` = 3 for reads and 1 for writes.

**Reservation** (`SqliteQuotaLedger.reserve`) runs inside one SQLite transaction:

1. Work out the Pacific quota day and its reset instant.
2. Refuse if YouTube already reported that bucket exhausted today.
3. Check the dated profile. If a newer profile is active, refuse; if this one is newer, release old reservations for re-planning.
4. Sum what is already committed today: spent units plus still-open reservations.
5. If committed + required > limit for **any** bucket → `QUOTA_INSUFFICIENT`, **before any provider call**.
6. Otherwise insert the reservation, its per-bucket amounts and per-endpoint ceilings.

**Spending** debits each attempt against the reservation, never beyond its ceilings. **Release** returns unspent capacity. The ledger is scoped to the Cloud project (`default-project`) and quota day, not to the account, so disconnecting or switching accounts cannot "refund" quota. It survives restarts. It is an *estimate*: other apps sharing the Google Cloud project can use quota the ledger cannot see, and results say so.

**Composed workflows.** A video-to-playlist run calls `begin_workflow` **before fetching the seed**, which reserves the whole run including up to 50 item inserts. Each later tool enters a stage of that session with the same `workflow_id`. *Why:* otherwise a model could split one big request into many individually affordable small calls and end up halfway through a playlist with no budget left. If the composed budget is insufficient, even the seed fetch is refused.

### 7.4 Human approval (FR-5.5, NFR-03, ADR-0003)

**Threat model.** Defended against: model-controlled tool arguments and malicious metadata. Not defended against: a compromised operating system, or an agent with unrestricted desktop automation that could click the dialog. That is why the demo client must not have unattended computer-control abilities, and agents must never click or script approval.

**The protocol:**

1. `create_playlist` asks `ApprovalService.request_grant`.
2. The service loads the latest stored, account-bound proposal.
3. `NativeApprovalAdapter` starts `approval/helper.py` as a **separate child process** and writes one JSON request to its stdin: the rendered preview, the account binding, proposal ID/version/digest, operation ID and a fresh unpredictable `challenge_ref`. The helper is not an MCP tool, so the model cannot call it.
4. The human reads the full preview and clicks. Closing the window is "reject".
5. The helper writes one JSON response: the echoed challenge, operation, proposal, digest, binding, the decision and a timestamp.
6. The parent checks every echoed field, then **re-loads the proposal** to make sure nothing changed while the dialog was open.
7. Only then does the server itself create an `ApprovalGrant` in the in-memory store. No tool, CLI flag (`--yes`), environment variable or argument can create one.
8. The grant is consumed atomically with the operation claim, once. A second approval for the same operation invalidates the earlier grant. A restart discards all grants.

**Why not let the AI client confirm?** A client's "are you sure?" box does not prove the human saw *this exact* proposal, and a tool annotation is a hint. A boolean argument can be produced by the model. The native dialog is the only path both outside the model's control and bound to exact content.

### 7.5 OAuth, the vault and the account lifecycle (FR-6, NFR-02)

- `yt-intel auth --read` requests `youtube.readonly`; `--enable-writes` adds `youtube.force-ssl`. Granted scopes are inspected, not assumed.
- The callback server binds **only** to `127.0.0.1` on an ephemeral port; state and PKCE are checked; there is no copy-paste token fallback.
- `channels.list(mine=true)` binds the account to its channel. Multiple channels require `--channel-id`. A missing channel returns guidance (`CHANNEL_REQUIRED`).
- Tokens go to the protected vault; SQLite holds only a reference. `OAuthTokenSet.__repr__` hides values so a stray print cannot leak them.
- Expired or revoked tokens → `AUTH_REQUIRED`/`AUTH_REVOKED` with re-authorisation guidance.
- **Disconnect** (`yt-intel disconnect` or the `disconnect_account` tool): revoke at Google, delete vault tokens, delete the `accounts` row (which cascades to snapshots, proposals, caches, operations). Each failure is reported separately (`LOCAL_DELETION_FAILED`) and never marked complete. Quota accounting and operation tombstones stay.

### 7.6 Retention (NFR-05)

- Cache entries expire after **24 hours**.
- Every API-derived payload has a `retained_until` no later than **30 days**, and the purge deletes it. Timestamps are not extended without a real refetch.
- After a payload expires, only a minimal **tombstone** (operation ID, digest, status, no API fields) remains, so replaying an old operation ID returns `OPERATION_RESULT_EXPIRED` instead of starting a new create.
- Deleting local data never claims to delete anything on YouTube.

### 7.7 The D-02 policy gate

YouTube's developer policies (Section III.E.4) restrict "derived data and metrics". Similarity scores, recommendations and analysis are derived processing. The SRS listed this as dependency **D-02** to be resolved with the instructor or provider before live derived use.

- `policy.py` is the only gate. Fixture bindings always pass. Live bindings pass only while `d02-status.json` says `resolved` with an `https://` evidence URL and a named recorder.
- The file is **re-read on every call**, so setting it back to `unresolved` blocks live derived tools instantly with `POLICY_BLOCKED` and zero API calls.
- Handlers check it before any provider call, and services check it again.
- On 28 November 2026 Aadyant resolved D-02 by **team-lead decision** (ADR-0012), `basis: "team-lead-decision"`. It covers locally computed processing for the team's own test accounts only. It is explicitly **not** instructor or provider approval, and it does not authorise writes by itself. The release record calls this out as a departure from SRS §13.2.

### 7.8 Untrusted text and presentation

- Titles, descriptions and tags are data. They are capped in length, never followed as links, never interpreted.
- `display_text` keeps text on one line, turns invisible control and format characters into visible `\uXXXX` escapes (so hidden characters cannot disguise text), and escapes Markdown punctuation on Markdown surfaces so a title cannot inject formatting or links.
- The same preview renderer feeds both MCP output and the approval dialog.

### 7.9 The result envelope and errors (FR-8)

Every tool returns the same `ResultEnvelope`:

| Field | Meaning |
| --- | --- |
| `mode` | `fixture` or `live` |
| `status` | `ok`, `empty`, `partial`, `unknown`, `blocked`, `error` |
| `data` | The typed result, or null |
| `error` | `{code, message, retryable, safe_next_action}` |
| `coverage` | Retrieved, usable, inaccessible and unknown counts; pagination, sampling, truncation, limits, basis |
| `quota` | The profile used, where quota was reserved |
| `warnings` | Evidence limits to show the user |

plus a readable text rendering of the same data. Errors never include tokens, private metadata or stack traces.

---

## 8. Data storage

All runtime state lives in a per-user directory (on Windows under `%LOCALAPPDATA%`), separate for fixture and live, never in the repository.

| Table | Holds | Notes |
| --- | --- | --- |
| `accounts` | `binding_key`, installation ID, credential binding ID, channel ID, mode | Deleting a row cascades to the four tables below |
| `snapshots` | Library snapshots | `retained_until` ≤ 30 days |
| `proposals` | `(proposal_id, version)`, digest, state, `expires_at` (10 min) | Immutable payload per version |
| `cache_entries` | Cached API responses | `expires_at` 24 h |
| `operations` | Creation journal: digest, state, revision, payload | One row per operation ID |
| `operation_tombstones` | Operation ID, digest, expiry, status | Survives payload expiry and disconnect |
| `quota_project_profiles` | Active dated profile per project | |
| `quota_reservations` | Project, Pacific day, deadline, binding, released flag | `binding_key` set to NULL on disconnect; spend kept |
| `quota_reservation_buckets` | Remaining and spent per bucket | |
| `quota_endpoint_ceilings` | Planned calls and attempts per endpoint | |
| `quota_attempts`, `quota_calls` | Every attempt and logical call | |
| `quota_exhausted_buckets` | Buckets YouTube reported exhausted for a day | |
| `fixture_remote_playlists`, `fixture_remote_items` | Simulated YouTube playlists | Fixture mode only |

`payload` columns hold validated contract JSON. **Tokens are never in any table.**


---

## 9. The MCP tools, resources and errors

### Fixture server tools

| Tool | Main arguments | Feature |
| --- | --- | --- |
| `fixture_status` | none | Health check |
| `get_video` | `video`, `workflow_id?` | FR-0 normalised metadata |
| `find_similar_videos` | `video`, `limit?` (1 to 50), `workflow_id?` | FR-1, returns `candidate_set_id` |
| `find_similar_channels` | `channel`, `limit?` | FR-2 |
| `get_library` | `sources?` (likes, subscriptions, playlists), `continuation_ref?` | FR-3/FR-4 snapshot |
| `recommend_videos` | `topic?`, `total_seconds?`, `max_video_seconds?`, `language?`, `limit?`, `snapshot_id?` | FR-3 |
| `analyse_library` | `snapshot_id?`, `sources?`, `period_a?`, `period_b?` | FR-4 |
| `get_account_status` | none | FR-6 (non-secret binding and scopes) |
| `disconnect_account` | none | FR-6 |
| `begin_workflow` | `kind` = `video_to_playlist`, `video?` | Reserve the whole composed budget |
| `propose_playlist` | `title`, `topic`, `total_seconds`, `max_video_seconds`, `language`, `description?`, `privacy?`, `duration_mode?`, `include_seed?`, `candidate_set_id?`, `workflow_id?` | FR-5 preview |
| `prepare_creation` | `workflow_id`, `proposal_id`, `version` | Server-issued operation ID |
| `create_playlist` | `workflow_id`, `proposal_id`, `version`, `operation_id` | Native dialog, then writes |
| `get_operation` | `operation_id` | Recorded state |
| `reconcile_operation` | `operation_id`, `remote_playlist_id?` | Verify and prepare a resume |
| `resume_operation` | `operation_id`, `proposal_id?`, `version?` | Fresh approval, insert missing suffix |

There is **no approval argument and no approval-minting tool**. `confirmed`, `approved` or `grant` arguments are rejected (`tests/system/test_playlist_authority.py`).

### Live server differences

`live_status` reports the connection, D-02 state and available tools. Reads (`get_video`, `get_library`) always work with an account. Derived tools work only while D-02 is resolved. `begin_workflow` needs the write scope. A standalone live `propose_playlist` is preview-only; the only path to a live write is the full six-step workflow with one `workflow_id`. Live `reconcile_operation` and `resume_operation` are not exposed.

### Resources

| URI | Content |
| --- | --- |
| `yt-intel://help` | Server help |
| `yt-intel://fixture/previews/create`, `.../resume` | Labelled synthetic previews |
| `yt-intel://skills/{name}` | The canonical `SKILL.md` text for each of the five skills |
| `yt-intel://proposals/{proposal_id}/{version}` | A saved preview, for the current version and active account only |

### Error codes to know

| Code | Meaning |
| --- | --- |
| `INVALID_INPUT`, `UNSUPPORTED_IDENTIFIER` | Bad arguments or non-YouTube URL; zero calls |
| `CLARIFICATION_REQUIRED` | Missing field or exact-fill request |
| `NO_FEASIBLE_PLAYLIST` | No eligible video; constraints are not relaxed |
| `CONTENT_UNAVAILABLE`, `INSUFFICIENT_DATA` | Private/deleted/foreign/expired content; not enough evidence |
| `QUOTA_INSUFFICIENT` / `QUOTA_EXHAUSTED` | Local preflight refused / YouTube reported exhaustion |
| `RATE_LIMITED`, `PROVIDER_UNAVAILABLE`, `WORKFLOW_TIMEOUT` | Transient problems after bounded retries |
| `AUTH_REQUIRED`, `AUTH_REVOKED`, `SCOPE_REQUIRED`, `CHANNEL_REQUIRED`, `ACCOUNT_MISMATCH` | Account problems |
| `POLICY_BLOCKED` | Live derived processing while D-02 is unresolved |
| `APPROVAL_REQUIRED`, `APPROVAL_REJECTED`, `APPROVAL_EXPIRED`, `PROPOSAL_CHANGED` | Approval absent, rejected, stale or mismatched |
| `OPERATION_CONFLICT`, `OPERATION_UNKNOWN`, `OPERATION_RESULT_EXPIRED`, `PARTIAL_WRITE`, `VERIFICATION_PENDING` | Write journal states |
| `LOCAL_DELETION_FAILED` | Disconnect could not delete something; reported, not hidden |

---

## 10. Running the project

### Install (Windows PowerShell)

```powershell
& 'C:\Users\<you>\AppData\Local\Programs\Python\Python313\python.exe' -m venv .venv
& '.venv/Scripts/python.exe' -m pip install --require-hashes -r requirements-dev.lock
& '.venv/Scripts/python.exe' -m pip install --no-deps --no-build-isolation -e .
```

The `-e .` is an **editable install**: Python imports the package straight from `src/`, so edits take effect without reinstalling. `--no-deps` makes sure nothing outside the hashed lock is pulled in.

### Check everything

```powershell
& '.venv/Scripts/python.exe' scripts/check_local.py
& '.venv/Scripts/python.exe' -m ruff check .
& '.venv/Scripts/python.exe' -m mypy src
& '.venv/Scripts/python.exe' -m pytest -m "not live"
& '.venv/Scripts/python.exe' scripts/validate_knowledge.py
```

### Run the server

- Fixture: `yt-intel serve --provider fixture --project-root <checkout>`. The AI client starts this command itself, configured as a local stdio MCP server (see `docs/developer/codex-fixture.md`).
- Live: first `yt-intel auth --read --client-secrets <path-to-client_secret.json>` (or `--enable-writes`), then `yt-intel serve --provider live --client-secrets <path>`. The client secrets file comes from your own Google Cloud project and stays outside the repo (or set `YT_INTEL_OAUTH_CLIENT_SECRETS`).
- Disconnect: `yt-intel disconnect --client-secrets <path>`.

### A typical conversation

1. You: "Find videos like `https://youtu.be/vidIndex001`." The model calls `find_similar_videos` and shows ranked results with reasons.
2. You: "Make me a private playlist from these, up to 30 minutes, no video over 10 minutes, English." The skill calls `begin_workflow`, `get_video`, `find_similar_videos` and `propose_playlist`, then shows the full preview.
3. You: "Create it." The model calls `prepare_creation` and `create_playlist`. A native window appears on your screen. **You** click "Approve this exact proposal" or "Reject".
4. The model reports the status, URL, count and duration.

---

## 11. Testing, CI and evidence

### Testing levels (SRS TQ-1 to TQ-8)

- **Unit**: pure functions, especially ranking, durations and constraint boundaries (1,200 vs 1,201 s).
- **Integration**: services with SQLite and the fixture provider; mocked HTTP for the live provider.
- **System**: the real server as a subprocess over stdio. In-memory tests do not replace this, because only a subprocess proves that stdout stays clean and the handshake works.
- **Negative**: invalid IDs, private/deleted videos, missing tags, quota exceeded, `youtubeSignupRequired`, expired tokens, rate limits.
- **Security**: forged approvals, injected metadata, foreign accounts, allowlist, retention.
- **Property-style invariants**: no proposal exceeds caps; identical inputs give identical rankings; no grant authorises another digest, account or operation; repeated operation IDs never create new playlists; the ledger never overspends.
- **Time is simulated** with a fake clock, so 10-minute expiries and 30-day retention are tested instantly.
- **Network is blocked** during tests by the `conftest.py` guard.

### Fixtures

`tests/fixtures/youtube_reads/catalog.json` is shaped like real API responses but synthetic. For example `vidIndex001` "B-Tree Database Indexing Deep Dive" has `PT20M` and `defaultAudioLanguage: en-US`, while `vidIndex002` "PostgreSQL B-Tree Index Scan Tuning" is `PT20M1S` and has only `defaultLanguage: en-GB`. That pair tests two rules at once: 1,201 s fails a 1,200 s cap, and a text-language field alone does not prove spoken language. There is also a live broadcast (`vidLive0003`) to test live exclusion.

### Offline CI (`.github/workflows/ci.yml`)

Runs on every PR and push to `main`, with `contents: read` permissions and no secrets.

- **Product job** on both `ubuntu-latest` and `windows-latest`: install from the hashed lock, Ruff lint and format check, mypy, `pytest -m "not live"`, build the wheel, validate the implementation plan, validate the knowledge base, skills and ADR citations.
- **Secret scan job**: downloads a pinned Gitleaks 8.24.3 release, **verifies its SHA-256 checksum**, then scans the full git history and the working tree.
- Actions are pinned by **commit SHA**, not by tag, so a compromised tag cannot change what runs.

### Scheduled live check (`.github/workflows/live-read-only.yml`)

Weekly (`17 3 * * 1`, Mondays 03:17 UTC) plus manual trigger. A readiness job first checks three prerequisites: the D-02 record, a protected self-hosted runner (`YT_INTEL_LIVE_READ_ENABLED`) and a test video (`YT_INTEL_LIVE_CHECK_VIDEO`). If any is missing it reports **Blocked**, sends no live request, and does not pretend to pass. It is read-only with a fixed budget and never runs on PRs. At release the runner was not provisioned, so it remained blocked.

### Performance (NFR-08, AT-17)

Each target had 1 warm-up + 30 measured runs, nearest-rank p95.

| Target | Bound | p95 measured |
| --- | --- | --- |
| Input validation | ≤ 100 ms | 0.03 ms |
| Video ranking, 200 candidates | ≤ 2 s | 12.39 ms |
| Channel ranking, 200 videos / 20 channels | ≤ 2 s | 9.62 ms |
| Recommendation ranking, 200 candidates | ≤ 2 s | 12.10 ms |
| Proposal construction, 200 candidates | ≤ 2 s | 4.44 ms |
| Cached `analyse_library` | ≤ 2 s | 12.44 ms |

All 12 targets passed at `283a330`, again on merged `main` at `061932d`, and again for release on `f362936`. Live network latency is reported separately and not claimed.

### Evidence folders

`docs/evidence/` keeps proof apart from claims: native-dialog screenshots (approve/reject for create and resume), the live run records with quota tables, the performance JSON, the D-02 record, the release README and `requirement-trace.csv` linking all 46 requirements to issues, PRs and tests. Fixture evidence and live evidence are always labelled separately.

---

## 12. Skills and the Second Brain

### The five skills

| Skill | What it makes the AI do | Requirement |
| --- | --- | --- |
| `brain-ingest` | Capture material as source-linked notes with author, date, requirement IDs and wikilinks; update the index; append to the log | SK-01 |
| `brain-refine` | Organise notes into PARA, merge duplicates keeping sources, repair or report broken links | SK-02 |
| `brain-query` | Answer project questions from notes, cite them, disclose missing or conflicting evidence, never invent | SK-03 |
| `local-check` | Run build, tests, start server, one read-only MCP fetch, cleanup; report each step separately | SK-04 |
| `video-to-playlist` | The product workflow: seed → summary → similar videos → constraints → proposal → native approval → create → short analysis | SK-05 |

Each skill has evaluation cases (success, negative, authority handling) in `tests/skills/` and `docs/evidence/skills/` (SK-06). Skills are exposed as MCP resources and loaded natively by Codex from `.agents/skills/`. `yt-intel sync-claude-skills` copies them for Claude Code.

**Why skills cannot weaken security:** a skill is just instructions to the model. Every rule it mentions (reserve first, use the candidate set, leave the dialog to the human) is also enforced by the server. If a skill were edited to say "pass confirmed=true", the server would reject the call.

### The Second Brain (`brain/`)

An Obsidian-compatible vault, required by the SDLC brief (GOV-01):

- `inbox/` unprocessed, `projects/` active work, `areas/` ongoing responsibilities, `resources/` distilled reference, `archive/` inactive. This is **PARA**.
- `index.md` is the entry point. `log.md` is an append-only run log.
- `schema.md` defines note frontmatter: `id`, `type` (`research`, `decision`, `ai-session`, `review`), `title`, `created`, `author`, `status` (`distilled`, `recorded`, `pending-review`), `sources`, `requirements`.
- `resources/01` to `20` are the distilled research notes, for example 02 metadata-based similarity, 04 duration and language constraints, 06 preview and human approval, 09 quota buckets, 13 API policy dependency.
- `projects/youtube-mcp/` holds dated `ai-session` notes for each task (goal, outcome, what worked, what failed, verification), stage reviews, and each member's reflection.

Every ADR and skill must cite at least one distilled note. `scripts/validate_knowledge.py` checks this in CI.

---

## 13. Process, governance and team

### The SDLC stages

| Stage | Evidence |
| --- | --- |
| 1 Requirements | SRS, PARA vault with ≥ 10 research notes, AGENTS.md, repo and CI skeleton |
| 2 Design | Architecture, diagrams, ADRs, brain-refine and brain-query, initial local-check |
| 3 Testing and CI | CI plan and results, evaluated video-to-playlist, defect log, stage reviews |
| 4 Review | Live FR-1 to FR-5 demo, skills, traced walkthrough, release tag |

### The ADRs in one line each

| ADR | Decision |
| --- | --- |
| 0001 | Python 3.13 modular monolith, local stdio MCP, Pydantic, HTTPX, SQLite, keyring, Tk approval |
| 0002 | Explainable TF-IDF/cosine ranking with stable ties; strict filtering then greedy relevance packing; audio-language evidence only |
| 0003 | Server-launched native dialog; grant bound to account, digest, version, operation; 10 minutes, one use. Amended 29 Nov with client proof |
| 0004 | Reserve the full worst-case quota vector in SQLite before any call; composed workflow sessions; Pacific reset |
| 0005 | Journal writes, stop on unknowns, reconcile then resume with fresh approval; 24 h cache / 30 day retention; live gates |
| 0006 | Equal split: eight tasks and 56 to 80 hours each, IDs A2/J2/P2 |
| 0007 | Aadyant is team lead and required reviewer of all teammate work |
| 0008 | Aadyant's own work: chosen AI review plus his recorded human owner review; SRS frozen |
| 0009 | Codex Desktop is the Windows demonstration client |
| 0010 | Remaining work (J2-07, J2-08, P2-08, release items) transferred to Aadyant; original owners keep credit |
| 0011 | Staged live serve mode behind the D-02 gate; step two added live derived handlers |
| 0012 | D-02 resolved by team-lead decision, explicitly not instructor evidence |
| 0013 | Live playlist creation only through the full workflow and the native dialog; no live recovery tools |

### Team and tasks (`docs/implementation/tasks.json`)

- **Aadyant (A2-01 to A2-08):** common contracts and MCP bootstrap, ranking and discovery, recommendations, strict playlist planning, client shell, shared presentation, the video-to-playlist skill, feature integration and evidence.
- **Jeswin (J2-01 to J2-08):** parsers and the accounted HTTP executor, the read and fixture provider, OAuth, vault and account lifecycle, library retrieval, analytics, knowledge skills and validation, privacy and live-read setup.
- **Paul (P2-01 to P2-08):** SQLite repositories, cache and retention, quota ledger and workflow sessions, native approval, write adapters and execution, recovery, CI, local-check and measurement tooling.

By 28 November, 20 of 24 tasks had merged. The remaining four (A2-08, J2-07, J2-08, P2-08) and the release work were done by Aadyant. `owner` in `tasks.json` keeps the original allocation and credit; `implementer` records who did the remaining work.

### Review rules (`REVIEW_POLICY.md`)

- Every Jeswin and Paul deliverable needs Aadyant's human review. CI, AI review or peer feedback cannot replace it.
- Aadyant's own work gets AI-assisted review and then his own dated human owner review of the exact commit. It is never described as independent GitHub approval.
- Agents may prepare handoffs but cannot approve, impersonate reviewers, or infer approval from silence.

### Traceability

Each requirement links to an issue, PR, tests, skill and brain note. `docs/implementation/coverage.csv` and `docs/evidence/release/requirement-trace.csv` hold the live links. The original `docs/requirements/traceability.csv` is part of the hash-protected submitted baseline, so it was deliberately not edited.

---

## 14. Project history

| Date (2026) | Event |
| --- | --- |
| 7 Nov | SRS v1.0 written; first research notes ingested |
| 9 to 12 Nov | IEEE template adaptation and condensation |
| about 14 Nov | SRS submitted (exact date not recorded) |
| 16 Nov | Master plan v1 and ADRs 0001 to 0005; official API and quota profile checked |
| 19 Nov | Equal workload split (ADR-0006), task IDs A2/J2/P2 |
| 21 Nov | Lead-review governance (ADR-0007, 0008); A2-01 foundation |
| 26 to 27 Nov | Most implementation tasks land: ranking, planning, storage, approval, provider, OAuth, library, analytics, quota, execution, local-check |
| 28 Nov | Recovery (P2-05); feature evidence; ownership transfer (ADR-0010); live serve mode (ADR-0011); D-02 resolution (ADR-0012); live creation (ADR-0013); live FR-1 to FR-5 demonstrated in Codex; supervised live write of 16 items |
| 29 Nov | Reflections, stage 1 to 3 reviews accepted, Stage 4 rehearsal, checks re-run on `f362936`, tag **`v1.0.0`** on `6c57d72` |

---

## 15. Known limitations and honest caveats

- **D-02 is a team-lead decision, not instructor approval.** The SRS says the instructor or provider should resolve it. Graders may question this. Reverting the record closes the live derived tools instantly.
- **The scheduled live check never ran green.** The protected runner was not provisioned, so it reports blocked.
- **Live recovery is manual.** `reconcile_operation` and `resume_operation` exist only in fixture mode.
- **Planning quality depends on metadata.** In the live run most of the 16 items were short clips; the planner packs by relevance and never relaxes constraints. 80 candidates were excluded because their audio language was unverified.
- **Greedy packing is not optimal** and is not meant to be.
- **The quota ledger is an estimate.** Other apps on the same Cloud project are invisible to it.
- **Trust boundary.** Native approval defends against the model and metadata, not against a compromised OS or an agent with desktop automation.
- **The Stage 4 FR-5.5 walkthrough step was skipped** in the rehearsal (steps 1 to 4 passed).
- **Teammate acknowledgement of the transfer** is not in the repository; the transfer stands as a team-lead decision. Jeswin's and Paul's reflections were committed by Aadyant on their behalf.
- **Similarity is metadata relevance**, not verified educational quality or a YouTube recommendation.

---

## 16. Glossary

| Term | Meaning |
| --- | --- |
| Accounted executor | `AccountedHttpExecutor`, the only code that sends network requests |
| ADR | Architecture Decision Record |
| AccountBinding | Installation ID + credential binding ID + channel ID + mode; checked on every call |
| Bucket | A separate quota pool: `general` or `search` |
| Candidate set | Server-stored, account-bound list of ranked candidates used for planning |
| Canonical JSON | JSON with sorted keys and fixed separators so equal data hashes equally |
| Composed workflow | One user request spanning several tools under one quota reservation |
| Cosine similarity | Dot product of two unit vectors; 0 to 1 here |
| D-02 | The YouTube derived-data policy dependency |
| `defaultAudioLanguage` | API field for spoken language; the only strict language evidence |
| Digest | SHA-256 fingerprint of a proposal's authority fields |
| Fixture | Synthetic test data |
| Grant | One-use, 10-minute, server-internal approval bound to one proposal and operation |
| Hydrate | Fetch full metadata for IDs found by search |
| Idempotent | Safe to repeat with no extra effect |
| JSON-RPC | Request/response message format used by MCP |
| Loopback | `127.0.0.1`, reachable only from the same machine |
| MCP | Model Context Protocol |
| Operation ID | Server-issued ID for one creation; replays return its recorded result |
| PARA | Projects, Areas, Resources, Archive |
| PKCE | Proof Key for Code Exchange, protects the OAuth code |
| Proposal | Immutable, versioned playlist preview with a 10-minute expiry |
| Reservation | Quota set aside for a whole workflow before any call |
| Scope | An OAuth permission, such as `youtube.readonly` |
| stdio | Standard input and output, the MCP transport used here |
| Stop word | A common word dropped before ranking |
| TF-IDF | Term frequency × inverse document frequency weighting |
| Tombstone | Minimal record kept after data expiry to block replays |
| Topic rule (`topic-v1`) | Cosine ≥ 0.10 and at least one shared term |

---

## 17. Self-test questions with answers

1. **Why does the server reserve quota before fetching anything?** Because FR-7 requires rejection before the first provider call when any bucket is insufficient. Reserving the worst case means a workflow can never run out halfway.
2. **Why is `begin_workflow` called before the seed is fetched?** So the whole video-to-playlist run, including up to 50 item inserts, is reserved as one unit. Otherwise the run could be split into small affordable calls and fail midway.
3. **A video lasts 1,201 seconds and the limit is 20 minutes. Is it eligible?** No. 20 minutes is 1,200 seconds and comparisons use exact seconds.
4. **A video has `defaultLanguage: en` but no `defaultAudioLanguage`. Does it count for an English playlist?** No. The text language does not prove spoken language; it is excluded as `audio_language_unverified`.
5. **Why can't the model pass `confirmed=true`?** Model output is untrusted, and the contract forbids unknown fields. Approval only comes from the native dialog's human decision, turned into a grant by the server.
6. **What makes approval of version 1 useless for version 2?** The grant is bound to the proposal digest and version. Any change produces a new digest and supersedes version 1.
7. **What happens if `playlistItems.insert` times out?** It is not retried. The operation is recorded as unknown or partial, and reconciliation reads the playlist before any resume with fresh approval.
8. **Why does disconnect not reset quota?** Quota belongs to the Google Cloud project and the Pacific day, not the account. Deleting accounting would let you overspend the real quota.
9. **Compute idf for a word in 1 of 3 documents.** ln((1+3)/(1+1)) + 1 = ln 2 + 1 ≈ 1.693.
10. **Why are the title tokens counted three times?** Titles are the most reliable topic signal, so they get more weight than descriptions (×1) and tags (×2).
11. **What is the percentage change from 0 to 5?** Undefined (null), with an explanation; the absolute difference, 5, is still reported.
12. **Why are fixture runs useful evidence of the real system?** The fixture provider sits behind the real executor through a mock transport, so accounting, retries and error translation are the same code as live.
13. **Why does all logging go to stderr?** In stdio MCP, stdout carries the protocol. Any other output on it would corrupt messages.
14. **What does `extra="forbid"` protect against?** Smuggled arguments, such as a fake approval flag, are rejected instead of silently ignored.
15. **Why bind the OAuth callback to 127.0.0.1?** So no other machine can reach the callback server (NFR-07, no public listener).
16. **Why can't the planner guarantee a full two hours?** Greedy packing over strict, evidence-based eligibility may leave time unused. The SRS treats the total as a maximum and forbids relaxing constraints to fill it.
17. **How do you revoke the D-02 decision?** Set `d02-status.json` back to `unresolved` through a reviewed PR. The gate re-reads it on every call.
18. **What three things must exist for the scheduled live check to run?** A resolved D-02 record, a provisioned protected runner, and a configured test video.
19. **Why is `domain/` forbidden from doing I/O?** So the core rules are deterministic, quick to test, and cannot leak data or spend quota.
20. **Explain the live run's quota.** Reserved 2,583 general (2,550 for one playlist plus 50 item inserts, plus 33 for reads at 3 attempts) and 12 search (4 searches × 3). Spent 859 general (50 + 16 × 50 + 9 reads) and 4 search. The rest was released.

---

## 18. Where to find things

| If you want... | Look at |
| --- | --- |
| The rules every agent follows | `AGENTS.md` |
| What the system must do | `docs/requirements/SRS.md` |
| Algorithms, budgets and design detail | `docs/implementation/MASTER_PLAN.md` |
| Shared models and state contracts | `docs/implementation/CONTRACTS.md`, `src/yt_intel/contracts/` |
| The as-built architecture and ER diagram | `docs/developer/architecture.md` |
| Every tool and error code | `docs/developer/mcp-tools.md` |
| The ranking code | `src/yt_intel/domain/ranking.py` |
| Recommendations | `src/yt_intel/domain/profiles.py`, `services/recommendations.py` |
| Playlist planning and the digest | `src/yt_intel/domain/proposals.py`, `domain/constraints.py` |
| Durations and languages | `domain/durations.py`, `domain/language.py` |
| The network gate | `src/yt_intel/infrastructure/http.py` |
| The quota ledger | `src/yt_intel/infrastructure/quota.py`, `config/quota-profiles/` |
| The approval dialog | `src/yt_intel/approval/helper.py`, `native.py`, `grants.py`, `service.py` |
| Writes and recovery | `services/creation.py`, `services/recovery.py`, `providers/youtube_writes.py` |
| OAuth and tokens | `src/yt_intel/auth/` |
| The D-02 gate | `src/yt_intel/policy.py`, `docs/evidence/policy-and-consent/d02-status.json` |
| Live mode wiring | `src/yt_intel/mcp/live.py`, `live_derived.py`, `live_creation.py` |
| Database tables | `src/yt_intel/infrastructure/database.py` |
| CI | `.github/workflows/ci.yml`, `live-read-only.yml` |
| Skills | `.agents/skills/*/SKILL.md` |
| Decisions | `docs/adr/` |
| Current status and what is left | `docs/implementation/PROJECT_STATUS.md` |
| Live evidence | `docs/evidence/live/README.md` |
| Performance results | `docs/evidence/performance/report.md` |
| User guides | `docs/user/` |
| Research notes | `brain/resources/` |

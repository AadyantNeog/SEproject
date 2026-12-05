# Design document

YouTube Video Intelligence MCP Server · release `v1.0.0` · Stage 2 design
submission (GOV-04)

This page is the entry point for the system's architecture, design and UML
diagrams. It summarises the design and links to the detailed pages. Where a
planning document and the code differ, the code and the
[as-built architecture page](developer/architecture.md) win.

## 1. Purpose and scope

The server is a local Model Context Protocol (MCP) server. It lets an MCP
client such as Codex Desktop or Claude Code work with YouTube through the
official YouTube Data API v3 only. It covers five features, unchanged from
the submitted [SRS](requirements/SRS.md):

| Feature | What it does |
| --- | --- |
| FR-1 | Find videos similar to a given video |
| FR-2 | Find channels similar to a given channel |
| FR-3 | Recommend videos from the user's likes, subscriptions and playlists |
| FR-4 | Analyse the user's library and compare two periods |
| FR-5 | Build a playlist from a seed video, within topic, duration and language limits, and create it only after a human approves the exact preview |

There is no scraping, no watch history and no machine learning. Ranking is
local, versioned and explainable.

## 2. Quality goals that shaped the design

| Goal | Design response | Requirement |
| --- | --- | --- |
| Human authority over writes | A server-owned native dialog shows the stored proposal. Grants are bound to account, digest, version and operation, expire in 10 minutes and work once. No tool argument can approve. | FR-5.5, NFR-03 |
| Quota safety | The worst case for a whole request or workflow is reserved before the first API call. Insufficient budget means zero calls. | NFR-04 |
| Honest evidence | Every result carries coverage, sampling and unknown counts. Likes are preference evidence, not watch history. | FR-0.2, FR-4 |
| Recoverable writes | Intent is saved before each write and remote IDs after it. Each write gets one attempt. Partial and unknown results are recorded, never retried automatically. | NFR-05 |
| Secret safety | Tokens stay in the Windows Credential Manager vault, never in files, logs or outputs. | NFR-06 |
| Testability without credentials | The provider sits behind an interface. Fixtures replay synthetic API responses through the real executor and ledger. | NFR-09 |

## 3. Architecture

A local Python 3.13 modular monolith, speaking JSON-RPC over stdio. The
detailed component diagram, the composed workflow sequence and the ER
diagram are in [developer/architecture.md](developer/architecture.md).

| Layer | Package | Responsibility |
| --- | --- | --- |
| Protocol | `mcp/` | Tool and resource handlers. They validate input and call services. No business rules. |
| Application | `services/` | Discovery, recommendations, library, analysis, workflows, creation and recovery |
| Domain | `domain/`, `analytics/` | Pure ranking, profiles, constraints, proposals, summaries and periods. No I/O. |
| Presentation | `presentation/` | Escaped text previews and reports. Retrieved text is untrusted. |
| Authority | `approval/` | Native dialog helper and single-use grants |
| Identity | `auth/` | OAuth sign-in, account lifecycle and the OS vault |
| Integration | `providers/`, `infrastructure/` | YouTube read and write adapters, fixture dispatch, the allowlisted quota-accounted HTTP executor, the ledger and SQLite repositories |

### 3.1 Use cases (UML use case view)

```mermaid
flowchart LR
    user(["User"])
    human(["Human approver<br/>(same person, at the dialog)"])
    yt(["YouTube Data API v3"])
    subgraph system["YouTube Video Intelligence MCP Server"]
        uc1(["FR-1 Find similar videos"])
        uc2(["FR-2 Find similar channels"])
        uc3(["FR-3 Recommend from library"])
        uc4(["FR-4 Analyse library"])
        uc5(["FR-5 Preview a playlist"])
        uc6(["FR-5 Create the approved playlist"])
        uc7(["Connect or disconnect account"])
    end
    user --> uc1 & uc2 & uc3 & uc4 & uc5 & uc7
    uc5 -. "extends" .-> uc6
    human --> uc6
    uc1 & uc2 & uc3 & uc4 & uc5 & uc6 & uc7 --> yt
```

### 3.2 Main classes (UML class diagram)

Interfaces are Python `Protocol` classes in `contracts/`. Only the main
collaborators are shown.

```mermaid
classDiagram
    class YouTubeReadProvider {
        <<interface>>
        get_videos()
        resolve_channel()
        search_videos()
        list_likes()
        list_subscriptions()
        list_playlist_items()
    }
    class YouTubeWriteProvider {
        <<interface>>
        create_playlist()
        insert_playlist_item()
    }
    class YouTubeProvider {
        <<interface>>
    }
    YouTubeReadProvider <|-- YouTubeProvider
    YouTubeWriteProvider <|-- YouTubeProvider
    class LiveYouTubeProvider
    class FixtureYouTubeProvider
    YouTubeProvider <|.. LiveYouTubeProvider
    YouTubeProvider <|.. FixtureYouTubeProvider

    class AccountedHttpExecutor {
        execute_youtube()
        execute_oauth()
    }
    class SqliteQuotaLedger {
        reserve()
        debit_attempt()
        release()
    }
    LiveYouTubeProvider --> AccountedHttpExecutor
    FixtureYouTubeProvider --> AccountedHttpExecutor : MockTransport
    AccountedHttpExecutor --> SqliteQuotaLedger

    class DiscoveryService { videos() channels() }
    class RecommendationService { recommend() }
    class LibraryService
    class AnalysisService { analyse_snapshot() }
    class PlaylistPlanner { plan() revise() }
    class WorkflowService { begin_video_to_playlist() stage() }
    class PlaylistCreationService { prepare() create() }
    class PlaylistRecoveryService { reconcile() resume() }
    DiscoveryService --> YouTubeReadProvider
    LibraryService --> YouTubeReadProvider
    WorkflowService --> SqliteQuotaLedger
    PlaylistCreationService --> YouTubeWriteProvider
    PlaylistRecoveryService --> YouTubeWriteProvider

    class ApprovalAdapter {
        <<interface>>
    }
    class NativeApprovalAdapter
    class ApprovalService { request_grant() consume() }
    ApprovalAdapter <|.. NativeApprovalAdapter
    ApprovalService --> ApprovalAdapter
    PlaylistCreationService --> ApprovalService
    PlaylistRecoveryService --> ApprovalService

    class TokenVault {
        <<interface>>
    }
    class KeyringTokenVault
    class LocalAccountService
    TokenVault <|.. KeyringTokenVault
    LocalAccountService --> TokenVault
```

### 3.3 Proposal lifecycle (UML state diagram)

Taken from the transition table in
[`repositories.py`](../src/yt_intel/infrastructure/repositories.py). A
stored proposal version is immutable. A change creates a new version.

```mermaid
stateDiagram-v2
    [*] --> proposed
    proposed --> approved: native dialog approves
    proposed --> rejected: native dialog rejects
    proposed --> expired: 10 minutes pass
    proposed --> superseded: revised as a new version
    approved --> expired
    approved --> superseded
    rejected --> [*]
    expired --> [*]
    superseded --> [*]
```

### 3.4 Playlist operation lifecycle (UML state diagram)

Operation states from `OperationIntent` in the same file. Recovery
(`reconcile`, `resume`) runs in fixture mode; live mode reports partial and
unknown results for a human to resolve ([ADR-0013](adr/0013-live-approved-playlist-creation.md)).

```mermaid
stateDiagram-v2
    [*] --> not_started: prepare_creation
    not_started --> awaiting_approval: create_playlist
    awaiting_approval --> rejected: human rejects
    awaiting_approval --> expired
    awaiting_approval --> preflighting: human approves
    preflighting --> failed_preflight: revalidation fails
    preflighting --> creating
    creating --> completed: every item confirmed
    creating --> partial: stopped after some writes
    creating --> unknown: ambiguous remote outcome
    creating --> verification_pending
    creating --> failed: refused before any write
    unknown --> partial: reconcile
    unknown --> completed: reconcile
    verification_pending --> completed
    partial --> creating: resume with renewed approval
    completed --> [*]
```

### 3.5 Deployment (UML deployment view)

```mermaid
flowchart LR
    subgraph pc["User's Windows computer"]
        client["MCP client<br/>Codex Desktop or Claude Code"]
        server["yt_intel server process<br/>(stdio child)"]
        helper["Approval helper process<br/>(Tk dialog)"]
        db[("SQLite app data")]
        vault[("Windows Credential Manager")]
    end
    google["Google: YouTube Data API v3<br/>and OAuth (HTTPS)"]
    client -- "stdio JSON-RPC" --> server
    server -- "subprocess" --> helper
    server --> db
    server --> vault
    server -- "allowlisted routes only" --> google
```

## 4. Data design

SQLite holds accounts, library snapshots, candidate sets, proposals,
operations, the quota ledger and the cache. API-derived records are cached
for 24 hours and refreshed or deleted within 30 days. Disconnect deletes the
account's local data and tokens. The ER diagram and table list are in
[developer/architecture.md § Data model](developer/architecture.md#data-model).

## 5. Interfaces

- **MCP tools and resources:** [developer/mcp-tools.md](developer/mcp-tools.md)
- **Contracts (Pydantic models, error codes, provider interface):**
  [implementation/CONTRACTS.md](implementation/CONTRACTS.md)
- **Ranking algorithms (`ranking-v2`, `channel-ranking-v2`, `profile-v1`):**
  [developer/metadata-ranking.md](developer/metadata-ranking.md)
- **Playlist planning (`greedy-relevance-v1`):**
  [developer/playlist-planning.md](developer/playlist-planning.md)
- **Quota workflows:** [developer/quota-workflows.md](developer/quota-workflows.md)
- **Native approval:** [developer/native-approval.md](developer/native-approval.md)

No REST interface exists, so there is no OpenAPI document (GOV-04).

## 6. Design decisions

Each ADR cites at least one distilled note in `brain/resources/`. The
knowledge validator checks this.

| ADR | Decision |
| --- | --- |
| [0001](adr/0001-python-modular-monolith.md) | Python modular monolith with local stdio MCP |
| [0002](adr/0002-deterministic-ranking-and-strict-planning.md) | Explainable ranking and strict playlist constraints |
| [0003](adr/0003-native-human-approval.md) | Native human confirmation bound to an immutable proposal |
| [0004](adr/0004-durable-quota-and-workflow-plans.md) | Project-scoped quota reservations before provider calls |
| [0005](adr/0005-operation-journal-retention-and-live-gates.md) | Durable write recovery, bounded retention and explicit live gates |
| [0006](adr/0006-equal-team-workload-and-shared-integration.md) | Equal engineering tracks and shared integration |
| [0007](adr/0007-team-lead-review-and-deliverable-acceptance.md) | Team lead review and deliverable acceptance |
| [0008](adr/0008-owner-ai-assisted-review-and-frozen-srs.md) | Owner AI assisted review and frozen SRS |
| [0009](adr/0009-codex-demonstration-client.md) | Choose Codex Desktop for the Windows demonstration |
| [0010](adr/0010-solo-completion-ownership-transfer.md) | Transfer remaining work to Aadyant for solo completion |
| [0011](adr/0011-staged-live-serve-mode.md) | Stage live serve mode behind D-02 |
| [0012](adr/0012-d02-team-lead-resolution.md) | Resolve D-02 by team-lead decision |
| [0013](adr/0013-live-approved-playlist-creation.md) | Live playlist creation through the native approval dialog |

## 7. Related records

- [Master plan](implementation/MASTER_PLAN.md), with the planning diagrams
  and task breakdown, and the [team workplan](implementation/TEAM_WORKPLAN.md)
- [Stage 2 design review note](../brain/projects/youtube-mcp/stage-2-design-review.md)
- [Submission index](../SUBMISSION.md)

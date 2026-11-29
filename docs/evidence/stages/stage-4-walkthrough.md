# Stage 4 review: demonstration script

28 November 2026 · AT-19, AT-20, GOV-01 · A run sheet for the Stage 4 session

The SDLC brief (§7) lists the Stage 4 items:
1. live demonstration of the FRs in a client
2. run the product skill end to end
3. run local-check live
4. run brain-query live
5. walk through a requirement from brain note to ADR, code and test
6. final release tag

This sheet gives each item a script, expected results and a fallback. It is
a plan, not a record. Mark each step pass, fail or blocked on the day, with
the actual output. The rehearsal on 29 November 2026 is recorded at
the end.

## Before the session

- **Update and check.** Pull `main`, then run `scripts/check_local.py` once
  to warm up.
- **Codex servers.** Open Codex Desktop with `yt-intel-fixture` and
  `yt-intel-live` enabled.
- **Resume step.** Run `scripts/seed_resume_fixture.py` and keep the
  operation ID it prints.
- **Open these files** for the walkthrough:
  [06-preview-and-human-approval](../../../brain/resources/06-preview-and-human-approval.md),
  [ADR-0003](../../adr/0003-native-human-approval.md),
  [`approval/service.py`](../../../src/yt_intel/approval/service.py) and
  [`test_playlist_authority.py`](../../../tests/system/test_playlist_authority.py).

## 1. FRs in a client (about 8 min)

Use the prompts in the
[feature evidence](../features/README.md#codex-walkthrough-prompts):
FR-1, FR-2, FR-3 (both prompts) and FR-5 planning. For FR-4, ask:

> Using yt-intel-fixture, load my library and analyse it, comparing September and November 2026.

Expected FR-4 result: playlist additions 0 → 4, subscriptions 1 → 0, and
the likes trend reported as unavailable
([read evidence](../read-and-privacy/README.md)).

**Live.** Call `live_status` and `find_similar_videos` (for example on
`dQw4w9WgXcQ`, limit 5) on `yt-intel-live`. Say plainly that D-02 was
resolved by team-lead decision ([ADR-0012](../../adr/0012-d02-team-lead-resolution.md)),
not by the instructor, which departs from SRS §13.2. A second live
playlist creation is not needed; the supervised one is already recorded.

## 2. Product skill end to end (about 5 min)

> Use $video-to-playlist with yt-intel-fixture for the synthetic seed vidIndex002. Create a private English playlist about database indexing called "Stage 4 demo", up to 1800 seconds total and 1200 seconds per video.

Point out each step as it happens:
1. the reservation comes before the seed
2. the seed is summarised
3. similar videos are found
4. the exact preview appears
5. the **native dialog** appears, and a human approves
6. the result is verified

Optionally show the resume path with the seeded operation:

> reconcile operation `<id>`, show me the resume preview, and resume it if it is ready.

## 3. local-check live (about 2 min)

```powershell
& '.venv/Scripts/python.exe' scripts/check_local.py
```

Expected: build, test, start, fetch and cleanup all report `passed`.

## 4. brain-query live (about 3 min)

Ask Codex to use the `brain-query` skill:

> Using $brain-query, which decision record governs how playlist writes are approved, and which distilled notes support it?

Expected: ADR-0003, citing
[[06-preview-and-human-approval]] and
[[11-mcp-and-agent-skill-contracts]].

Then ask a question the brain cannot answer, such as "What is the
instructor's D-02 decision?". The expected answer says it isn't recorded.

## 5. Requirement walkthrough: FR-5.5, trusted human approval (about 5 min)

| Step | Artefact | What to show |
| --- | --- | --- |
| Requirement | [SRS FR-5.5](../../requirements/SRS.md) | A write needs explicit human approval of the current proposal through a trusted path |
| Research | [06-preview-and-human-approval](../../../brain/resources/06-preview-and-human-approval.md) | Why a model-controlled boolean is not consent |
| Decision | [ADR-0003](../../adr/0003-native-human-approval.md) | A server-owned native dialog. Grants are bound to the account, digest, version and operation, expire in 10 minutes and are single-use. |
| Code | [`approval/service.py`](../../../src/yt_intel/approval/service.py), [`approval/grants.py`](../../../src/yt_intel/approval/grants.py), [`services/creation.py`](../../../src/yt_intel/services/creation.py) | Where a grant is issued only from the native decision and checked before the write |
| Tests | [`test_human_approval.py`](../../../tests/security/test_human_approval.py), [`test_playlist_authority.py`](../../../tests/system/test_playlist_authority.py) | Forged account, digest or operation, a `confirmed=true` argument, a tampered proposal and injected metadata all produce zero writes |
| Skill | [video-to-playlist step 6](../../../.agents/skills/video-to-playlist/SKILL.md) | The decision is left to the native dialog |
| Observed | [Native approval record](../native-approval/README.md) | Dialog screenshots and the approve and reject outcomes in Codex |
| Trace | [requirement-trace.csv](../release/requirement-trace.csv) | The FR-5.5 row, with its issues and PRs |

Each member should be able to explain any of these files (brief §6).

## 6. Release tag

Do this only after the remaining items in issue
[#56](https://github.com/AadyantNeog/SEproject/issues/56) are resolved or
recorded as blocked with the instructor:
1. Re-run the checks on the final `main` commit.
2. Update the [release record](../release/README.md).
3. A human creates the tag and the GitHub release from `CHANGELOG.md`.

## Rehearsal record (29 November 2026)

Run by Aadyant in Codex Desktop on `main` at `42be070`, using the fixture
server and his own live account. Outputs were pasted into the Claude Code
session and checked against the expected results above. Live channel and
library details are left out.

| Step | Result | Observed |
| --- | --- | --- |
| Before: `check_local.py` | **Pass** (after fix) | The first run failed its test stage: pytest's shared temp folder was access-denied (D-2026-11-29-1). Fixed in [#83](https://github.com/AadyantNeog/SEproject/pull/83). The rerun passed build, test, start, fetch and cleanup. |
| 1. FR-1 | **Pass** | `vidIndex002`, score 0.4382, `ranking-v2`. Audio unknown, with the metadata-only warning. 2 retrieved, 1 usable. |
| 1. FR-2 | **Pass** | Query Craft, score 0.3039, `channel-ranking-v2`. Sample 1 attempted, 1 usable, `first-accessible-uploads-v1`. |
| 1. FR-3 (720 s) | **Pass** | Empty, as expected. 720 s unused, with the reason given. |
| 1. FR-3 (1300 s) | **Pass** | `vidIndex001`, 1,200 s, `en-US` audio. 100 s unused. |
| 1. FR-4 | **Pass** | Playlist additions 0 → 4, subscriptions 1 → 0, likes trend unavailable. Periods given in IST and converted to UTC. |
| 1. FR-5 preview | **Pass** | 1 video, 600 of 720 s. 1 excluded for audio mismatch. Nothing created. The stored `fixture-recommendations` set reports `ranking-v1`, the version it was built with. |
| 1. Live | **Pass** | `live_status`: account connected, D-02 resolved, 14 tools, none blocked. `find_similar_videos` on `dQw4w9WgXcQ`: 5 results with `ranking-v2`, 169 usable candidates, truncated. No `https` or `lnk` terms among the matched terms. |
| 2. `$video-to-playlist` | **Pass** | Reserved 2,583 general and 12 search units before the seed. Seed `vidIndex002`, one similar video, preview "Stage 4 demo" of 1 video and 1,200 of 1,800 s, seed excluded. `prepare_creation` gave `not_started`, then `create_playlist` gave `completed`: 1 item, 1,200 s. The fixture server writes only after an approve decision from the native dialog. |
| 2. Resume (optional) | Not run | — |
| 3. `check_local.py` | **Pass** | As in the first row. |
| 4. `$brain-query`, approval ADR | **Pass** | ADR-0003, citing [[06-preview-and-human-approval]], [[11-mcp-and-agent-skill-contracts]] and [[15-implementation-boundaries-and-contracts]]. It also found that ADR-0003 still said client proof was pending. An amendment now records the proof. |
| 4. `$brain-query`, D-02 | **Pass** | Says no instructor decision is recorded, only the team-lead decision in ADR-0012, and that the SRS §13.2 clarification is missing. |
| 5. FR-5.5 walkthrough | Not run | Skipped by Aadyant in the rehearsal. The files are listed in step 5 above. |

**Ranking-v2 observation.** Link fragments no longer appear among the
matched terms. Lyric words such as `we`, `make` and `tell` now dominate,
and the top result is still a re-upload. This is a ranking-quality
observation, not a failed acceptance case.

## Release tag result

**Done 29 November 2026.** Aadyant created [`v1.0.0`](https://github.com/AadyantNeog/SEproject/releases/tag/v1.0.0) on `6c57d72`.
Items not done at release are listed in the
[release record](../release/README.md#not-done-at-release).

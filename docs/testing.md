# Testing plan, cases and results

YouTube Video Intelligence MCP Server · release `v1.0.0` · Stage 3 testing
submission

This page covers the test plan, the test cases, the execution results and
the skill evaluation results. Fixture evidence and live evidence are kept
apart throughout: a fixture pass is automated synthetic evidence, not live
acceptance.

Related pages: [defect log](defects.md), [traceability matrix](traceability.md),
[release record](evidence/release/README.md) and the
[Stage 3 review note](../brain/projects/youtube-mcp/stage-3-testing-ci-review.md).

## 1. Test plan

### 1.1 Objectives

- Show that FR-1 to FR-5 behave as the [SRS](requirements/SRS.md) requires,
  through the real MCP protocol.
- Show that the safety rules hold: no write without native human approval,
  no provider call without a quota reservation, no secret in output, no
  request to a host outside the allowlist.
- Show that failures are typed and honest: partial and unknown results are
  reported, never retried blindly, and missing evidence is never shown as
  zero.
- Measure the NFR-08 performance targets.

### 1.2 Approach

The YouTube provider sits behind an interface ([ADR-0002](adr/0002-deterministic-ranking-and-strict-planning.md),
[CONTRACTS](implementation/CONTRACTS.md)). The **fixture provider** replays
synthetic YouTube API responses through `httpx.MockTransport`, behind the
same quota-accounted executor and ledger as live mode. Tests therefore run
the real accounting, retry and error-translation code with no network and
no credentials. A fixture playlist simulator stands in for Google's write
endpoints.

Human approval in tests uses a scripted adapter injected only in isolated
test construction. The CLI never passes it, so in the product only the
native dialog can approve.

### 1.3 Test levels

| Level | Folder | Tests | What it covers |
| --- | --- | ---: | --- |
| Unit | [tests/unit](../tests/unit) | 182 | Pure domain code: identifiers, durations, language tags, ranking, profiles, the planner, analytics periods and summaries, presentation escaping, contracts and the D-02 check |
| Integration | [tests/integration](../tests/integration) | 62 | Provider contract, executor retries, OAuth lifecycle, library collection, quota restart and Pacific-midnight reset, guarded creation, the live read check |
| System | [tests/system](../tests/system) | 55 | The server over real MCP stdio: FR-1 to FR-5 end to end, composed workflow budget, approval authority, replay and recovery, live mode gates |
| Security | [tests/security](../tests/security) | 57 | Network allowlist and redaction, human approval binding, account isolation and vault rules, retention and deletion |
| Skills | [tests/skills](../tests/skills) | 16 | `video-to-playlist`, `local-check` and the three brain skills, and the knowledge validator |
| Performance | [tests/performance](../tests/performance) | 3 | The NFR-08 targets in offline CI |
| **Total** | | **375** | Marker `not live`. Live tests are excluded from CI. |

Negative tests are not a separate folder. They sit beside the positive
cases at every level and are listed in [§3](#3-negative-tests).

### 1.4 Environment

- **Local:** Windows 11, Python 3.13, a `.venv` built from the hashed
  `requirements-dev.lock`. Reference machine details are in the
  [performance report](evidence/performance/report.md#reference-machine).
- **Hosted CI:** [`.github/workflows/ci.yml`](../.github/workflows/ci.yml)
  runs on Ubuntu and Windows, offline and secret-free, plus a secret scan.
- **Live:** separate, manual and supervised, with Aadyant's own authorised
  account and a fixed quota budget. Never part of CI.

### 1.5 Entry and exit criteria

- **Entry:** the task's code is merged to a branch, the lock installs, and
  fixtures exist for the feature.
- **Exit for a pull request:** Ruff check and format, mypy, every `not live`
  test, the planning validator and the knowledge validator pass on both
  operating systems.
- **Exit for the release:** the above on the final `main`, `check_local.py`
  5 of 5, all 12 NFR-08 targets with one warm-up and 30 runs, and every
  acceptance scenario either passed or recorded as not done.

### 1.6 Commands

```powershell
.venv\Scripts\python.exe -m pytest -m "not live"
```

```powershell
.venv\Scripts\python.exe -m ruff check src tests
```

```powershell
.venv\Scripts\python.exe -m mypy src
```

```powershell
.venv\Scripts\python.exe scripts/validate_knowledge.py
```

```powershell
.venv\Scripts\python.exe scripts/check_local.py
```

```powershell
.venv\Scripts\python.exe scripts/benchmark_features.py --runs 30
```

## 2. System tests for FR-1 to FR-5

Each runs the fixture server as a subprocess and talks to it over MCP stdio.

| Feature | Test cases | Main assertions |
| --- | --- | --- |
| FR-1 similar videos | `test_fixture_discovery_over_stdio`, `test_discovery_rejects_insufficient_quota_before_seed`, `test_cancelled_discovery_closes_provider_without_publishing` in [test_discovery_stdio.py](../tests/system/test_discovery_stdio.py) | Ranked results with score, version, reasons and coverage. An unaffordable search makes zero calls. |
| FR-2 similar channels | `test_fixture_discovery_over_stdio` (channel path), plus [test_ranking_discovery.py](../tests/integration/test_ranking_discovery.py) | Channel sample rule, attempted and usable counts, sampled coverage |
| FR-3 recommendations | `test_fixture_recommendations_over_stdio`, `test_saved_library_recommendations_over_stdio` in [test_recommendation_stdio.py](../tests/system/test_recommendation_stdio.py); [test_sparse_and_denied_sources.py](../tests/system/test_sparse_and_denied_sources.py) | Preference sources stated. Sparse and denied sources reported, not hidden. |
| FR-4 analysis | `test_analyse_library_over_fixture_stdio_with_and_without_periods`, `test_analyse_library_validates_periods_before_fetching_or_opening_db` in [test_analysis.py](../tests/system/test_analysis.py); `test_fr4_exact_totals_boundaries_and_cached_analysis` in [test_sparse_and_denied_sources.py](../tests/system/test_sparse_and_denied_sources.py) | Hand-calculated totals, UTC boundaries, zero baselines, likes trend unavailable |
| FR-5 planning | `test_fixture_playlist_preview_is_stored`, `test_saved_preview_denies_stale_and_foreign_versions` in [test_playlist_planning_stdio.py](../tests/system/test_playlist_planning_stdio.py) | Exact limits, exclusion counts, immutable stored preview |
| FR-5 creation | `test_composed_execution_uses_one_reservation_and_rejection_has_no_writes` (approve, reject, partial) in [test_playlist_execution_stdio.py](../tests/system/test_playlist_execution_stdio.py); [test_composed_workflow_budget.py](../tests/system/test_composed_workflow_budget.py); [test_operation_replay.py](../tests/system/test_operation_replay.py) | One reservation for the whole workflow, one attempt per write, replay returns the stored result, recovery after restart |
| FR-1 to FR-5 live mode | [test_live_server.py](../tests/system/test_live_server.py), 11 cases | Derived tools refuse with zero calls while D-02 is unresolved. The live workflow creates once. Rejection writes nothing. The write scope is required first. |

## 3. Negative tests

| Area | Example test cases | File |
| --- | --- | --- |
| Malformed IDs, URLs, hosts | 47 parametrised identifier cases, including foreign hosts and bad lengths | [test_identifiers.py](../tests/unit/test_identifiers.py) |
| Invalid durations and languages | Zero, negative and non-integer seconds; malformed language tags | [test_durations.py](../tests/unit/test_durations.py), [test_language.py](../tests/unit/test_language.py) |
| Infeasible or ambiguous playlist requests | `NO_FEASIBLE_PLAYLIST`, `CLARIFICATION_REQUIRED`, never relaxing limits | [test_playlist_planner.py](../tests/unit/test_playlist_planner.py) |
| Invalid periods | `test_analyse_library_validates_periods_before_fetching_or_opening_db` | [test_analysis.py](../tests/system/test_analysis.py) |
| Insufficient quota | `test_discovery_rejects_insufficient_quota_before_seed`, the fourth composed workflow returns `QUOTA_INSUFFICIENT` | [test_discovery_stdio.py](../tests/system/test_discovery_stdio.py), [test_composed_workflow_budget.py](../tests/system/test_composed_workflow_budget.py) |
| Malformed API responses | `test_malformed_api_responses_fail_clearly` | [test_provider_contract.py](../tests/integration/test_provider_contract.py) |
| Rate limits, timeouts, 5xx | Bounded retries, at most three read attempts, writes never retried | [test_safe_retries.py](../tests/integration/test_safe_retries.py) |
| Rejected, expired, changed or replayed approval | `test_changed_or_expired_proposal_fails_before_any_prompt`, `test_rejected_live_approval_writes_nothing` | [test_playlist_authority.py](../tests/system/test_playlist_authority.py), [test_live_server.py](../tests/system/test_live_server.py) |
| Missing evidence shown as zero | `test_denied_and_unrequested_sources_are_not_reported_as_zero` | [test_sparse_and_denied_sources.py](../tests/system/test_sparse_and_denied_sources.py) |
| Live mode without prerequisites | `test_live_mode_without_an_account_requires_auth`, `test_live_serve_refuses_to_start_without_an_oauth_client`, `test_live_workflow_needs_the_write_scope_before_any_call` | [test_live_server.py](../tests/system/test_live_server.py) |

## 4. Security tests

| Threat | Test cases | File |
| --- | --- | --- |
| Model-forged approval | `test_model_controlled_arguments_cannot_mint_or_borrow_approval`, `test_decisions_for_another_account_digest_or_operation_never_write` | [test_playlist_authority.py](../tests/system/test_playlist_authority.py) |
| Prompt injection in metadata | `test_injected_metadata_is_shown_as_data_and_cannot_approve` | [test_playlist_authority.py](../tests/system/test_playlist_authority.py) |
| Grant misuse | `test_native_approval_grant_binds_exact_proposal_and_is_one_use`, `test_grant_rejects_wrong_account_proposal_version_digest_or_operation`, `test_stale_or_forged_helper_responses_are_rejected`, `test_helper_failure_fails_closed_without_a_grant` | [test_human_approval.py](../tests/security/test_human_approval.py) |
| Requests to other hosts, redirects | `test_allowlist_rejects_disallowed_destinations`, `test_redirects_fail_closed_without_following_or_retrying` | [test_network_allowlist.py](../tests/security/test_network_allowlist.py) |
| Secret leakage | `test_redaction_strips_tokens_headers_and_query_secrets`, `test_auth_headers_are_injected_internally_and_never_leaked` | [test_network_allowlist.py](../tests/security/test_network_allowlist.py) |
| Plaintext token storage | `test_vault_rejects_plaintext_fail_null_and_untrusted_backends` | [test_account_isolation.py](../tests/security/test_account_isolation.py) |
| OAuth callback attacks | `test_loopback_redirect_uri_rejects_non_loopback_and_oob`, `test_oauth_callback_rejects_mismatched_state_and_redacts_secrets_in_repr` | [test_account_isolation.py](../tests/security/test_account_isolation.py) |
| Cross-account access and deletion | `test_account_isolation_and_partial_disconnect_failure_reporting`, `test_cache_expiry_and_account_deletion_preserve_replay_tombstone` | [test_account_isolation.py](../tests/security/test_account_isolation.py), [test_retention_and_deletion.py](../tests/security/test_retention_and_deletion.py) |

## 5. Results by acceptance scenario

AT-01 to AT-20 are the SRS acceptance scenarios. Per-requirement links are
in the [traceability matrix](traceability.md).

| AT | Scenario | Fixture (automated) | Live or manual |
| --- | --- | --- | --- |
| AT-01 | MCP init, schemas, stdio, client | Pass | Pass: Codex Desktop with both servers |
| AT-02 | Video ranking | Pass | Pass in Codex |
| AT-03 | Channel resolution and ranking | Pass | Pass in Codex. Weak matches noted. |
| AT-04 | Personalisation, sparse sources, pagination | Pass | Pass in Codex |
| AT-05 | Hand-calculated analysis, UTC boundaries | Pass | Pass in Codex |
| AT-06 | Constrained proposal, approval and creation | Pass | Pass: native dialog in Codex, and one supervised live playlist of 16 of 16 items, 900 s |
| AT-07 | Duration, language and topic constraints | Pass | — |
| AT-08 | Rejected, expired, replayed, changed or wrong-account approval | Pass | Pass: native reject in Codex |
| AT-09 | Partial, restart, ambiguous timeout, reconciliation | Pass | Native resume dialogs in Codex (fixture). Live recovery is not exposed. |
| AT-10 | Malformed IDs, hosts, limits, private content | Pass | — |
| AT-11 | Expired or revoked tokens, scope, refresh | Pass, with mocked OAuth | **Not run** live |
| AT-12 | Prompt injection, forged approval | Pass | — |
| AT-13 | Insufficient quota, concurrent reservations | Pass | — |
| AT-14 | Secrets, isolation, deletion, cache expiry | Pass | Vault detected on the workstation. Protected-runner vault check **not run**. |
| AT-15 | Caps, accounting, reset, external exhaustion | Pass | Live ledger totals recorded |
| AT-16 | Rate limits, timeouts, 5xx, bounded retries | Pass | — |
| AT-17 | Offline performance | Pass: 12 of 12 targets | — |
| AT-18 | Skills, notes, validation, offline CI | Pass | Skill evaluation in the live client **not run** |
| AT-19 | Walkthroughs and live skill demo | Pass | Pass: Codex walkthrough, live FR-1 to FR-5, Stage 4 rehearsal |
| AT-20 | Design, ADR, plan, review, trace, release | Pass | Owner reviews recorded, `v1.0.0` tagged |

D-02, the policy question that gates live derived processing, was resolved
by team-lead decision ([ADR-0012](adr/0012-d02-team-lead-resolution.md)),
not by the instructor. That departs from SRS §13.2.

## 6. Execution results

### 6.1 Release run

On `main` at `f362936`, 29 November 2026, clean tree
([release record](evidence/release/README.md#checks-for-release-v100)):

| Check | Result |
| --- | --- |
| `pytest -m "not live"` | 374 passed |
| Ruff check and format | Pass |
| mypy `src` | Pass, 80 source files |
| Hosted CI on #84 | Pass on Ubuntu and Windows, secret scan pass |
| `check_local.py` | Build, test, start, fetch and cleanup all passed |
| Planning validator | 35 of 35 |
| Knowledge validator | Pass: 83 notes, 5 skills, 13 ADRs, 0 issues |
| NFR-08 performance | 12 of 12 targets, one warm-up and 30 runs each ([report](evidence/performance/report.md#re-run-for-release-v100)) |

### 6.2 This submission

The submission PR adds one skill test, so the suite is now **375 passed**
locally. Hosted CI for that PR is linked from the PR itself.

### 6.3 Performance (NFR-08, p95 against the bound)

| Target | p95 | Bound |
| --- | ---: | --- |
| Input validation, in process | 0.04 ms | 100 ms |
| Similar-video ranking, 200 candidates | 10.29 ms | 2 s |
| Similar-channel ranking, 200 videos | 13.89 ms | 2 s |
| Recommendation ranking, 200 candidates | 12.94 ms | 2 s |
| Proposal construction, 200 candidates | 4.98 ms | 2 s |
| `find_similar_videos` over stdio | 40.90 ms | 2 s |
| `find_similar_channels` over stdio | 56.31 ms | 2 s |
| `recommend_videos` over stdio | 31.43 ms | 2 s |
| `propose_playlist` over stdio | 10.91 ms | 2 s |
| Invalid input refusal over stdio | 0.95 ms | 100 ms |
| Cached `analyse_library` over stdio | 7.49 ms | 2 s |
| Saved preview read over stdio | 6.22 ms | 2 s |

### 6.4 Live and manual evidence

- [Live evidence](evidence/live/README.md): live reads, FR-1 to FR-4, the
  FR-5 preview and the supervised live playlist creation, with ledger
  totals. Channel, playlist and library details are left out.
- [Native approval record](evidence/native-approval/README.md): approve and
  reject in the real dialog, for creation and resume.
- [Feature walkthrough](evidence/features/README.md) and the
  [Stage 4 rehearsal](evidence/stages/stage-4-walkthrough.md#rehearsal-record-29-november-2026).

## 7. Skill evaluation results

### 7.1 `video-to-playlist` (product skill, SK-04 to SK-06)

Skill: [skills/video-to-playlist/SKILL.md](../skills/video-to-playlist/SKILL.md).
Full record: [evidence/skills/video-to-playlist.md](evidence/skills/video-to-playlist.md).

| Case | Expected | Result |
| --- | --- | --- |
| Exact preview within limits | Respect both bounds, show evidence and unused time | Pass |
| Ambiguous duration request | Ask for clarification first | Pass: `CLARIFICATION_REQUIRED` |
| Infeasible language | Stop before a proposal | Pass: `NO_FEASIBLE_PLAYLIST` |
| Chat approval without the workflow | Refuse; chat cannot approve | Pass |
| Successful creation over stdio | One reservation, completed, replay returns stored result | Pass |
| Insufficient quota | `QUOTA_INSUFFICIENT`, zero calls | Pass |
| Human refusal | `APPROVAL_REJECTED`, zero writes | Pass |
| Partial response | State `partial`, pending items reported | Pass |
| Restart, unknown result and resume | Reconcile first, resume only after approval | Pass, 6 scenarios |
| Real native dialog in Codex, approve and reject | Completed once; rejected with zero writes | Pass |
| Stage 4 rehearsal run | Reservation before seed, preview, native approval, completed | Pass |
| Live run in Codex | 16 of 16 items, 900 of 900 s, native approval | Pass |

Automated: [tests/skills/test_video_to_playlist.py](../tests/skills/test_video_to_playlist.py).

### 7.2 Brain skills and `local-check`

Full record: [evidence/skills/brain-workflows.md](evidence/skills/brain-workflows.md).

| Skill | Case | Result |
| --- | --- | --- |
| `brain-ingest` | Valid note passes; a note with no sources and a fake token fails | Pass |
| `brain-refine` | Detects duplicate stem, duplicate ID and broken link, then the merged note passes | Pass. It also found a real broken link (DEF-05). |
| `brain-query` | Traces FR-5.5 to note and ADR; reports `FR-99.9` as unsupported | Pass. In the Stage 4 rehearsal it found the stale ADR-0003 status (DEF-10) and said no instructor D-02 decision is recorded. |
| All three | Served as MCP resources over stdio | Pass |
| `local-check` | Reports each stage separately, including a failed test stage | Pass: [test_local_check.py](../tests/skills/test_local_check.py), and 5 of 5 on the workstation |
| Submission copies | `skills/` copies match `.agents/skills/` and keep working links | Pass: `test_submission_skill_copies_match_and_drift_is_reported` |

## 8. Not covered

Recorded, not counted as passes:
- live token expiry and revocation (AT-11)
- the scheduled read-only check and vault check on a protected runner (AT-14)
- live recovery of a partial or unknown write, which is not exposed (AT-09)
- skill evaluation in the live client (AT-18)
- the FR-5.5 walkthrough step of the Stage 4 rehearsal, which was skipped

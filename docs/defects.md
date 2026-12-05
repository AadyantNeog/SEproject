# Defect log

YouTube Video Intelligence MCP Server · release `v1.0.0` · Stage 3 testing
submission

Bugs found during development, review, live runs and the Stage 4
rehearsal. Each has its fix and the regression test that now guards it.
Work items and their history are in
[GitHub Issues](https://github.com/AadyantNeog/SEproject/issues?q=is%3Aissue).
The release-cycle subset is also in the
[release record](evidence/release/README.md#defects-and-regressions-found-in-this-cycle).

| ID | Found | How found | Defect | Fix | Regression test |
| --- | --- | --- | --- | --- | --- |
| DEF-01 | 26 Nov 2026 | J2-02 review | Channel lookups by ID asked for the API's default page size of 5, so a request for 6 channels marked the sixth as missing | Request the batch size explicitly, in chunks of 50 ([#21](https://github.com/AadyantNeog/SEproject/issues/21), [PR #23](https://github.com/AadyantNeog/SEproject/pull/23)) | `test_get_videos_and_get_channels_batch_in_chunks_of_50` in [test_provider_contract.py](../tests/integration/test_provider_contract.py) |
| DEF-02 | 26 Nov 2026 | J2-02 review | The fixture transport reported an unimplemented write route as an outcome needing reconciliation, instead of a definite refusal | Return HTTP 405 and a non-retryable `PROVIDER_UNAVAILABLE`, recorded in the fixture audit ([PR #23](https://github.com/AadyantNeog/SEproject/pull/23)) | `test_write_adapter_composition_fails_closed_when_absent_and_delegates_when_attached` (asserts HTTP 405 and `PROVIDER_UNAVAILABLE`) in [test_provider_contract.py](../tests/integration/test_provider_contract.py) |
| DEF-03 | 26 Nov 2026 | P2-03 manual run on Windows | The native approval helper exited before showing the dialog, because Tcl could not find `init.tcl` from the virtual environment | Environment fix: point `TCL_LIBRARY` and `TK_LIBRARY` at the base Python install ([PR #17](https://github.com/AadyantNeog/SEproject/pull/17), [record](evidence/native-approval/README.md)). The product already failed closed, with no grant. | `test_native_helper_launch_error_fails_closed` and `test_helper_failure_fails_closed_without_a_grant` in [test_human_approval.py](../tests/security/test_human_approval.py) |
| DEF-04 | 27 Nov 2026 | J2-04 review | Library continuation restarted sources that had already finished, playlist item pages could use a tight budget before other sources started, and a non-default video lookup cost was rejected as a quota mismatch | One turn per source before second pages, account-bound continuation state, and quota-profile pricing ([#40](https://github.com/AadyantNeog/SEproject/issues/40), [PR #41](https://github.com/AadyantNeog/SEproject/pull/41)) | `test_continuation_finishes_unstarted_sources_and_pending_playlist_items` in [test_library_sources.py](../tests/integration/test_library_sources.py) |
| DEF-05 | 27 Nov 2026 | `brain-refine` and the knowledge validator | A brain note linked to `[[05-operation-journal-retention-and-live-gates]]`, which does not exist (it is ADR-0005) | The link was repaired with `brain-refine` ([PR #50](https://github.com/AadyantNeog/SEproject/pull/50), [evaluation](evidence/skills/brain-workflows.md)) | `scripts/validate_knowledge.py` in CI, and `test_sk02_brain_refine_detects_and_verifies_duplicate_and_broken_link_fixes` in [test_brain_workflows.py](../tests/skills/test_brain_workflows.py) |
| DEF-06 | 28 Nov 2026 | J2-08 probe | `compare_periods` reported denied or unrequested sources as `0 → 0` "no events", presenting missing evidence as zero activity | Compare only retrieved sources, and warn about the others ([PR #60](https://github.com/AadyantNeog/SEproject/pull/60)) | `test_denied_and_unrequested_sources_are_not_reported_as_zero` (fails on the old code) and `test_unretrieved_sources_are_not_compared_as_zero_activity` |
| DEF-07 | 28 Nov 2026 | J2-07 audit | The consent runbook required a live disconnect, but the CLI had only `auth` | Added `yt-intel disconnect`, which revokes, deletes local data and blocks later reads ([PR #63](https://github.com/AadyantNeog/SEproject/pull/63)) | `test_cli_disconnect_revokes_deletes_and_blocks_the_live_check` and `test_cli_disconnect_reports_failed_revocation_but_still_deletes` in [test_live_read_check.py](../tests/integration/test_live_read_check.py) |
| DEF-08 | 28 Nov 2026 | Live runs in Codex | Link fragments such as `https` and `lnk` in descriptions counted as shared terms, so re-uploads that copied the official description outranked official videos | `ranking-v2` and `channel-ranking-v2` remove links before tokenising ([PR #79](https://github.com/AadyantNeog/SEproject/pull/79)) | `test_links_are_removed_before_tokenising` and `test_shared_links_do_not_create_similarity` in [test_metadata_ranking.py](../tests/unit/test_metadata_ranking.py) |
| DEF-09 | 29 Nov 2026 | Stage 4 rehearsal | `check_local.py` failed its test stage because pytest's shared per-user temp folder was access-denied on the workstation | `check_local` gives pytest a private `--basetemp` inside its own workspace ([PR #83](https://github.com/AadyantNeog/SEproject/pull/83)) | `test_pytest_uses_a_private_basetemp_in_the_workspace` in [test_local_check.py](../tests/skills/test_local_check.py) |
| DEF-10 | 29 Nov 2026 | `brain-query` in the Stage 4 rehearsal | ADR-0003 still said Windows client proof was pending after the proof existed | Amendment linking the native-dialog and live evidence ([PR #84](https://github.com/AadyantNeog/SEproject/pull/84)) | None: a documentation defect. `brain-query` found it. |

## Quality observations, not defects

These came from live runs. No limit, constraint or rule was broken, so they
are recorded as follow-up candidates rather than bugs. See the
[live evidence](evidence/live/README.md).

- **Short clips crowd playlists.** `greedy-relevance-v1` packs by
  relevance, so Shorts with the song name in the title fill much of the
  time.
- **Weak channel matches.** Channel similarity samples 5 uploads from at
  most 10 channels, so scores are low.
- **Lyric words dominate after `ranking-v2`.** With links removed, common
  lyric words such as `we`, `make` and `tell` become the shared terms.

## Corrected test expectation

One test expectation was wrong, not the code: moving a stored proposal's
expiry produces `PROPOSAL_CHANGED`, because the digest covers the expiry.

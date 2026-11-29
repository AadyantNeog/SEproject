# Changelog

All notable changes to the YouTube Video Intelligence MCP Server. Entries
name the task ID and the actual author of the work. Fixture evidence and
live evidence are reported separately. Releases are tagged `vX.Y.Z`.

## v1.0.0: 29 November 2026 (PRs #57 to #85)

Checked on `main` at `f362936`. The release PR changes only the version
number and these records. Tagged [`v1.0.0`](https://github.com/AadyantNeog/SEproject/releases/tag/v1.0.0) on `6c57d72` by Aadyant.

Implemented by Aadyant with AI assistance (Claude Code). Owner reviews are
recorded on #57 to #80 ([release record](docs/evidence/release/README.md)). J2-07, J2-08 and P2-08 were transferred from Jeswin and Paul by
team decision ([ADR-0010](docs/adr/0010-solo-completion-ownership-transfer.md)).

### Added

- **Live write evidence.** A supervised live playlist was created in
  Codex through the native dialog: 16 of 16 items, 859 general units
  spent of 2,583 reserved.
- **Live creation (ADR-0013).** The live video-to-playlist workflow and
  approved playlist creation through the native dialog, with the whole
  budget reserved first, the write scope, one attempt per write and
  `get_operation`. Live recovery is not exposed.
- **Live evidence.** Live FR-1 to FR-4 and the FR-5 preview ran in Codex
  Desktop against the real API. The record includes quota totals and
  three ranking-quality observations.
- **D-02 (ADR-0012).** D-02 is resolved by Aadyant's team-lead
  decision, recorded in `d02-status.json` with
  `basis: "team-lead-decision"`. It is not instructor or provider
  evidence. Live derived tools now run for the team's own authorised
  accounts. Live writes are not covered.
- **Release (ADR-0011 step two).** Live derived handlers for
  `find_similar_videos`, `find_similar_channels`, `recommend_videos`,
  `analyse_library` and a preview-only `propose_playlist`, in
  `mcp/live_derived.py`. They run only while the reviewed D-02 record is
  resolved. The shared services take an injected `DerivedProcessingCheck`
  whose default stays fixture-only. D-02 itself is still unresolved, so
  nothing changes in practice until a human records it.
- **A2-08.** An NFR-08 feature benchmark (`scripts/benchmark_features.py`)
  with a deterministic 200-candidate workload and MCP stdio targets. Also a
  feature evidence record and the now-automated video-to-playlist
  end-to-end fixture cases.
- **J2-07.** The `yt-intel disconnect` command, a fixed-budget live
  read-only check (`scripts/live_read_check.py`) and a weekly
  `live-read-only.yml` workflow gated on recorded prerequisites. Also a
  setup, consent, disconnect and recovery runbook, and the policy and
  consent readiness record.
- **J2-08.** Stdio read-path tests: exact FR-4 totals, UTC boundaries,
  denied and sparse sources, typed read failures, retention and disconnect.
  Also cached-read benchmark targets.
- **P2-08.** Stdio write, authority and quota acceptance tests, using a
  shared launcher with isolated test seams. Also the write, quota and
  recovery evidence.
- **Release.** Knowledge validation in offline CI, an as-built architecture
  and ER page, the release requirement trace and the release-candidate
  record.

### Changed

- **Ranking v2.** `ranking-v2` and `channel-ranking-v2` remove links before
  tokenising, so URL fragments no longer count as shared terms (live
  observation 1).
- Planning version 2.3 records the ownership transfer. The validator checks
  review rules by implementer and accepts real issue and PR links.
- `coverage.csv` now links real issues and PRs for merged tasks.

### Fixed

- **Local check temp folder.** `check_local.py` now runs pytest with a
  private `--basetemp` in its workspace, so an unreadable shared pytest
  temp folder no longer fails the test stage (D-2026-11-29-1).
- Period comparison no longer reports denied, unavailable or unrequested
  library sources as zero activity (J2-08).

## Merged to `main` before 28 November 2026

- **Aadyant.** A2-01 to A2-07: contracts, ranking, recommendations,
  planning, MCP composition, presentation and the product skill.
  PRs #2, #3, #7, #9, #11, #13, #15, #20, #24, #25, #30–#35, #44, #47, #48.
- **Jeswin.** J2-01 to J2-06: parsing and accounted HTTP, the read
  provider, OAuth and the vault, library collection, analytics and the
  knowledge skills. PRs #19, #23, #29, #41, #46, #50.
- **Paul.** P2-01 to P2-07: SQLite storage, quota, native approval, guarded
  creation, recovery, offline CI and the local check. PRs #5, #17, #27,
  #38, #39, #43, #52.

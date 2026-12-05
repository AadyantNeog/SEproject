# Submission index

YouTube Video Intelligence MCP Server (Project 1) · release
[`v1.0.0`](https://github.com/AadyantNeog/SEproject/releases/tag/v1.0.0)

Team: Aadyant Neog (BT2024186, team lead), Jeswin Jose (BT2024142) and
Paul T Mathew (BT2024135). One repository serves both submissions, as a TA
confirmed. This page maps each checklist item to its file.

## Project Submission 2: design

| Required | Where |
| --- | --- |
| Design doc: architecture, design documentation and UML diagrams | [docs/design.md](docs/design.md), with use case, class, state and deployment diagrams. The component, sequence and ER diagrams are in [docs/developer/architecture.md](docs/developer/architecture.md). |
| `docs/adr/`: decision records, each citing a distilled note | [docs/adr/](docs/adr/), ADR-0001 to ADR-0013. `scripts/validate_knowledge.py` fails if an ADR cites no note in `brain/resources/`. |
| `skills/brain/brain-refine/SKILL.md` | [skills/brain/brain-refine/SKILL.md](skills/brain/brain-refine/SKILL.md) |
| `skills/brain/brain-query/SKILL.md` | [skills/brain/brain-query/SKILL.md](skills/brain/brain-query/SKILL.md) |
| `skills/local-check/SKILL.md` | [skills/local-check/SKILL.md](skills/local-check/SKILL.md) |
| `brain/`: `index.md`, `log.md`, refined PARA notes, Stage 2 review note | [brain/index.md](brain/index.md), [brain/log.md](brain/log.md), the PARA folders `inbox/`, `projects/`, `areas/`, `resources/` and `archive/`, and the [Stage 2 design review](brain/projects/youtube-mcp/stage-2-design-review.md) |

## Project Submission 3: testing

| Required | Where |
| --- | --- |
| `tests/`: unit, integration, system (FR-1 to FR-5), negative and security tests with fixtures | [tests/](tests/): `unit/`, `integration/`, `system/`, `security/`, `skills/` and `performance/`, 375 tests. Negative tests are mapped in [docs/testing.md §3](docs/testing.md#3-negative-tests). Fixtures are in [tests/fixtures/](tests/fixtures/). |
| `docs/testing.md`: plan, cases, results, skill evaluation | [docs/testing.md](docs/testing.md) |
| `skills/video-to-playlist/SKILL.md` with its test results | [skills/video-to-playlist/SKILL.md](skills/video-to-playlist/SKILL.md). Results: [docs/testing.md §7.1](docs/testing.md#71-video-to-playlist-product-skill-sk-04-to-sk-06) and [docs/evidence/skills/video-to-playlist.md](docs/evidence/skills/video-to-playlist.md). |
| `docs/defects.md` | [docs/defects.md](docs/defects.md), 10 defects with fixes and regression tests |
| `docs/traceability.md` | [docs/traceability.md](docs/traceability.md), all 46 requirements |
| Stage 3 review note in `brain/` | [brain/projects/youtube-mcp/stage-3-testing-ci-review.md](brain/projects/youtube-mcp/stage-3-testing-ci-review.md) |

## Notes for the reader

- **Skill locations.** MCP clients such as Codex discover skills in
  `.agents/skills/`, so those files are the originals. The `skills/` copies
  exist for this checklist. The knowledge validator fails CI if a copy
  drifts from its original.
- **Fixture and live evidence are separate.** Automated tests use synthetic
  fixtures. Live runs with a real account are recorded in
  [docs/evidence/live/](docs/evidence/live/README.md).
- **D-02.** Live derived processing runs on a team-lead decision
  ([ADR-0012](docs/adr/0012-d02-team-lead-resolution.md)), not instructor
  approval.
- **What was not done** is listed in the
  [release record](docs/evidence/release/README.md#not-done-at-release).
- **Requirements:** the submitted [SRS](docs/requirements/SRS.md).
  A study guide for the whole project is in
  [docs/STUDY_GUIDE.md](docs/STUDY_GUIDE.md).

# Traceability Matrix: Scrape Movies

## Metadata
| Key | Value |
| --- | --- |
| ID | TM-001 |
| CrossReference | [BC-001], [SA-001], [PP-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006], [RC-001], [RC-002], [RC-003], [RC-004], [RC-005], [RC-006], [RC-007], [RC-008], [RC-009], [RC-010], [RC-011], [RC-012], [RC-013], [RC-014], [RC-015], [RC-016], [RC-017], [RC-018], [RC-019], [RC-020] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version; created with the baseline milestone and its review records (autonomous, not independent) | [51ab15b] |

---

## Purpose

Tracks backward and forward links between the artifact instances of Scrape Movies so that the traceability of the documents is measurable. A row is added or updated whenever an instance is created or reviewed.

## Traceability Table

| Artifact Instance | Type | Language | Domain | Upstream (Backward Link) | Downstream (Forward Link) | Last Reviewed (RC-ID) |
| --- | --- | --- | --- | --- | --- | --- |
| [BC-001] | BC | en | education | - | [SA-001], [PP-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006] | [RC-016], [RC-001] |
| [SA-001] | SA | en | it | [BC-001] | [PP-001] | [RC-002] |
| [PP-001] | PP | en | education | [BC-001], [SA-001] | [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006] | [RC-017], [RC-003] |
| [MIL-001] | MIL | en | it | [BC-001], [PP-001] | [MIL-002] | [RC-004], [RC-009], [RC-010], [RC-011] |
| [MIL-002] | MIL | en | it | [BC-001], [PP-001], [MIL-001] | [MIL-003] | [RC-005], [RC-012] |
| [MIL-003] | MIL | en | it | [BC-001], [PP-001], [MIL-002] | [MIL-004] | [RC-006], [RC-013] |
| [MIL-004] | MIL | en | it | [BC-001], [PP-001], [MIL-003] | [MIL-005] | [RC-007], [RC-014] |
| [MIL-005] | MIL | en | it | [BC-001], [PP-001], [MIL-004] | [MIL-006] | [RC-008], [RC-015] |
| [MIL-006] | MIL | en | education | [BC-001], [PP-001], [MIL-005] | - | [RC-018], [RC-020] |
| Wiki | Wiki | en, da, ms | education | [BC-001], [MIL-006] | - | [RC-019] |

## Concern Coverage

| Concern (CN-ID) | Views that answer it | Decisions (ADR) | Quality check (TP) | Status |
| --- | --- | --- | --- | --- |
| CN-001 | [MIL-002], [MIL-003], [MIL-004] (the lecture steps and their screenshots) | - | - | Covered |
| CN-002 | [PP-001] (one gateway, one branch, one pull request), [MIL-006] (criteria 7 and 8) | - | - | Covered |
| CN-003 | [MIL-001] (criterion 6), [MIL-006] (criterion 6) | - | - | Covered |
| CN-004 | [MIL-002], [MIL-003], [MIL-004] | - | - | Covered |
| CN-005 | [MIL-001] (criterion 1), [MIL-006] (criterion 4, the README check) | - | - | Covered |
| CN-006 | [MIL-001] (criterion 1), [MIL-006] (criterion 2) | - | - | Covered |
| CN-007 | [MIL-001] (criteria 3 and 4), [MIL-006] (criterion 4) | - | - | Covered |
| CN-008 | [MIL-001] (criterion 2), [MIL-006] (criterion 5) | - | - | Covered |
| CN-009 | [MIL-005] (criteria 1 to 3), [MIL-006] (criterion 3) | - | - | Covered |

## Open Inconsistencies

| # | Views | Inconsistency | Found in (RC-ID) | Status | Resolved in |
| --- | --- | --- | --- | --- | --- |
| 1 | [MIL-001], [BC-001], [PP-001] | The documents still name the shared workflow repository `TirSystem/github-action`; the callers use `TirSystem/git-workflows` | [RC-017] | Closed | Recorded in the Open Issues of [PP-001]; the earlier documents are accepted and are not edited |

## Coverage Notes

- `-` in Upstream means the instance is foundational, in Downstream that nothing is built on it yet.
- This matrix was created with [MIL-006]; until then the project had no traceability matrix.
- The wiki (`docs/wiki/`) is documentation, not an artifact with an ID or a Language and Domain row; it has its own review record, [RC-019].
- The domain of [BC-001], [PP-001], [MIL-006] and the wiki is `education` since [MIL-006]. The other documents keep the domain `it` they were accepted with; a change of their domain would need a new review of each (see the Open Issues of [PP-001]).
- [MIL-006] changes no source file. Its one change under `tests/` (the sidebar check) is reviewed in [RC-020]. The review records RC-009 to RC-015 review the code of MIL-001 to MIL-005 (listed with their milestone). No view or test-plan artifact exists (the scope excludes them), so the milestones' Go/No-Go criteria are the quality checks.

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[MIL-001]: ../milestones/mil-001-repository-setup.md
[MIL-002]: ../milestones/mil-002-parse-html.md
[MIL-003]: ../milestones/mil-003-hacker-news.md
[MIL-004]: ../milestones/mil-004-top-100-movies.md
[MIL-005]: ../milestones/mil-005-wiki.md
[MIL-006]: ../milestones/mil-006-framework-baseline.md
[RC-001]: ./reviews/rc-001-business-case.md
[RC-002]: ./reviews/rc-002-stakeholder-analysis.md
[RC-003]: ./reviews/rc-003-project-plan.md
[RC-004]: ./reviews/rc-004-mil-001-repository-setup.md
[RC-005]: ./reviews/rc-005-mil-002-parse-html.md
[RC-006]: ./reviews/rc-006-mil-003-hacker-news.md
[RC-007]: ./reviews/rc-007-mil-004-top-100-movies.md
[RC-008]: ./reviews/rc-008-mil-005-wiki.md
[RC-009]: ./reviews/rc-009-mil-001-python.md
[RC-010]: ./reviews/rc-010-mil-001-workflows.md
[RC-011]: ./reviews/rc-011-mil-001-yaml.md
[RC-012]: ./reviews/rc-012-mil-002-python.md
[RC-013]: ./reviews/rc-013-mil-003-python.md
[RC-014]: ./reviews/rc-014-mil-004-python.md
[RC-015]: ./reviews/rc-015-mil-005-python.md
[RC-016]: ./reviews/rc-016-business-case-baseline.md
[RC-017]: ./reviews/rc-017-project-plan-baseline.md
[RC-018]: ./reviews/rc-018-milestone-006.md
[RC-019]: ./reviews/rc-019-wiki.md
[RC-020]: ./reviews/rc-020-mil-006-python.md
[51ab15b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/commit/51ab15ba4ba925bc069994b0f9765e350182ac9c

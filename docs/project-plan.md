# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-10-28 | Deprecated | Jens Tirsvad Nielsen | S01 (AI as stand-in, autonomous mode) | Initial version | [dcef5e6] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline gateway MIL-006 with its schedule row, scope coverage, dependency, risk and Gantt entries; recorded the move of the end date and the domain and workflow-name differences in the Planning Assumptions and Open Issues; set the domain to education; reviewed in autonomous mode, not independent | [51ab15b] |

---

## Purpose

Schedule the five gateways that deliver the Day 45 scraping repository, and a sixth, the framework baseline ([MIL-006]), that follows them. The Business Case sets no deadline for the first five, so the plan only fixes the order and a working window per gateway.

## Planning Assumptions

- Week 1 starts 2026-10-28; the plan ends by 2026-11-14 (no hard deadline in [BC-001]).
- Phase length: two to four days; each phase is one branch and one pull request.
- Communication follows [SA-001]: plan acceptance in chat, one pull request per milestone, run summary at the end.
- Autonomous mode: S01 accepts this plan once; the AI then runs every gateway and acts as stand-in reviewer, recorded in each RC record.
- The baseline gateway MIL-006 starts 2026-11-16 and ends 2026-11-23, one week (source: [BC-001], Constraints). It brings the finished project to the baseline of the framework, a decision of S01; the first five gateways keep their dates, so the end date of the plan moves from 2026-11-14 to 2026-11-23 because of it.
- For MIL-006 S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Constraints and Risks).

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Repository Setup | [MIL-001] | 2026-10-28 to 2026-10-30 | 2026-10-30 | S01 | none (technical tasks) | Repository metadata, configuration, README, CI | [Milestone 259](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/milestone/259) (closed) |
| Parsing HTML | [MIL-002] | 2026-10-31 to 2026-11-03 | 2026-11-03 | S01 | none (technical tasks) | `soup_basics` module, tests, screenshots | [Milestone 260](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/milestone/260) (closed) |
| Hacker News | [MIL-003] | 2026-11-04 to 2026-11-06 | 2026-11-06 | S01 | none (technical tasks) | `hacker_news` module, ethics note, screenshots | [Milestone 261](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/milestone/261) (closed) |
| Top 100 Movies | [MIL-004] | 2026-11-07 to 2026-11-10 | 2026-11-10 | S01 | none (technical tasks) | `movies` module and `movies.txt`, screenshots | [Milestone 262](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/milestone/262) (closed) |
| Wiki | [MIL-005] | 2026-11-11 to 2026-11-14 | 2026-11-14 | S01 | none (technical tasks) | Wiki in en, da, ms | [Milestone 263](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/milestone/263) (closed) |
| Framework baseline | [MIL-006] | 2026-11-16 to 2026-11-23 | 2026-11-23 | S01 | none (technical tasks) | The adopted framework release, the wiki sidebar in the framework's shape, the README, licence and project URL metadata, the traceability matrix and review records | [Milestone 560](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/milestone/560) |

```plantuml
@startgantt
Project starts 2026-10-28
[Repository Setup] starts 2026-10-28 and ends 2026-10-30
[Parsing HTML] starts 2026-10-31 and ends 2026-11-03
[Hacker News] starts 2026-11-04 and ends 2026-11-06
[Top 100 Movies] starts 2026-11-07 and ends 2026-11-10
[Wiki] starts 2026-11-11 and ends 2026-11-14
[MIL-001 Go/No-Go] happens 2026-10-30
[MIL-002 Go/No-Go] happens 2026-11-03
[MIL-003 Go/No-Go] happens 2026-11-06
[MIL-004 Go/No-Go] happens 2026-11-10
[MIL-005 Go/No-Go] happens 2026-11-14
[Framework baseline] starts 2026-11-16 and ends 2026-11-23
[MIL-006 Go/No-Go] happens 2026-11-23
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| `pyproject.toml`, `.gitignore`, `Doxyfile`, `constants.py`, README skeleton | [MIL-001] |
| Repository description and topics, workflows | [MIL-001] |
| Parsing HTML, finding and selecting elements | [MIL-002] |
| Hacker News scraping and the ethics note | [MIL-003] |
| 100 movies and `movies.txt` | [MIL-004] |
| Wiki in en, da, ms and screenshots per step | [MIL-005] (screenshots are taken in MIL-002 to MIL-004) |
| The baseline: framework release, wiki sidebar, README, licence and project URL metadata, traceability matrix, review records | [MIL-006] |

## Dependencies

```
MIL-001 → MIL-002 → MIL-003 → MIL-004 → MIL-005 → MIL-006
```

A No-Go on a gateway is fixed and re-reviewed; after three failed rounds the run stops and reports (AGENTS.md). Later dates move by the same amount; S01 decides a move of the end date.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Target repository name differs from the one named in the request | Metadata set on the wrong repository | Resolved: S01 chose the origin remote at plan acceptance |
| Reusable workflow path differs (`TirSystem/git-workflows` in the template, `TirSystem/github-action` named in the request) | Workflow calls fail | Verify the path on the host in MIL-001 before installing |
| Danish and Malay translation quality | Review finds errors | Keep sentences short; English is authoritative |
| Network access to Wayback during the run | Fixture cannot be saved | Retry once; alternative live Empire URL |
| A continuous integration (CI) check fails on the pull request of MIL-006 | The merge is delayed past 2026-11-23 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 7 of [BC-001]) |

## Open Issues

- Target repository: S01 chose the origin remote (`Tirsvad-Udemy-100-days-of-code/045-scrape-movies`) when accepting the plan; the named `Tirsvad-Udemy-100_days_of_code` is not used.
- Wiki publication is a scoped workflow in `TirSystem/github-action` (no file needed) while the framework template `publish-wiki.yml` also exists; MIL-001 records which one applies.
- "Screenshot per lecture step" is planned as rendered terminal output and browser-pane captures, never host desktop capture.

- The Gateway Schedule links the milestones of the git host that existed; the baseline milestone is linked after the sync.
- The shared workflow repository is `TirSystem/git-workflows` since the commit "Use git-workflows and the scoped workflows"; the earlier documents (the Plan Risks and Open Issues above, [BC-001] objective 6 and the deliverable of [MIL-001]) still name it `TirSystem/github-action`, as it was named when they were accepted.
- Domain: since [MIL-006] the plan, the Business Case and the baseline milestone have the domain `education`. The other documents (Stakeholder Analysis, milestones MIL-001 to MIL-005 and the review records RC-001 to RC-015) keep the domain `it` they were accepted with; they are not changed by the baseline, and a change of their domain would need a new review of each.
- Live websites: the scrapers read Hacker News, Empire and the Internet Archive only when a command is run on purpose, one request per run, with a `User-Agent`, after reading `robots.txt` (see the ethics page of the wiki); the tests use saved pages. MIL-006 runs no scraper against a live site.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-repository-setup.md
[MIL-002]: ./milestones/mil-002-parse-html.md
[MIL-003]: ./milestones/mil-003-hacker-news.md
[MIL-004]: ./milestones/mil-004-top-100-movies.md
[MIL-005]: ./milestones/mil-005-wiki.md
[dcef5e6]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/commit/dcef5e6e6e7ec16162817d3ec0ce1b303e0a3a63
[MIL-006]: ./milestones/mil-006-framework-baseline.md
[51ab15b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/045-scrape-movies/commit/51ab15ba4ba925bc069994b0f9765e350182ac9c

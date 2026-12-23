# Schedule

> Planning worksheet: replace all URL placeholders and dates with actual authorized repository links, course deadlines, and issue statuses. The proposed effort totals 42 hours. Nothing below is represented as completed.

[Project Overview](CLASSROOM_REPO_URL/wiki/Project-Overview) | [GitHub Project-Schedule](PROJECT_BOARD_URL)

## Sprint Plan

| Sprint | Target | Planned effort | Dates | Status |
|---|---|---:|---|---|
| 1 | Boot and communicate with BeagleBone Black | 12 h | Confirm dates | Planned |
| 2 | Monitoring and TCP service | 15 h | Confirm dates | Planned |
| 3 | Image integration and hardware demonstration | 15 h | Confirm dates | Planned |
| **Total** | | **42 h** | | |

## Sprint 1 — Detailed Issue Tracking

| Task | Issue | Assignee | Effort | Depends on | Status |
|---|---|---|---:|---|---|
| Configure build environment | [Issue](ISSUE_1_URL) | namdeodhawle (confirm in Classroom) | 3 h | None | Todo |
| Configure BSP and build baseline image | [Issue](ISSUE_2_URL) | namdeodhawle (confirm in Classroom) | 5 h | Issue 1 | Todo |
| Boot from microSD | [Issue](ISSUE_3_URL) | namdeodhawle (confirm in Classroom) | 2 h | Issue 2 | Todo |
| Verify Ethernet and SSH/console | [Issue](ISSUE_4_URL) | namdeodhawle (confirm in Classroom) | 2 h | Issue 3 | Todo |

## Sprint 2 — Planned Tasks

- Collect CPU, memory and storage data (5 h).
- Implement synchronized monitoring and TCP request/response handling (6 h).
- Implement bounded timestamped logging and host tests (4 h).

## Sprint 3 — Planned Tasks

- Create Yocto recipe and automatic service startup (5 h).
- Deploy, validate repeated connections and log retention on real hardware (6 h).
- Document evidence, reproducible steps and demonstration video (4 h).

## Status reporting

Update each Issue and its Project-Schedule status column as work starts, blockers are identified, or acceptance criteria are verified. Replace the schedule links with real issue URLs. Keep this table synchronized with the Issues and do not mark anything Done until its criteria are met.

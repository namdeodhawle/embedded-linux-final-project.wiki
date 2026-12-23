# Project Schedule

> Planning draft. Update the dates, assignee, actual issue URLs, public project board URL and statuses before submission. All work below is planned; no tasks are claimed completed.

[Project Overview](https://github.com/namdeodhawle/embedded-linux-final-project/wiki/Project-Overview) | [GitHub Issues](https://github.com/namdeodhawle/embedded-linux-final-project/issues)

Public GitHub Project-Schedule board: add actual URL after creation. The current personal repository links are provisional until the official Classroom repository is confirmed.

## Sprint Schedule

| Sprint | Target | Planned date | Estimated effort | Status |
|---|---|---|---:|---|
| 1 | Yocto environment, board image, boot and networking | Day 1 — confirm actual date | 11 hours | Planned |
| 2 | Monitoring and TCP service | Day 2 — confirm actual date | 11 hours | Planned |
| 3 | Yocto integration, hardware tests and demo | Day 3 — confirm actual date | 11 hours | Planned |
| **Total** | | | **33 hours** | |

## Student Issues — Sprint 1

Create these four GitHub issues, assign each to your own GitHub account and link the real issues from the table. Issue identifiers below are logical labels, not existing GitHub issue numbers. Do not mark started or completed until verified.

| Task | Assignee | Hours | Issue URL | Blocked by | Blocks | Status |
|---|---|---:|---|---|---|---|
| S1-A: Prepare Yocto build environment | namdeodhawle | 3 | Add real URL | None | S1-B | Todo |
| S1-B: Configure BSP and build a baseline image | namdeodhawle | 4 | Add real URL | S1-A | S1-C | Todo |
| S1-C: Boot image on BeagleBone Black Rev C | namdeodhawle | 2 | Add real URL | S1-B | S1-D | Todo |
| S1-D: Verify Ethernet and remote access | namdeodhawle | 2 | Add real URL | S1-C | Sprint 2 hardware validation | Todo |

### S1-A — Prepare Yocto build environment

**Definition of Done**

- [ ] Record the Linux host configuration and selected Yocto revision.
- [ ] Confirm required build dependencies are installed.
- [ ] Initialize the Yocto build environment successfully.
- [ ] Document reproducible setup commands.

**Dependencies:** None. Blocks S1-B. Link S1-B after issue creation.

### S1-B — Configure BSP and build a baseline image

**Definition of Done**

- [ ] Configure the BeagleBone Black machine and required BSP layer.
- [ ] Complete a baseline image build without errors.
- [ ] Record the build command, machine selection and output image path.

**Dependencies:** Blocked by S1-A; blocks S1-C. Link both real issues.

### S1-C — Boot image on BeagleBone Black Rev C

**Definition of Done**

- [ ] Verify the target removable microSD device before writing the image.
- [ ] Boot the physical board from the prepared microSD.
- [ ] Establish console access and record actual board and kernel information.
- [ ] Document boot evidence or any unresolved errors.

**Dependencies:** Blocked by S1-B; blocks S1-D. Link both real issues.

### S1-D — Verify Ethernet and remote access

**Definition of Done**

- [ ] Confirm the board has an operational Ethernet interface and assigned IP address.
- [ ] Establish communication from the development computer.
- [ ] Verify SSH access or record an alternate working access method.
- [ ] Record the actual commands and results.

**Dependencies:** Blocked by S1-C; blocks physical-board validation in Sprint 2. Link the real relevant issues.

## Sprint 2 — Planned Tasks

| Task | Effort |
|---|---:|
| Collect CPU, RAM and uptime metrics | 4 h |
| Implement synchronization, TCP server and command-line client | 5 h |
| Implement timestamped bounded logging and run host-side tests | 2 h |
| **Total** | **11 h** |

## Sprint 3 — Planned Tasks

| Task | Effort |
|---|---:|
| Integrate monitoring service into Yocto recipe and startup | 4 h |
| Deploy to real board and verify behavior, repeated requests and log limits | 5 h |
| Document test results and prepare demonstration | 2 h |
| **Total** | **11 h** |

## Status and Blocker Reporting

Maintain the issue descriptions and public project table with actual sprint numbers, assignees, status, both incoming and outgoing blocker links, and test evidence. Update the top-level schedule when tasks start or finish. Do not report completion until each Definition of Done has been met.

Welcome to the embedded-linux-final-project wiki!

# BeagleBone Black Embedded Linux Health Monitoring System

> **Planning draft:** Review and adapt this document to reflect your own design decisions and the course's academic integrity requirements. The features, milestones and tests below are proposed, not completed results.

## Project Overview

Embedded Linux devices often run unattended, so a local console may not be available when a device becomes slow or runs out of resources. The proposed project is a lightweight system health monitoring application for a BeagleBone Black Rev C that enables an operator to inspect device health over a local network.

A C application will periodically collect CPU utilization, memory utilization and storage usage. It will maintain a timestamped log and make recent measurements available to a remote computer through a TCP socket. The application will be included in a custom Yocto Linux image and started automatically when the board boots.

The project will demonstrate Linux system programming, POSIX threads, network communication, device deployment, cross-compilation, Yocto integration and software testing.

## Hardware

- BeagleBone Black Rev C (available)
- MicroSD card for booting the custom Linux image
- Ethernet cable and local Ethernet network
- Suitable board power supply
- Development PC running a compatible Linux build environment
- Optional 3.3 V USB-to-UART serial adapter for hardware debugging

## Software

| Component | Proposed technology |
| --- | --- |
| Target operating system | Custom embedded Linux image |
| Build system | Yocto Project |
| Board configuration | `beaglebone-yocto` |
| Application language | C |
| Concurrency | POSIX threads and mutexes |
| Communication | TCP/IP over a trusted local network |
| Metrics | `/proc/stat`, `/proc/meminfo`, `statvfs()` |
| Logging | Timestamped text log with bounded file size |
| Remote client | Command-line client on a development computer |
| Development workflow | GitHub commits, Issues and Wiki |

## System Architecture

```mermaid
flowchart LR
    subgraph BBB["BeagleBone Black Rev C"]
        A["Linux system metrics"] --> B["Monitoring thread"]
        B --> C["Mutex-protected latest sample"]
        B --> D["Timestamped log"]
        C --> E["TCP server thread"]
    end
    E <-->|"Ethernet / TCP"| F["Remote PC client"]
    G["Yocto image and startup service"] --> BBB
```

1. The monitoring thread will read system metrics at a proposed five-second interval. CPU utilization will be calculated using differences between consecutive CPU counter readings.
2. The latest sample will be stored in shared memory within the process and protected with a mutex, so that a network request can retrieve a consistent snapshot without racing with the monitoring thread.
3. Measurements will be appended to a timestamped log. A maximum log size or rotation mechanism will prevent unbounded growth.
4. A TCP server listening on a configurable port (proposed default: 9000) will receive a simple status request and return a newline-delimited status response. The server will handle disconnected clients safely.
5. The remote PC will connect over Ethernet to display the current metrics. Initial testing will use an isolated or trusted local network; the service is not intended for public Internet exposure.
6. A Yocto recipe will cross-compile and install the monitoring service. The custom image will include a startup mechanism so that the service launches after boot.

## Sprint 1 — Board and Build Environment

**Target:** Boot a custom Yocto image on the physical BeagleBone Black and establish communication.

- Configure the development environment and board-specific machine.
- Build the baseline Linux image.
- Write the image to the microSD card and boot the physical board.
- Verify the serial console or SSH connection and Ethernet networking.
- Create GitHub Issues for remaining development tasks.

**Acceptance criteria:** The board boots the custom image and the development PC can communicate with it. Record actual build and boot evidence.

## Sprint 2 — Monitoring and Communication

**Target:** Implement the main application and verify its core behavior.

- Collect CPU, memory and storage metrics.
- Implement a periodic monitoring thread and synchronized data access.
- Implement TCP status requests and responses.
- Implement timestamped logging and a configurable sampling interval.
- Test metric collection and socket behavior on the Linux development host, then cross-compile for the board.

**Acceptance criteria:** The application returns valid metrics to the client, logs measurement timestamps and handles a client disconnect without crashing.

## Sprint 3 — Integration and Hardware Testing

**Target:** Integrate the complete service into the custom Linux image and demonstrate it on real hardware.

- Add the service to a Yocto recipe and image.
- Configure automatic startup and orderly shutdown.
- Verify monitoring, logging and Ethernet communication on the actual BeagleBone Black.
- Test log size limits, invalid network requests and repeated connections.
- Document actual results in GitHub Issues and Wiki and prepare the final demonstration video.

**Acceptance criteria:** The monitoring service starts after boot without manual launch, responds to a remote PC and continues functioning during repeated requests. Document the observed test outcomes.

## Project Status

**Current stage: project proposal and repository setup.**

- Hardware platform selected: BeagleBone Black Rev C.
- Build system selected: Yocto Project.
- Personal GitHub repository created, with an initial README committed to the main branch.
- Initial project scope and sprint plan are being prepared.
- Yocto hardware build, application implementation and testing have not yet been verified for this project. Update this section with actual progress as the work proceeds.

## Project Management and Progress

Track individual tasks in GitHub Issues and report sprint progress in the repository Wiki. Each sprint report should identify completed work, planned work, unresolved blockers and links to relevant commits or test evidence.

Repository: https://github.com/namdeodhawle/embedded-linux-final-project

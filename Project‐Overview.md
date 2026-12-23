# BeagleBone Black Embedded Linux Remote Health Monitoring System

> Proposal draft for an individual project. Review and revise the text to reflect your own design, work and course rules. Repository and schedule links currently point to the existing personal working repository; replace them with the official Classroom repository links once confirmed.

## 1. Project Goals and Motivation

Embedded Linux devices often operate without a local display or keyboard. A lightweight remote health monitoring service can make basic system information available to a user on another computer and help identify resource-utilization problems.

The proposed project is a small C application running on a BeagleBone Black Rev C with a custom Yocto Linux image. The application will monitor CPU utilization, memory utilization and system uptime, record timestamped measurements and respond to a remote status request over Ethernet using TCP/IP sockets. A command-line client will display the response on a development PC.

The project will demonstrate a complete embedded Linux development workflow, from cross-compilation and hardware boot to application deployment and testing. No additional sensors, cloud services, graphical dashboards or databases are needed.

### Project Objectives

- Build and boot a custom Yocto image on the physical BeagleBone Black Rev C.
- Collect CPU utilization, memory utilization and uptime from Linux system interfaces.
- Implement a simple C-based TCP status server and remote command-line client.
- Maintain timestamped logs with a size limit.
- Start the monitoring service automatically when the device boots.
- Demonstrate the application on physical hardware and document measured test results.

### System Architecture and Hardware Connectivity

```mermaid
flowchart TD
    P["5V Power Supply"] --> OS
    SD["MicroSD Card"] --> OS

    subgraph BBB["BeagleBone Black Rev C"]
        OS["Yocto Embedded Linux"] --> M["C Monitoring Application"]
        M --> CPU["CPU Usage"]
        M --> RAM["RAM Usage"]
        M --> UP["System Uptime"]
        M --> L["Diagnostic Log"]
        M --> S["TCP Server"]
    end

    S <-->|"Ethernet / TCP-IP"| PC["Remote Computer"]

    classDef board fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef external fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class OS,M,CPU,RAM,UP,L,S board;
    class P,SD,PC external;
```


The microSD card provides the boot image and root filesystem. The BeagleBone Black and development PC connect to the same trusted local Ethernet network. The monitoring thread will periodically read `/proc/stat`, `/proc/meminfo` and `/proc/uptime`. A mutex will protect the current sample. The TCP server will respond to a simple status request using a configurable port (proposed default: 9000). The monitoring service will also append timestamped records to a bounded log file.

## 2. Target Build System

**Yocto Project** will be used to build the embedded Linux image and cross-compile the application for the target ARM processor.

The proposed machine configuration is:

```text
MACHINE = "beaglebone-yoct
<img width="3480" height="426" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/6f369d6f-5ac1-48fa-a4b0-38c45622357a" />
o"
```

A custom layer named `meta-health-monitor` will contain the application recipe and startup configuration. The final image will include the monitoring service and the networking components needed for the local demonstration. The selected Poky and BSP revisions will be recorded during Sprint 1.

Reference: [Yocto Project BSP Developer's Guide](https://docs.yoctoproject.org/scarthgap/bsp-guide/bsp.html).

## 3. Hardware Platform

| Component | Description |
|---|---|
| Target board | BeagleBone Black Rev C (already available; personally sourced) |
| Processor | TI AM3358, ARM Cortex-A8, 1 GHz |
| RAM | 512 MB DDR3L |
| Internal storage | 4 GB eMMC |
| Boot media | microSD card for the custom Linux image |
| Networking | 10/100 Ethernet through the onboard RJ45 port |
| Development host | Compatible x86-64 Linux computer or virtual machine |
| Additional equipment | Ethernet cable, suitable 5 V supply and microSD reader |

No additional sensors or hardware expansion boards are planned.

Yocto provides the `beaglebone-yocto` reference machine through its board-support layer. The image, boot configuration and Ethernet connectivity will be verified on the physical Rev C board during Sprint 1.

### Hardware and Build References

- [Official BeagleBone Black hardware specifications](https://docs.beagleboard.org/boards/beaglebone/black/ch04.html)
- [Yocto Project reference BSP documentation](https://docs.yoctoproject.org/scarthgap/bsp-guide/bsp.html)
- [Course supported hardware guidance](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms)

The reference BSP is available in Yocto; the selected course-compatible branch and hardware boot have not yet been tested.

## 4. Open Source Projects Used

No additional third-party open-source projects or packages beyond the standard Yocto/Linux platform are currently planned. The health-monitoring server and client will use the C standard library and POSIX APIs.

The underlying platform references are:

| Platform | Link | Purpose |
|---|---|---|
| Yocto Project | [yoctoproject.org](https://www.yoctoproject.org/) | Custom Linux image and cross-compilation |
| Linux kernel | [kernel.org](https://www.kernel.org/) | Operating system and system-metric interfaces |
| U-Boot | [docs.u-boot.org](https://docs.u-boot.org/) | Bootloader provided through the board-support configuration |

If any additional third-party dependency is introduced, its purpose, upstream link and license will be documented.

## 5. Previous Content

### Previous Assignment Content

The initial plan is to implement a new monitoring application rather than copy source code from previous assignments. The design will apply concepts practiced in the earlier C, socket communication and Yocto assignments. If existing source is subsequently reused, the original repository, specific components and relevant attribution will be recorded.

### Previously Discussed Course Content

| Course topic | Intended application |
|---|---|
| Linux system programming | Read system information and write diagnostic logs |
| File I/O | Parse Linux /proc files and maintain the log file |
| POSIX threads | Collect measurements independently of socket requests |
| Mutex synchronization | Protect shared monitoring data from concurrent access |
| TCP/IP socket programming | Return health data to a remote client |
| Makefiles and cross-compilation | Build the C server and client |
| Yocto recipes and image configuration | Package the application into an embedded Linux image |
| Startup and shutdown | Start the service at boot and handle termination |
| Linux networking and testing | Validate communication and application behavior on real hardware |

## 6. New Content

The proposed project extends the previous assignment exercises in the following ways:

- Linux resource monitoring: derive CPU utilization from consecutive counter readings, calculate memory utilization using available memory, and read system uptime.
- Application-specific network protocol: implement a small request/response format for status monitoring.
- Bounded diagnostic logging: prevent continuous measurement logging from consuming unlimited storage.
- Hardware-oriented integration testing: verify the service across board boots, repeated client connections and application restarts.

These are intended learning extensions beyond the earlier assignment implementation. Confirm which topics were not already covered by lectures before finalizing this section.

## 7. Shared Material

This is an individual project. The current plan does not involve a concurrent project from another course or copying components implemented by students in previous semesters. Any material actually reused from other coursework, contributors or external sources will be disclosed with attribution and its relationship to the independently implemented work.

## 8. Source Organization

The proposed implementation will be organized in one main course repository, including the Yocto configuration, application, remote client and tests. No second application source repository is presently needed.

| Component | Planned repository | Directory |
|---|---|---|
| Yocto image and BSP configuration | [Main working repository](https://github.com/namdeodhawle/embedded-linux-final-project) | `meta-health-monitor/` |
| Monitoring application | [Main working repository](https://github.com/namdeodhawle/embedded-linux-final-project) | `src/`, `include/` |
| Remote TCP client | [Main working repository](https://github.com/namdeodhawle/embedded-linux-final-project) | `client/` |
| Build and test scripts | [Main working repository](https://github.com/namdeodhawle/embedded-linux-final-project) | `scripts/`, `tests/` |
| Documentation and sprint issues | [Wiki](https://github.com/namdeodhawle/embedded-linux-final-project/wiki/Project-Overview) / [Issues](https://github.com/namdeodhawle/embedded-linux-final-project/issues) | GitHub Wiki and Issues |

Planned layout (not yet an implemented repository tree):

```text
embedded-linux-final-project/
├── README.md
├── Makefile
├── src/
│   ├── main.c
│   ├── monitor.c
│   └── server.c
├── include/
│   └── monitor.h
├── client/
│   └── client.c
├── scripts/
├── tests/
└── meta-health-monitor/
    ├── conf/
    └── recipes-apps/
```

The official course submission repository is still to be confirmed. Replace the provisional links above with the actual Classroom repository links and link the separate public project board when created.

## 9. Team Members

Not applicable — this is an individual submission.

- **GitHub account:** namdeodhawle
- **Role:** Design, implementation, integration, real-hardware testing and documentation.

## 10. Schedule Page

- [Project Schedule](https://github.com/namdeodhawle/embedded-linux-final-project/wiki/Schedule) — create the separate Schedule Wiki page before submission; update the link if using the official Classroom repository.
- [Sprint Issues](https://github.com/namdeodhawle/embedded-linux-final-project/issues) — create and assign the Sprint 1 issues listed on the Schedule page.
- Public Project-Schedule board: add the actual project URL after creating it.

| Sprint | Proposed target | Planned effort |
|---|---|---:|
| Sprint 1 | Custom Yocto image, board boot and local network communication | 11 hours |
| Sprint 2 | CPU/RAM/uptime monitoring, logging and TCP communication | 11 hours |
| Sprint 3 | Image integration, automatic startup, hardware tests and demonstration | 11 hours |
| **Total** | | **33 hours** |

This plan targets three days of implementation; the actual build duration and hardware debugging may require additional time. All milestones are planned, not completed results.

## 11. Project Status

The hardware platform and project scope have been selected. The existing personal repository and Wiki are available. The custom Yocto hardware build, source code implementation and physical board tests have not been verified for this project. Record actual progress and evidence in the GitHub issues, project board and sprint reports as work proceeds.

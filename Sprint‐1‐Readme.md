# BeagleBone Black Rev C — Remote Linux Health Monitor

This is a reference implementation for a small, individual embedded Linux project. It builds a C monitoring daemon, a C command-line client, and a Yocto layer for a BeagleBone Black. Review the source, adapt it and document your own contribution in accordance with your course's Honor Code. Do not claim any hardware results that you have not produced.

## Quick links

- [Project Overview Wiki — current personal working repository](https://github.com/namdeodhawle/embedded-linux-final-project/wiki/Project-Overview) (replace with the course-created repository link if different)
- [Schedule Wiki](https://github.com/namdeodhawle/embedded-linux-final-project/wiki/Schedule) (verify before submission)

- [Project overview draft](docs/Project-Overview.md)
- [Three-sprint schedule and issues](docs/Schedule.md)
- [Sprint 1 report worksheet](docs/Sprint-1.md)
- [Hardware and final demo guide](docs/Hardware-Demo.md)
- [Verified host test results](docs/Test-Results.md)

## Features

- CPU utilization from the delta between aggregate counters in `/proc/stat`.
- Memory utilization using `MemTotal` and `MemAvailable` in `/proc/meminfo`.
- Uptime from `/proc/uptime`.
- Periodic sampling in a POSIX thread and mutex-protected snapshot.
- IPv4 TCP request/response service. Each connection sends `STATUS\n` and receives one newline-terminated JSON object. Invalid requests return an error; an initial sample may return BUSY.
- Bounded log rotation (one active file plus one rotated file).
- Target systemd service runs as an unprivileged user; target service uses port 9000 on a trusted local network.

```mermaid
flowchart TD
    P["5V power supply"] --> B["BeagleBone Black Rev C"]
    S["microSD card"] --> B
    B --> Y["Yocto Linux"]
    Y --> M["C monitor: CPU, RAM, uptime"]
    M --> L["Timestamped log"]
    M --> T["TCP status server"]
    T <-->|"Ethernet / TCP"| C["Remote PC client"]
```

## 1. Native development and tests (Ubuntu PC)

Install the host prerequisites from the official package repositories as needed:

```sh
sudo apt update
sudo apt install build-essential python3 git
make
make test
./scripts/host-demo.sh
```

This demonstrates the application on the Linux host (not on the target). The native default bind address is 127.0.0.1. The tests automatically start and stop a loopback server and use temporary log files.

For manual testing, use two terminals.

```sh
# Terminal 1
./out/health-server --interval 1 --log health.log
# Terminal 2 (wait a second for the initial sample)
./out/health-client 127.0.0.1 9000
tail -n 3 health.log
```

Stop the server with Ctrl+C. Example response shape:

```json
{"timestamp":"YYYY-MM-DDTHH:MM:SSZ","cpu_percent":12.5,"memory_percent":35.2,"uptime_seconds":3600.0}
```

Illustrative values above; actual values are returned by the running system.

## 2. Build embedded image (Ubuntu 20.04 x86-64)

Use native Ubuntu or a supported VM with ample disk space (Yocto Kirkstone recommends at least 90 GB free) and reliable network access. Use a path without spaces. Do not run BitBake as root.

```sh
chmod +x bootstrap.sh build.sh scripts/*.sh
./scripts/install-host-deps.sh
./bootstrap.sh
./build.sh
```

The build helper checks out Poky tag `yocto-4.0.17`, configures `beaglebone-yocto`, adds the local layer and builds `health-monitor-image`. It asks you to choose a unique local lab root password on the first build; only an escaped hash is kept in the ignored build configuration. Do not commit the generated build directory, image or passwords.

The build output should be under:

```text
build-bbb/tmp/deploy/images/beaglebone-yocto/
```

Use the board/flash/demo guide after BitBake produces a valid `.wic` image. **This package does not include a prebuilt Yocto image, does not report a completed BitBake build, and does not include hardware test evidence.**

The pinned older release is selected for consistency with the educational Yocto setup; it is not a production security baseline. The TCP protocol has no authentication/encryption. Use an isolated or trusted LAN and do not expose either the service or lab SSH to the public Internet.

## 3. Real hardware demo

Follow [Hardware-Demo.md](docs/Hardware-Demo.md). After booting the physical board and discovering its Ethernet address, run from the PC:

```sh
./scripts/demo-target.sh BOARD_IP
```

The script queries the real board through TCP and SSH, verifies its model, service enabled/active state and log. If SSH is not available, run the hardware verification script through a serial console and run the client separately on your PC.

## 4. Repository structure

```text
src/                 monitoring and TCP server
include/             monitor interface
client/              command-line TCP client
meta-health-monitor/ Yocto recipe, image, DHCP configuration and systemd unit
scripts/             host setup, demo and hardware verification
tests/               unit and integration tests
docs/                draft overview, schedule, report and demonstration guide
.github/workflows/   native CI checks
```

Copy the contents of this reference project into your existing local repository; **do not replace its .git directory or Wiki history.** In the official Classroom repository, update the README Wiki links and publish your reviewed Wiki pages. Only close issues whose actual Definition of Done is complete. If an item is partial, split the verified portion into a completed issue and link the unfinished follow-on issue.

## Reference documentation

- [Yocto 4.0 quick build](https://docs.yoctoproject.org/kirkstone/brief-yoctoprojectqs/)
- [Yocto 4.0.17 variable glossary](https://docs.yoctoproject.org/4.0.17/ref-manual/variables.html)
- [Yocto board-support guide](https://docs.yoctoproject.org/scarthgap/bsp-guide/bsp.html)
- [BeagleBone Black hardware manual](https://docs.beagleboard.org/boards/beaglebone/black/)
- [Instructor's project organization guide](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Creating-and-organising-your-final-project-on-GitHub)

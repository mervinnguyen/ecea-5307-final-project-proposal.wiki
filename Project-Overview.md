# Raspberry Pi 5B RTC Monitoring Appliance

## Project goals and motivation

This project will produce a headless embedded-Linux appliance that boots on a
Raspberry Pi 5B, reads time from the onboard hardware real-time clock (RTC),
and records a small set of system-health measurements with useful timestamps. It will
demonstrate a reproducible Buildroot image, board-specific configuration,
hardware integration, and a maintainable userspace service.

The appliance is intended to remain useful when network time is unavailable:
while the Pi remains powered, the RTC provides a time source across software
reboots, and health records remain available after a reboot. Time retention
after complete power removal is out of scope without a backup battery. The
first milestone is a reliable local monitor, not a network-facing dashboard.

### High-level design

```text
  +------------------------------------------------+
  |               Raspberry Pi 5B                  |
  |  Onboard RTC --> /dev/rtc0 (Linux RTC driver)  |
  |  Buildroot Linux                               |
  |        |                                       |
  |  Health monitor (C userspace service)          |
  |        |                                       |
  |  Persistent SD storage: /data/health.log       |
  +------------------------------------------------+
       Ethernet / Wi-Fi (optional)
```

The project uses the Raspberry Pi 5B's built-in RTC, exposed by the Linux RTC
subsystem as `/dev/rtc0`. No external RTC module or backup battery is used,
so the RTC keeps time only while the Pi has power. The kernel driver and any
required device-tree configuration for the onboard RTC will be verified in
Sprint 1. Time is set while the system is running (for example from the
network or manually) and validated across reboots. Time retention across a
complete power loss is out of scope and is documented as a limitation.

## Build system

Buildroot 2026.08 will produce the cross-compiled Linux image, root filesystem,
and boot artifacts. The configuration starts from the Raspberry Pi 5 board
support and will add the RTC configuration, monitor application, and startup
integration.

## Hardware platform

- Raspberry Pi 5B
- microSD card for boot and persistent health data
- Onboard Raspberry Pi 5 RTC (no backup battery)
- Stable Pi 5 power supply
- Ethernet or Wi-Fi for optional network-status reporting and development

## Open-source projects

No additional open-source application project is planned for the initial
scope. The implementation will use Buildroot, the Linux kernel and its RTC
subsystem, and packages already included in the base system. The monitor
application and Buildroot integration will be written for this project.

- [Buildroot](https://buildroot.org/)
- [Linux kernel RTC documentation](https://docs.kernel.org/admin-guide/rtc.html)

## Previous coursework and new material

- **Previous assignments:** No source code from earlier assignments is planned
  for reuse. Earlier coursework in Linux user space, cross-compilation, and
  Buildroot will inform the implementation.
- **Previously discussed course concepts:** Buildroot configuration,
  cross-compilation, Linux processes, device files, and C userspace
  programming will be applied in an integrated target system.
- **New or not-yet-covered material:** RTC kernel-driver/device-tree
  integration for the onboard RTC, Buildroot external-tree/package
  integration, persistent data partition setup, and end-to-end validation of
  timestamps across reboots.
- **Other courses:** This project is for the current course; no other course
  deliverables are included.

## Planned implementation and completion criteria

The monitor will be a small C application packaged through a Buildroot
external tree. It will report the RTC/system time, uptime, memory use, root or
data filesystem use, and network-link state when available. A startup service
will periodically append records to persistent storage. It will not expose a
remote control interface.

### Implementation status

The Buildroot 2026.08 image builds successfully with the C health monitor and
BusyBox startup script included. Host smoke tests verify one-shot output,
log appending, explicit unavailable metrics, and invalid-interval handling.
Booting on the Raspberry Pi 5B, reading its onboard RTC, and testing log
persistence across reboot remain pending until the hardware is available.

The project is complete when:

1. A documented Buildroot configuration builds the image reproducibly.
2. The Pi 5B boots the generated image and starts the monitor automatically.
3. The configured RTC is accessible through the Linux RTC interface and
   initializes system time after a software reboot without network time while
   the Pi remains powered.
4. The monitor reports the defined health fields and writes timestamped
   records to persistent storage.
5. Health records remain available after a reboot, and the service handles an
   unavailable optional network connection without failing.
6. Build, flash, configuration, and target-test steps are documented, with
   evidence for the completion criteria.

## Source-code organization

The source, Buildroot external-tree configuration, scripts, and documentation
will be kept together in the
[individual final-project repository](https://github.com/mervinnguyen/ecea-5307-final-project-proposal).
No separate component repositories are planned. The public
[GitHub Projects board](https://github.com/users/mervinnguyen/projects/3)
will track the issues listed in the [schedule](Schedule).

## Project member and role

This is an individual project. Mervin Nguyen is responsible for project
planning, Buildroot and kernel configuration, hardware integration, monitor
implementation, testing, and documentation.

## Schedule

See [Schedule](Schedule.md) for the three-sprint plan and Sprint 1 issue
definitions, current status, and links to the project issues and board.

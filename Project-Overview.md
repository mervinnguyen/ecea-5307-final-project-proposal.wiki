# Raspberry Pi 5B RTC Monitoring Appliance

## Project goals and motivation

This project will produce a headless embedded-Linux appliance that boots on a
Raspberry Pi 5B, reads time from a hardware real-time clock (RTC), and records
a small set of system-health measurements with useful timestamps. It will
demonstrate a reproducible Buildroot image, board-specific configuration,
hardware integration, and a maintainable userspace service.

The appliance is intended to remain useful when network time is unavailable:
the RTC provides a time source at boot, and health records remain available
after a reboot. The first milestone is a reliable local monitor, not a
network-facing dashboard.

### High-level design

```text
                  Ethernet / Wi-Fi (optional)
                              |
  RTC backup battery          v
          |            +---------------+
          +-- I2C ---->| Raspberry Pi 5B |
                       | Buildroot Linux |
                       +-------+-------+
                               |
                  +------------+-------------+
                  |                          |
           /dev/rtc0 + kernel          Health monitor
              RTC driver              C userspace service
                  |                          |
                  +--------------------------+
                               |
                     Persistent SD storage
                       /data/health.log
```

The exact RTC module and its bus/driver details must be confirmed before
implementation. The design assumes it is supported by the selected Linux
kernel and can be exposed through the Linux RTC subsystem as `/dev/rtc0`.

## Build system

Buildroot will produce the cross-compiled Linux image, root filesystem, and
boot artifacts. The configuration will start from the Raspberry Pi 5 board
support available in the chosen Buildroot release, then add the RTC
configuration, the monitor application, and its startup integration. The
chosen release and its Raspberry Pi 5 support will be recorded before Sprint 1
implementation.

## Hardware platform

- Raspberry Pi 5B
- microSD card for boot and persistent health data
- External RTC module with backup battery; exact part number to be confirmed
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
  integration for the selected module, Buildroot external-tree/package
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

The project is complete when:

1. A documented Buildroot configuration builds the image reproducibly.
2. The Pi 5B boots the generated image and starts the monitor automatically.
3. The configured RTC is accessible through the Linux RTC interface and
   provides a usable time after a cold boot without network time.
4. The monitor reports the defined health fields and writes timestamped
   records to persistent storage.
5. Health records remain available after a reboot, and the service handles an
   unavailable optional network connection without failing.
6. Build, flash, configuration, and target-test steps are documented, with
   evidence for the completion criteria.

## Source-code organization

The source, Buildroot external-tree configuration, scripts, and documentation
will be kept together in the individual final-project repository. No separate
component repositories are planned. The GitHub Projects board will track the
issues listed in the [schedule](Schedule.md). The correct final-project
repository and board URLs will be added after they are created; this
coursework repository is not assumed to be that project repository.

## Project member and role

This is an individual project. Mervin Nguyen is responsible for project
planning, Buildroot and kernel configuration, hardware integration, monitor
implementation, testing, and documentation.

## Schedule

[Project Schedule](Schedule)

See [Schedule](Schedule.md) for the three-sprint plan and Sprint 1 issue
definitions. Once the public GitHub Project board is created, its link should
replace this relative link in the published Project Overview wiki page.

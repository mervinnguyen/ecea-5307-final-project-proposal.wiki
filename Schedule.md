# Project Schedule

**Project:** Raspberry Pi 5B RTC Monitoring Appliance  
**Owner:** Mervin Nguyen (individual project)  
**Effort target:** 36 hours total, 12 hours per sprint  
**Project board:** [RTC Monitoring Appliance](https://github.com/users/mervinnguyen/projects/3)  
**Status:** In progress; issue states reflect the current implementation and Pi-access blocker. Actual hours must be entered by the owner.

| Sprint | Planned effort | Issues and status | Sprint outcome |
|---|---:|---|---|
| 1 — Build foundation and start RTC integration | 12 h | [S1-1](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/1) — Closed (image build/config complete); [S1-2](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/2) — Open, blocked on target boot; [S1-3](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/3) — Open, blocked on S1-2 | Reproducible image built; hardware validation carries forward in issue #6. |
| 2 — Monitor and persistent records | 12 h | [S2-1](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/4), [S2-2](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/5) — Closed (implementation/package scope); target checks carried forward | Monitor and startup service included in the generated image; target validation is assigned to Sprint 3. |
| 3 — Reliability, validation, and release | 12 h | [S3-1](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/7) — Open, blocked on Pi access; [S3-2](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/8) — Open, depends on S3-1 | Clean build passed; Pi validation, final target evidence, and release remain. |

## Sprint 1 issue definitions

### [S1-1 — Build reproducible Pi 5B Buildroot image](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/1)

**Effort:** 4 h  
**Depends on:** None  
**Status:** Closed

**Definition of Done**

- Record the chosen Buildroot release and verify it includes Raspberry Pi 5
  support.
- Configure and successfully build the Raspberry Pi 5 image from a documented
  configuration.
- Store the configuration and build instructions in the project repository;
  do not commit generated image files.

**Progress:** Buildroot 2026.08 successfully generated `sdcard.img`; the
configuration, monitor code, and build notes are checked into the project
repository. This build scope is complete and the issue is closed. The Pi boot
test and target version capture are tracked separately in [issue #6](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/6).

### S1-2 — Identify and enable the onboard RTC

**Effort:** 4 h  
**Depends on:** S1-1  
**Status:** Blocked pending Pi boot/RTC verification

**Definition of Done**

- Confirm the kernel driver and device-tree setting that expose the Pi 5
  onboard RTC in the selected Buildroot release, and record them.
- Enable any required kernel and Buildroot configuration and rebuild the
  image.
- On the target, show `/dev/rtc0` is present and readable (for example with
  `hwclock -r`); document the commands and observed output.
- If the RTC is not exposed by the selected kernel, document the blocker and
  the fix path before proceeding.

**Progress:** Waiting for access to the Raspberry Pi 5B to verify `/dev/rtc0`
and read the RTC on the target. This follows the image boot check in
[issue #6](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/6).

### S1-3 — Verify RTC time persists across reboot

**Effort:** 4 h  
**Depends on:** S1-2  
**Status:** Blocked pending Pi access

**Definition of Done**

- Set the RTC to a known time while the target is running (`hwclock -w`).
- Reboot without network access and show system time is initialized from the
  RTC and is within two minutes of an independent reference.
- Document that the onboard RTC has no backup battery and does not retain
  time through a full power loss.
- Record the test setup, commands, results, and time-setting procedure in the
  project documentation.

**Progress:** Waiting for target access to verify RTC time across a reboot
without network access. No battery is installed, so time retention through a
full power loss is explicitly outside scope.

### Sprint 1 carry-over — Boot-test the Pi 5B image

[Issue #6](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/6)
tracks flashing and booting the generated image and recording the target
kernel/userspace versions. It remains open until the Raspberry Pi 5B is
available. RTC validation in S1-2 depends on confirming the image boots.

## Sprint 2 issue definitions

### [S2-1 — Implement and package the system-health monitor](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/4)

**Effort:** 7 h  
**Depends on:** S1-1  
**Status:** Closed; target runtime validation carried forward

**Definition of Done**

- Implement a C monitor that reports time, uptime, memory use, filesystem
  use, and network-link state when available.
- Add a Buildroot external-tree package so the application is built and
  installed reproducibly.
- Validate the output on the Pi 5B and document the source inputs and units
  reported.
- Missing optional network state must be reported clearly and must not stop
  the monitor.

**Progress:** The C application is implemented in the Buildroot external tree,
cross-compiled into the image, and host-smoke-tested. It reports unavailable
RTC/filesystem readings explicitly and can append records. The implementation
scope is complete; validation on the Pi 5B is carried forward to
[issue #7](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/7).

### [S2-2 — Add startup service and persistent health log](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/5)

**Effort:** 5 h  
**Depends on:** S2-1, S1-3  
**Status:** Closed; Pi boot/persistence validation carried forward

**Definition of Done**

- Start the monitor automatically at boot using the project's init system.
- Append periodic, timestamped records to a documented persistent location
  on the SD card.
- Reboot the target and verify earlier records remain available and new
  records are appended.
- Document the log format, interval, storage location, and behavior if
  storage cannot be written.

**Progress:** The BusyBox init script and 60-second append-to-`/data/health.log`
configuration are included in the generated image. Boot startup and record
retention across target reboot are carried forward to
[issue #7](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/7).

## Sprint 3 issue definitions

### [S3-1 — Validate Pi 5B RTC, monitor startup, and persistent logging](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/7)

**Effort:** 7 h  
**Depends on:** S2-2, S1-2, S1-3, and #6
**Status:** Blocked pending Pi access

**Definition of Done**

- Boot the image on the Raspberry Pi 5B and record kernel and userspace versions.
- Verify the onboard RTC is readable and initializes time across a software
  reboot without network access; document the no-battery power-loss limitation.
- Verify monitor startup, health output, and persistent log append across a
  reboot; record the observed results.
- Fix and retest any target failures. Hardware access is currently pending.

### [S3-2 — Complete reproducibility, documentation, and release evidence](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/8)

**Effort:** 5 h  
**Depends on:** S3-1  
**Status:** Blocked pending S3-1 target evidence

**Definition of Done**

- Document prerequisites, selected hardware, Buildroot release/configuration,
  image build, flashing, and target operation.
- Include test evidence for the completion criteria in the Project Overview.
- Verify a clean build using the documented steps and check in all required
  configuration and source files.
- Update issue statuses, actual effort, and the top-level schedule; resolve
  or explain every blocker.

**Progress:** The documented configuration built successfully from a fresh
output directory and generated the image with the monitor package. Build and
host-test evidence is documented. Pi-only evidence remains pending; enter
actual effort in the issue/board.

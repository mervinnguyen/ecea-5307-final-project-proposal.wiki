# Project Schedule

**Project:** Raspberry Pi 5B RTC Monitoring Appliance 
**Project board:** [RTC Monitoring Appliance (https://github.com/users/mervinnguyen/projects/3) 
**Owner:** Mervin Nguyen (individual project)  
**Effort target:** 36 hours total, 12 hours per sprint  
**Status:** Proposed; update issue status and actual effort on the GitHub
Projects board during implementation.

The issue IDs below are temporary labels. Create corresponding GitHub issues,
assign them to the project board, and replace the labels with issue links
before submission.

| Sprint | Planned effort | Issues | Sprint outcome |
|---|---:|---|---|
| 1 — Bootable foundation and RTC | 12 h | [S1-1](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/1), [S1-2](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/2), [S1-3](https://github.com/mervinnguyen/ecea-5307-final-project-proposal/issues/3) | Pi 5B boots a reproducible Buildroot image; selected RTC is detected and validated. |
| 2 — Monitor and persistent records | 12 h | S2-1, S2-2 | Packaged monitor reports health data and persists timestamped records. |
| 3 — Reliability, validation, and release | 12 h | S3-1, S3-2 | Reboot/offline behavior is tested; documentation and final evidence are complete. |

## Sprint 1 issue definitions

### S1-1 — Establish reproducible Pi 5B Buildroot image

**Effort:** 4 h  
**Depends on:** None  
**Status:** Not started

**Definition of Done**

- Record the chosen Buildroot release and verify it includes Raspberry Pi 5
  support.
- Configure and build a bootable image from a documented configuration.
- Boot the image on the Raspberry Pi 5B and capture the kernel and userspace
  version, boot result, and build command.
- Store the configuration and build/flash instructions in the project
  repository; do not commit generated image files unless repository policy
  requires them.

### S1-2 — Identify and enable the external RTC

**Effort:** 4 h  
**Depends on:** S1-1  
**Status:** Not started

**Definition of Done**

- Record the RTC manufacturer/model, electrical interface, and backup-power
  arrangement.
- Confirm the selected kernel driver and any required device-tree setting
  for that exact module.
- Enable the required kernel and Buildroot configuration and rebuild the
  image.
- On the target, show the RTC device is present and readable through the
  Linux RTC interface; document the commands and observed output.
- If the module is not supported by the selected kernel, document the
  blocker and a feasible supported-module or driver path before proceeding.

### S1-3 — Verify RTC time survives power-off

**Effort:** 4 h  
**Depends on:** S1-2  
**Status:** Not started

**Definition of Done**

- Set the RTC to a known time while the target is running.
- Disconnect main power for at least five minutes while retaining RTC backup
  power, then boot without network access.
- Show that system time is initialized from the RTC and is within two minutes
  of an independent reference at boot.
- Record the test setup, commands, results, and any required time-setting
  procedure in the project documentation.

## Sprint 2 issue definitions

### S2-1 — Implement and package the system-health monitor

**Effort:** 7 h  
**Depends on:** S1-1  
**Status:** Not started

**Definition of Done**

- Implement a C monitor that reports time, uptime, memory use, filesystem
  use, and network-link state when available.
- Add a Buildroot external-tree package so the application is built and
  installed reproducibly.
- Validate the output on the Pi 5B and document the source inputs and units
  reported.
- Missing optional network state must be reported clearly and must not stop
  the monitor.

### S2-2 — Add startup service and persistent health log

**Effort:** 5 h  
**Depends on:** S2-1, S1-3  
**Status:** Not started

**Definition of Done**

- Start the monitor automatically at boot using the project's init system.
- Append periodic, timestamped records to a documented persistent location
  on the SD card.
- Reboot the target and verify earlier records remain available and new
  records are appended.
- Document the log format, interval, storage location, and behavior if
  storage cannot be written.

## Sprint 3 issue definitions

### S3-1 — Validate cold-boot, offline, and recovery behavior

**Effort:** 7 h  
**Depends on:** S2-2  
**Status:** Not started

**Definition of Done**

- Run documented tests for a normal reboot, a cold boot without network, and
  a boot when the RTC is unavailable or unreadable.
- Confirm the monitor reports RTC or time problems explicitly and does not
  silently claim valid time.
- Confirm missing network connectivity does not prevent local monitoring and
  logging.
- Record test results and resolve project defects that prevent the Sprint 1
  and Sprint 2 completion criteria.

### S3-2 — Complete reproducibility and project documentation

**Effort:** 5 h  
**Depends on:** S3-1  
**Status:** Not started

**Definition of Done**

- Document prerequisites, selected hardware, Buildroot release/configuration,
  image build, flashing, and target operation.
- Include test evidence for the completion criteria in the Project Overview.
- Verify a clean build using the documented steps and check in all required
  configuration and source files.
- Update issue statuses, actual effort, and the top-level schedule; resolve
  or explain every blocker.

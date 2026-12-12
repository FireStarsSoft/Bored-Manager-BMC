# Changelog

Module versions are independent of the app's. The current module requires
Bored Manager **0.6.0** for its encrypted credential store and attention signal.

## Unreleased

Source changes since 2.0.0; not tagged. The version in `module.json` is still
2.0.0 and needs a patch bump before release.

- **Unread power is not 0 W.** A sweep where no controller reported a power
  draw no longer writes 0 W to the history; the point leaves `watts` out and
  the fleet `counts.watts` is null until a monitored machine reports one.
- **Power draw from unreachable machines.** A machine that times out or refuses
  its credentials no longer adds its last reading to the fleet watts, the
  history chart or its card chip.

## 2.0.0

- **Fleet health includes sensors.** Sweeps combine chassis power and IPMI
  threshold severity, worst first. Unread sensor rows are reported and counted
  separately. Management adds a fleet-wide **Attention** table; the Overview
  widget adds a health ring, fault-sorted wall and reduced-motion-aware urgency
  signal.
- **Encrypted credentials.** The primary instance migrates legacy passwords
  during activation, writing every secret before removing plaintext settings.
  A failed migration leaves the settings file unchanged, logs the error and
  is retried on a later activation.
  A lost or replaced `data/secret.key` requires entering affected passwords
  again.
- **DCMI power draw.** Supported controllers report watts on the sensor
  cadence, with fleet totals charted over twelve hours. Unsupported DCMI is
  remembered; cards and the Overview widget omit an unread draw instead of
  showing zero.
- **Critical-state notices.** Entering and leaving critical fleet health raises
  an in-app notice. This does not provide closed-app desktop alerts.
- **Serial-over-LAN.** A machine drawer can open a terminal using a private
  temporary password file on the management station; the password is absent
  from the terminal command and the file is removed when the session ends.
- **Incidents and trends.** State changes are recorded for six months.
  Trends show power states over one hour and sensor faults over six hours;
  the additional history keys preserve existing data.
- **Controller clocks and thresholds.** Clock skew is checked about hourly
  and shown without changing health colour. Drawer sensor reads include the
  nearest configured threshold and remaining margin.
- **Bulk power and parked machines.** Bulk actions use bounded concurrency,
  report failures and skip removed ids. Parking retains an entry and its
  credentials without sweeping or counting it in health totals. The module
  keeps at most 64 machines.
- **Editable behaviour.** Module settings exposes sweep concurrency, sensor
  cadence, event-log entry limit and default identify duration.
- **Explicit failures.** IPMI errors distinguish unreachable, timeout, DNS,
  authentication, refused and other failures. **Breaking internal RPC change:**
  `sensorRows` and `selRows` now return `{ rows, problem }` rather than
  hiding failed reads as empty arrays; matching page specs ship together.
- **Readiness and page layout.** Connecting, checking, blocked, attention and
  ready states gate both pages. Management groups Fleet, Attention, Trends and
  Bulk power; settings groups Machines, Behaviour and Readiness. Hiding notes
  does not hide state warnings.
- **Structured readings.** Sensor numbers and units support sorting;
  implausible readings keep raw text without a misleading numeric value.
  Duplicate sensor names are disambiguated. Last-test timestamps render in the
  viewer's locale.
- **Compatibility and structure.** Legacy settings keep their machines
  and history; every legacy machine starts enabled and every rule starts at
  its default. Code is grouped into
  runtime, store, IPMI, sweep and machines layers. The unused host-data
  storage grant is removed.

## Earlier releases

Notes for 1.0.9 and earlier are in [this file as tagged `v2.0.0`](https://github.com/FireStarsSoft/Bored-Manager-BMC/blob/v2.0.0/bmc/CHANGELOG.md). Release archives are on [GitHub Releases](https://github.com/FireStarsSoft/Bored-Manager-BMC/releases).
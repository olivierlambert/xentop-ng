# Changelog

Notable changes to xentop-ng. Versions follow [Semantic Versioning](https://semver.org/);
release binaries are on the [releases page](https://github.com/olivierlambert/xentop-ng/releases).

## [0.5.1] - 2026-12-20

XCP-ng 9.0: steal time and the disk-to-SR mapping now work on Xen 4.21
(checked on an 8.99 pre-release host with the stock libxenstat).

### Fixed

- Steal time was missing on XCP-ng 9.0: the per-domain fallback only
  recognised the Xen 4.17 number of XenServer's runstate domctl (98), which
  is 1099 on Xen 4.21.
- Disks had no SR on XCP-ng 9.0, and the SR view grouped them under an
  `nbd:unix:...` path next to an empty "Local storage": 9.0 has no blktap
  block device, and a disk's backend `params` is tapdisk's NBD socket
  (`nbd:unix:/run/blktap-control/nbd/<sr>/<vdi>:exportname=<vdi>`), which
  is now understood.

### Changed

- The XCP-ng 8.3 bundle's `install.sh` refuses to run on a host without
  `libxenctrl.so.4.17` (such as XCP-ng 9.0), where its patched libxenstat
  could not be loaded and `xtop` would silently use the system one. On
  XCP-ng 9.0 use the generic x86_64 binary.
- Updated serde to 1.0.230 and serde_json to 1.0.157 (the locked serde
  1.0.229 was yanked; RUSTSEC-2026-0659 in serde_json, which xentop-ng's
  own JSON handling did not trigger).

## [0.5.0] - 2026-10-02

Numbers you can trust: xentop-ng no longer shows a spike, a zero or a
complete-looking total when it didn't actually measure one.

### Changed

- `--batch` JSON: `host.pcpu_busy` entries can be `null` (a core without
  a baseline yet), and a source in `"sources"` can be `partial`. New
  fields say how complete each figure is: `disk_samples` (host, domain,
  SR) and `host.pcpu_samples` count devices with a valid interval
  (`available` of `total`, plus `pending` new disks);
  `sources.vbd_latency_coverage` and `sources.steal_coverage` do the same
  for latency and steal. VBDs gain `stats_valid`, `warming_up` and
  `collection_error`; domains gain `baseline_reset`. See
  [Batch mode](https://github.com/olivierlambert/xentop-ng/blob/v0.5.0/README.md#batch-mode).
- Totals missing some disks or pCPUs are marked `*` and raise the header's
  ◐ marker; with none they show `-`. History graphs show a dotted gap for
  a missing sample instead of drawing it as idle, and keep the sum of the
  disks that were measured.
- Steal time available for only some domains now raises the ◐ marker
  (missing steal still doesn't: that depends on the hypervisor).

### Fixed

- A hung hypervisor or xenstore call froze the whole interface. Sampling
  now runs on its own thread: keys keep working, the header shows how
  stale the data is, and `q` quits at once.
- When xentop-ng can't start (no Xen, missing library), it prints why and
  exits before taking over the terminal.
- A rebooted VM, or another VM reusing its domain ID, could inherit the
  old one's history, or show a CPU or disk spike computed across the two.
  VMs are now recognised by their xenstore UUID (no xapi needed), so a
  rename keeps the history and a different VM starts afresh.
- Disk rates spanning a failed read, a counter reset or a swapped VDI
  could show huge or bogus values; that interval is now skipped. A disk
  read failure shows as `read!` in the details instead of being added to
  the disk's I/O error count.
- Booting a VM no longer flags its disks as failing for the ~15 s before
  the guest's PV driver connects; they wait for a baseline like a new disk.
- A pCPU going offline or online could wipe or mix up the cores' history
  graphs, and showed a newly online core at 100%.
- An unreadable `/proc/net/dev` was reported as "no VIFs" instead of
  missing data.

### Security

- New libxenstat patch [0005](https://github.com/olivierlambert/xentop-ng/blob/v0.5.0/libxenstat/README.md#0005-safe-tapdisk-stats-reads):
  libxenstat reads tapdisk's stats from world-writable `/dev/shm` with a
  plain `fopen()`, so a symlink, FIFO or crafted file there could hang or
  mislead a root monitor. The patch only accepts root-owned, non-writable,
  regular files with a valid record. xentop-ng's own fallback already did;
  this protects libxenstat itself, so apply it if you replace libxenstat.

## [0.4.1] - 2026-10-02

### Fixed

- The SR view (`v`) lists the SRs plugged into the host even when no VM
  uses them, instead of "no storage mapping (xenstore)" on a host with no
  running VM ([#6](https://github.com/olivierlambert/xentop-ng/issues/6)).
  They come from xapi; DVD drives, removable media and ISO libraries are
  left out. Without xapi, an empty view now says no VM disk is active,
  and "no storage mapping" only shows when disks can't be mapped.

### Security

- `--lib PATH` as root loaded the path as given after checking the file it
  resolved to. If the path went through a symlink in a directory its owner
  controls, the symlink could be swapped in between and another library
  loaded as root (relevant when xentop-ng is granted through sudo). It now
  loads the file it checked.

### Internal

- Code reorganised with no change in behavior: the UI is split into one
  file per panel, the Xen libraries are loaded in one place, and reading
  libxenstat is separate from filling its gaps (now unit-tested).

## [0.4.0] - 2026-10-02

### Added

- Downloads for arm64 (`aarch64-linux-gnu`, glibc 2.17 or newer) and
  RISC-V (`riscv64-linux-gnu`, glibc 2.27 or newer) dom0s. They are
  cross-built, and each release runs the test suite and the demo under
  qemu-user; they haven't been tried on a real Arm or RISC-V Xen host yet:
  reports are welcome, see [Architectures](https://github.com/olivierlambert/xentop-ng/blob/v0.4.0/README.md#architectures).

## [0.3.2] - 2026-10-02

### Fixed

- Domain names are no longer cut while there is room to show them:
  - the mem box cut them at 12 characters; names now get as much room as
    the longest one needs, up to half the row, so a wide mem box (cpu box
    hidden with `1`) shows them in full;
  - the same in the cpu box's "top domains" list (stock libxenstat),
    which cut them at 9;
  - the domain table's NAME column grew by at most 12 columns; it now
    grows to the longest name, leaving the CPU history at least half of
    the spare width. Long names never push other columns out;
  - SR names in the SR view (`v`) use the width left over past 20
    columns;
  - these widths grow at once but shrink only after 30 s, so short-lived
    VMs (CI jobs, backups) don't shift the columns as they come and go.

## [0.3.1] - 2026-10-01

### Changed

- Screenshots of the 0.3.0 features in the README (SR view, domain
  details), and a refreshed tour GIF.
- Release notes on GitHub now include the release's CHANGELOG entry.

## [0.3.0] - 2026-10-01

Screenshots: [SR view](https://github.com/olivierlambert/xentop-ng/blob/v0.3.1/docs/sr-view.png) and
[domain details](https://github.com/olivierlambert/xentop-ng/blob/v0.3.1/docs/detail.png).

### Added

- **Names from xapi** on XCP-ng/XenServer hosts: SR and VDI name-labels, the
  exact SR type (`lvmoiscsi` rather than `lvm`) and the network behind each
  VIF, in the SR view, the domain details and `--batch` (`sr_name`,
  `vdi_name`, `network`; `sources.xapi`). xentop-ng uses xapi's local socket
  and makes only read-only calls, from a background thread, so xapi never
  holds up the display. On plain Xen, where there is no xapi, nothing
  changes. `--no-xapi` turns it off. The `i` panel shows the xapi state.
- **SR view trend column:** an IOPS sparkline per SR and per busy disk, each
  bar coloured by the latency at that moment.

### Changed

- **SR view rows stay put:** SRs and busiest disks are ranked by IOPS
  averaged over about 10 s and only swap places on a clear change (20%
  and at least 2 IOPS), instead of re-sorting on every sample.

## [0.2.2] - 2026-10-01

### Changed

- Disks are named as the guest sees them with PV drivers (`xvda`…), not by
  their emulated IDE number (`hda`…). `--batch` keeps the raw number in
  `dev`.

## [0.2.1] - 2026-10-01

### Fixed

- The SR view (`v`) is reachable on short terminals with domain details
  open, and listed in the footer hints.

## [0.2.0] - 2026-10-01

### Added

- Steal time: STEAL column, per-vCPU steal (with the hypervisor patch), and
  a per-domain fallback on XCP-ng/XenServer hypervisors.
- Storage awareness: VBD → SR/VDI (or backing path), VM UUIDs and balloon
  targets from xenstore, and the per-SR view (`v`).
- xentop drop-in mode (`--xentop`, or run as `xentop`), including
  `xentop -b` output.
- Preferences file, column chooser (`o`), sort by any column, memory history
  in the domain details.
- Accessibility: `NO_COLOR`, `--colors mono`, a colorblind theme.

## [0.1.2] - 2026-10-01

### Added

- Key `5` / `--domains-only` shows just the domain list.

### Fixed

- The latency graph fills the disk box's side panel.

## [0.1.1] - 2026-10-01

First public release: same as 0.1.0, with build provenance attestations.

## [0.1.0] - 2026-10-01

Initial release: a btop-style Xen monitor with fallbacks for what stock
libxenstat lacks, security hardening, CI and signed release builds.

[0.5.1]: https://github.com/olivierlambert/xentop-ng/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/olivierlambert/xentop-ng/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/olivierlambert/xentop-ng/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/olivierlambert/xentop-ng/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/olivierlambert/xentop-ng/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/olivierlambert/xentop-ng/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/olivierlambert/xentop-ng/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/olivierlambert/xentop-ng/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/olivierlambert/xentop-ng/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/olivierlambert/xentop-ng/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/olivierlambert/xentop-ng/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/olivierlambert/xentop-ng/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/olivierlambert/xentop-ng/releases/tag/v0.1.0

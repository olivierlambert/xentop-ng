# xentop-ng

[![CI](https://github.com/olivierlambert/xentop-ng/actions/workflows/ci.yml/badge.svg)](https://github.com/olivierlambert/xentop-ng/actions/workflows/ci.yml)

A modern, btop-inspired resource monitor for the Xen hypervisor.

![xentop-ng tour: live graphs, domain details, themes, domains-only view](docs/xentop-ng.gif)

<sub>Simulated 128-pCPU, 1 TiB host (`--demo-cpus 128 --demo-mem 1T`).
[Full-size screenshot](docs/xentop-ng.png).</sub>

`xentop` shows cumulative counters in a fixed ncurses table. xentop-ng shows
what is happening **now**: rates per interval, history graphs, per-pCPU load,
and disk latency. Point it at a domain and it breaks usage down per vCPU,
per disk and per network interface.

> **Status: demonstrator.** It runs on real XCP-ng 8.3 hosts, and on XCP-ng
> 9.0 as of its 8.99 pre-release. The interface
> and the libxenstat additions may still change before anything goes
> upstream.

## Features

- **CPU**: host load history. Per-pCPU mini graphs, switching to a heatmap
  on large hosts (128, 256, 1024+ pCPUs) with the hottest cores called out.
- **Memory**: host usage, plus the biggest domains.
- **Network and disk**: throughput graphs for traffic to/from VMs and for
  reads/writes, with IOPS and peaks.
- **Disk latency**: read/write service time from tapdisk3, with history.
- **Numbers you can trust**: a VM reboot, a disk swap or a counter reset
  starts that figure afresh instead of producing a bogus spike. Totals
  missing some devices are marked `*`, unknown values show `-`, and gaps in
  history are dotted rather than drawn as idle
  ([details](#when-vms-and-disks-change)).
- **Stays responsive**: sampling runs on its own thread, so a hung
  hypervisor or xenstore call never freezes the keyboard; the header says
  how stale the data is.
- **Steal time**: how long vCPUs were ready to run but waited for a pCPU,
  the most direct sign of an overcommitted host. Per domain on stock XCP-ng;
  per vCPU [with a hypervisor patch](#steal-time-needs-a-hypervisor-patch).
- **Domain list**: filterable, with CPU meter, CPU history, steal, memory,
  network, disk throughput, IOPS and latency. Sort by any column (click its
  title, or `s`). Pick and reorder columns with `o`; when the terminal is
  too narrow, the least important ones step aside and the title says how
  many.
- **Domain details** (`⏎`): per-vCPU load and steal, memory history,
  per-disk IOPS/throughput/latency, per-vif traffic, packets and errors. On
  XCP-ng: the VM UUID, each disk's SR and VDI (by name, through xapi), the
  network behind each VIF, and the balloon target when it differs from
  current memory.
- **Storage repositories** (`v`): the disk box switches to per-SR totals
  (IOPS, throughput, read/write latency, the VM doing most of the I/O; SRs
  by name and exact type on XCP-ng) and the busiest disks. It answers
  "which SR is slow, and who is hammering it?".
  Rows are ranked by IOPS averaged over about 10 s, and only swap places
  on a clear change, so they stay put long enough to read. An IOPS trend
  per row shows the last samples (one bar each, as many as fit), each bar
  coloured by its latency.
  On other Xen hosts, disks are grouped by the directory or volume group
  that holds them.
- **Themes**: `btop`, `xcp-ng`, `dracula`, `gruvbox`, and `colorblind`.
  `NO_COLOR` is honoured (see [Accessibility](#accessibility)).
- **Remembers your setup**: theme, boxes, sort, columns and refresh rate
  are kept in a [config file](#configuration).
- **Domains only**: `5` (or `--domains-only`) hides every other box; `5`
  again brings them back.
- **Mouse**: click to select or to sort by a column, double-click for
  details, wheel to scroll.
- **Batch mode**: one JSON object per interval, for scripts and benchmarks.
- **Drop-in for `xentop`**: same command line, same `xentop -b` text output,
  [so existing scripts keep working](#drop-in-replacement-for-xentop).
- **Demo mode**: a simulated host of any size, no Xen needed.

![Per-SR view: SR names and types, IOPS trend coloured by latency, busiest disks](docs/sr-view.png)

![Domain details, xcp-ng theme: disks with their SR and VDI names, VIF networks](docs/detail.png)

## Try it: demo mode

No hypervisor needed:

```sh
cargo run --release -- --demo
```

The simulated host has a realistic fleet: web frontends, Postgres
primaries/replicas, Kubernetes workers, a domain controller, a backup proxy.
CI jobs come and go. Graphs start with ten minutes of history already filled
in. The fleet scales with the host you ask for:

| Option | Meaning | Default |
|---|---|---|
| `--demo-cpus N` | physical CPUs | 16 |
| `--demo-mem SIZE` | RAM (`512G`, `1T`, `1.5T`…) | 128G |
| `--demo-load PCT` | average host CPU load to aim for | 55 |
| `--demo-mem-use PCT` | share of RAM assigned to VMs | 80 |
| `--demo-stock` | behave like a stock libxenstat with no fallbacks | off |

Any `--demo-*` option implies `--demo`.

- **VM counts** follow the pCPU count.
- **VM sizes** follow the RAM.
- **Load** is calibrated at startup so the host averages the requested
  figure.
- **Big hosts** get extra workloads: ML training VMs from 64 pCPUs, and a
  256 GiB database VM per TiB of RAM from 512 GiB up.

```sh
xentop-ng --demo-cpus 128 --demo-mem 1T                  # the tour above
xentop-ng --demo-cpus 256 --demo-mem 2T --demo-load 85   # a busy large host
xentop-ng --demo-cpus 4 --demo-mem 16G                   # a small lab box
xentop-ng --demo-cpus 1024 --demo-mem 8T                 # stress the heatmap
```

## Install

Download from [Releases](https://github.com/olivierlambert/xentop-ng/releases):

- **XCP-ng 8.3:** `xentop-ng-<version>-xcp-ng-8.3.tar.gz`
  ```sh
  grep xcp-ng-8.3 SHA256SUMS | sha256sum -c -   # optional
  tar xzf xentop-ng-*-xcp-ng-8.3.tar.gz && cd xentop-ng-*-xcp-ng-8.3
  ./install.sh                                  # as root; installs to /opt/xentop-ng only
  /opt/xentop-ng/bin/xtop
  ```
  The bundle includes our patched libxenstat. Only the `xtop` launcher uses
  it; the system `xentop` and libxenstat stay untouched.
- **XCP-ng 9.0:** use the generic x86_64 binary below, not the 8.3 bundle.
  It runs on the stock libxenstat 4.21 with the fallbacks described in
  [Stock libxenstat](#stock-libxenstat-fallbacks-and-our-patches). There is
  no patched libxenstat bundle for 9.0 yet: the 8.3 one is built for Xen
  4.17, its library cannot be used on 9.0 and its installer refuses to run
  there.
- **Any other x86_64 Linux dom0** (glibc 2.17 or newer):
  `xentop-ng-<version>-x86_64-linux-gnu.tar.gz` contains the binary. It uses
  the system libxenstat, with built-in fallbacks for the gaps (below).
- **Arm64 and RISC-V dom0s:** `xentop-ng-<version>-aarch64-linux-gnu.tar.gz`
  (glibc 2.17 or newer) and `xentop-ng-<version>-riscv64-linux-gnu.tar.gz`
  (glibc 2.27 or newer), the binary alone like the x86_64 one. Not tried on
  real hardware yet, see [Architectures](#architectures); feedback welcome.

Release archives come with `SHA256SUMS` and GitHub build provenance
attestations (`gh attestation verify <file> --repo olivierlambert/xentop-ng`).

## Running on a Xen host

xentop-ng runs in dom0 as root, like `xentop`. It loads **libxenstat at
runtime** rather than linking it, so one binary works with any Xen release.

It prefers a library found through `LD_LIBRARY_PATH`, so a patched copy can
sit next to the system one without replacing it. The copy has to be built
for the host's Xen release: the newest `libxenstat.so.4.<minor>` found wins,
so a 4.17 copy is ignored on a Xen 4.21 host. `--lib PATH` forces a
specific library. When running as root, that file and every directory above
it must be root-owned and not group/world-writable.

### Stock libxenstat, fallbacks, and our patches

Until [our libxenstat patches](libxenstat/) are upstream, xentop-ng collects
whatever the loaded libxenstat lacks by itself:

| Data | stock libxenstat | xentop-ng fallback | with our patches |
|---|---|---|---|
| Domains, vCPUs, memory, disk and network throughput/IOPS | ✓ | | ✓ |
| Per-pCPU load and heatmap | – | ✓ via libxenctrl `xc_getcpuinfo()` | ✓ |
| Disk latency (tapdisk3 VBDs) | – | ✓ reads tapdisk3's stats in `/dev/shm` | ✓ |
| Network on Open vSwitch hosts (XCP-ng default) | ✗ every VIF lost ([bug](libxenstat/README.md#0002-vifs-missing-on-open-vswitch-hosts)) | ✓ from `/proc/net/dev` | ✓ |
| VM UUID, balloon target, disk → SR/VDI (or backing path) | – | ✓ from xenstore | ✓ from xenstore |
| Steal time | – | ◐ per domain only, XCP-ng/XenServer hypervisors (their `xc_get_runstate_info_ext()`) | ✓ per vCPU, **with the hypervisor patch too** (below) |

Storage mapping never comes from libxenstat. xentop-ng reads it from
xenstore through `libxenstore.so` (also loaded at runtime): each domain's
`vm` and `memory/target` nodes, and each disk's backend `params`:
`/dev/sm/backend/<sr>/<vdi>` on XCP-ng 8.3,
`nbd:unix:/run/blktap-control/nbd/<sr>/<vdi>:exportname=<vdi>` on XCP-ng 9.0
(which has no blktap block device any more). The SR type (ext, nfs, lvm...)
comes from where `/dev/sm/phy/<sr>/<vdi>` points and `/proc/mounts`.

Names live in xapi only. On an XCP-ng/XenServer host (xapi's socket
`/var/lib/xcp/xapi` exists), xentop-ng asks it for SR and VDI name-labels,
the exact SR type (`lvmoiscsi` rather than `lvm`) and the network each VIF
is on. These show in the SR view, the domain details and `--batch`
(`sr_name`, `vdi_name`, `network`). This uses read-only calls over the
local socket, from a background thread, so a slow or restarting xapi never
holds up the display. Names are re-read every few minutes to pick up
renames. On plain Xen there is no xapi and nothing changes: UUIDs (the
first block in tables, in full in the details) or backing paths.
`--no-xapi` turns it off.

When per-pCPU load, disk latency or VIFs come from a fallback or are
missing, the header shows a discreet **◐** marker. Missing storage mapping
and partial measurement coverage also mark degraded data. Xenstore mapping
is not a fallback warning, and missing steal time is normal on unsupported
hypervisors; partial steal coverage does warn. Press **`i`** for the data sources
panel, which says where each metric comes from. `--batch` output includes the same
information under `"sources"`.

Disks are named the way the guest sees them with PV drivers: HVM disks
carry emulated IDE numbers for the BIOS (768, 832, 5632, 5696, i.e.
`hda`…`hdd` on the Xen side), which Linux and Windows PV drivers present as
`xvda`…`xvdd`, so that's what xentop-ng shows. `--batch` keeps the raw Xen
device number in `dev`, for matching against xenstore or `tap-ctl list`.

Missing values show as `-`, never a made-up number. blkback and qdisk disks
have no latency counters at all. Without per-pCPU data, host CPU is
estimated from domain CPU time and labelled `est.`.

#### Steal time needs a hypervisor patch

Xen keeps per-vCPU runstate times (running, runnable, blocked, offline),
but only a guest can read its own. Patch
[0003](libxenstat/README.md#0003-and-0004-steal-time)
adds a domctl so dom0 can read them for any domain, and 0004 exposes them in
libxenstat. Unlike the other patches, 0003 changes the **hypervisor**: the
host has to run a rebuilt Xen (and so be rebooted). A patched libxenstat
alone is harmless on a stock hypervisor; steal time then shows `-`, or the
per-domain figure on XCP-ng.

- **Per vCPU and per domain**: share of the interval each vCPU spent
  runnable but not running, averaged over the domain's online vCPUs. That
  is what `st` shows in a Linux guest's `top`.
- **Host** (top line of the cpu box): the same figure, averaged over every
  vCPU that reports it.

The data sources panel (`i`) and `--batch` (`"sources"`) say where the
figure comes from. Missing steal time doesn't raise the header's ◐ marker,
since it depends on the hypervisor rather than on libxenstat; steal
available for only some domains does.

### Building for XCP-ng 8.3 yourself

The scripts in [`build/`](build/) do everything inside the
`ghcr.io/xcp-ng/xcp-ng-build-env:8.3` container, pinned by digest, so the
output runs on the host's glibc 2.17. Every input is pinned: the Xen tag
(checked against its commit), the XCP-ng patch queue commit, the Rust
toolchain (`rust-toolchain.toml`) and rustup-init (by checksum).

```sh
build/build-libxenstat.sh     # patched libxenstat.so.4.17 (XCP-ng 4.17.6 + our patches)
build/build-xentop-ng.sh      # xentop-ng binary
build/build-cross.sh          # arm64 and riscv64 binaries, tested under qemu-user
build/deploy.sh HOST          # installs to /opt/xentop-ng on HOST over ssh, nothing else touched
dist/package.sh vX.Y.Z        # release archives in build/out/release/
```

These build and install user space only. The hypervisor half of steal time
(patch 0003) goes into XCP-ng's Xen RPM build instead; see
[libxenstat/README.md](libxenstat/README.md#0003-and-0004-steal-time).

### Architectures

| Architecture | Download | glibc | Status |
|---|---|---|---|
| x86_64 | `x86_64-linux-gnu`, `xcp-ng-8.3` | 2.17+ | Tested on Xen hosts: XCP-ng 8.3 (both downloads); XCP-ng 9.0 pre-release (8.99), `x86_64-linux-gnu` only, with the stock libxenstat |
| arm64 (aarch64) | `aarch64-linux-gnu` | 2.17+ | Built and tested under qemu-user only |
| RISC-V (riscv64) | `riscv64-linux-gnu` | 2.27+ | Built and tested under qemu-user only |

Upstream `xentop` runs on Arm64 Xen, so xentop-ng aims to as well. The
arm64 and riscv64 binaries are cross-built (`build/build-cross.sh`), and
every release runs the full test suite and the demo on them under
qemu-user. None has run on a real Arm or RISC-V Xen host yet. RISC-V is
ahead of need: Xen's RISC-V port doesn't run a dom0 with the tools yet.

Nothing in xentop-ng depends on the architecture except the XCP-ng steal
time fallback, and XCP-ng is x86_64 only. Our steal time patches for
upstream Xen ([0003, 0004](libxenstat/README.md#0003-and-0004-steal-time))
are architecture-neutral.

**Running it on Arm or RISC-V?** Please
[open an issue](https://github.com/olivierlambert/xentop-ng/issues), even
if everything works: your Xen version and distribution, what looks right or
wrong, and the `"sources"` part of `xentop-ng --batch -n 1`.

### Security notes

- xentop-ng only **reads** statistics. It doesn't start, stop or change
  domains.
- **VM names** can be set by toolstack users who are less privileged than
  dom0 root. They are sanitised: control characters, bidi overrides and
  invisible characters are replaced. Wide characters are laid out by display
  width, and the side lists show domain IDs, so a VM named "Domain-0" can't
  pass for the real one.
- **Fallback files:** stats files in world-writable `/dev/shm` are only
  trusted if they and their directory are root-owned, opened without
  following symlinks, and belong to a live tapdisk. Stock libxenstat reads
  the same files with a plain `fopen()`; [patch 0005](libxenstat/README.md#0005-safe-tapdisk-stats-reads)
  gives it the same checks, so apply it if you replace libxenstat.
- **xapi names** (SRs, VDIs, networks) are bounded and sanitised like
  VM names. Only read-only API calls are made.
- **xenstore values** (backing paths, VM paths) are length-bounded and
  sanitised like names. UUIDs are validated before they are used to build
  any path, so a crafted value can't point xentop-ng elsewhere.
- **Config file as root:** only read or written if root owns it (and its
  directory) and nobody else can write to it; symlinks aren't followed.
  This matters if `sudo` keeps another user's `$HOME`.
- **sudo:** don't grant xentop-ng to other users through `sudo`. If you do
  anyway, `--lib` only accepts root-owned files in root-owned directories.

Please report vulnerabilities privately; see [SECURITY.md](SECURITY.md).

### When VMs and disks change

Rates are the difference between two samples, so xentop-ng first checks
that both samples measure the same thing:

- **VMs** are recognised by their UUID, read from xenstore (xapi isn't
  needed). A renamed VM keeps its history. A rebooted VM gets a new domain
  ID and starts afresh, and so does a domain ID that Xen reuses for another
  VM, or a VM whose CPU counter goes backwards. A brief xenstore read
  failure keeps the last known UUID. With no UUID at all, the domain ID and
  name are used.
- **Disks** start afresh when their backing changes (another VDI in the
  same slot), their counters go backwards, or a read fails. A new or
  hot-plugged disk shows `-` until it has two samples. While a booting
  guest's PV driver hasn't connected yet, its disks are waiting, not
  failing, so a VM boot doesn't raise the ◐ marker.
- **Physical CPUs** are tracked by ID, so CPU hotplug can't hand one core's
  history to another. A core that comes online shows `-` until it has a
  baseline.
- **Partial data:** when only some disks or pCPUs have a valid interval,
  totals add up the valid ones and are marked `*`, and the header shows ◐;
  when none do, they show `-`. Graphs leave a dotted gap for missing
  samples instead of drawing them as zero. A disk that can't be read shows
  `read!` in the domain details, apart from the I/O errors the disk itself
  reports.

One case can't be detected: a VM that restarts entirely between two
samples and comes back with the same domain ID, name and UUID, and counters
higher than before.

Sampling runs on its own thread, including loading the Xen libraries, and
only one sample is in flight at a time. If a hypervisor or xenstore call
hangs, the keyboard still works, the header shows ` stale Ns`, and `q`
quits without waiting. If xentop-ng can't start (no Xen, missing library),
it prints why and exits before taking over the terminal. Batch modes sample
in line, as before.

## Keys

`?` shows all of them, grouped like this.

| Key | Action |
|---|---|
| **Navigate** | |
| `↑` `↓` / `j` `k`, wheel | select domain |
| `PgUp` `PgDn`, `g` `G` | page / first / last |
| `⏎`, `space`, double-click | domain details |
| `esc` | close details / clear filter |
| **Sort and filter** | |
| `s` `S` / `←` `→` | next / previous sort column (among those on screen) |
| click a column title | sort by it; click again to reverse |
| `c` `m` `n` `d` `l` | sort by cpu, memory, network, disk, latency |
| `r` | reverse sort |
| `0` | pin Domain-0 on top |
| `/` or `f` | filter by name, id or VM UUID prefix |
| **View** | |
| `1` `2` `3` `4` | toggle cpu / mem / net / disk boxes |
| `5` | domains only; press again to bring the boxes back (`--domains-only` starts that way) |
| `v` | disk box: throughput graphs or per-SR totals and busiest disks |
| `o` | column chooser: `space` show/hide, `J` `K` (or `⇧↑` `⇧↓`) move, `d` defaults; mouse works too |
| `t` `T` | next / previous theme |
| `i` | data sources: what libxenstat provides, what comes from fallbacks |
| **Sampling and settings** | |
| `+` `-` | slower / faster refresh |
| `p` | pause |
| `W` | save settings now (they are also saved on quit, see below) |
| `?`, `h`, `F1` | help (`↑` `↓` scroll it on small terminals) |
| `q`, `ctrl-c` | quit |

The bottom line of the domain list shows the most useful of these, as many
as fit, and always `? help`. Short messages (theme changed, settings saved,
a problem with the config file) appear for a few seconds in the top right.

## Configuration

Preferences live in `$XDG_CONFIG_HOME/xentop-ng/config.toml`, which is
usually `~/.config/xentop-ng/config.toml` (`/root/.config/...` in dom0).

- **Saved on quit**, but only what you changed in the UI. Command-line
  flags such as `--theme` apply to that run only. `W` saves everything as
  it is right now, flags included.
- **Loaded at start**, then command-line flags override it.
- **Forgiving**: a missing file means defaults; a bad value falls back to
  its default with a warning in the header; unknown keys are ignored; a
  malformed file never stops xentop-ng from starting. Delete the file to
  reset everything.
- Written atomically (temporary file, then rename), mode `0600`.
- `--config PATH` uses another file; `--no-config` neither reads nor
  writes one. Batch mode ignores the file.

```toml
theme = "colorblind"         # btop, xcp-ng, dracula, gruvbox, colorblind
colors = "auto"              # auto, truecolor, 256, mono
interval = 2.0               # seconds
boxes = ["cpu", "disk"]      # cpu, mem, net, disk; [] = domains only
sort = "iops"                # a column id, or net / disk (totals)
reverse = false
dom0_first = true
# Display order; columns that aren't listed keep their default place.
columns = ["id", "name", "state", "cpu", "cpu_hist", "mem", "iops", "lat",
           "disk_rd", "disk_wr", "net_rx", "net_tx", "vcpu"]
hidden_columns = ["vcpu"]
```

Column ids: `id`, `name`, `state`, `vcpu`, `cpu`, `cpu_hist`, `steal`,
`mem`, `net_rx`, `net_tx`, `disk_rd`, `disk_wr`, `iops`, `lat`. `id` and
`name` are always shown. For `sort`, `net` and `disk` mean the totals.

## Accessibility

- **`NO_COLOR`** (any non-empty value, see [no-color.org](https://no-color.org))
  or `--colors mono`: no colours at all. Meters keep their shape (`■■■···`),
  the pCPU heatmap uses shades (`·░▒▓█`), the selected row and badges are
  in reverse video, secondary text is dim. An explicit `--colors` or a
  `colors` setting in the config file wins over `NO_COLOR`.
- **`colorblind` theme**: blue → yellow → orange ramps (Okabe-Ito colours)
  instead of green → red.
- **Not colour alone**: domain state has a symbol (`●` running, `○` idle,
  `‖` paused, `✖` crashed), and latency of 5 ms or more is flagged with `!`
  in the list and the domain details.

## Other options

- `-d SECS`: refresh interval (default 1 s).
- `--theme NAME`: start with a given theme.
- `--colors 256`: for terminals without 24-bit colour; the default on the
  Linux console. `--colors mono`: no colour (as with `NO_COLOR`).
- `--domains-only`: start with only the domain list.
- `--config PATH`, `--no-config`: see [Configuration](#configuration).
- `--no-xapi`: on XCP-ng/XenServer, don't ask xapi for SR, disk and
  network names; show UUIDs only, as on plain Xen.
- `--lib PATH`: a specific libxenstat (see [Running on a Xen host](#running-on-a-xen-host)).
- `--xentop ARGS...`: xentop's command line (see [below](#drop-in-replacement-for-xentop)).
- `xentop-ng --help` lists everything.

## Batch mode

```sh
xentop-ng --batch -d 1 -n 60 > run.jsonl
```

Each line is a JSON object with host and per-domain rates: CPU %, per-vCPU
%, steal % (host, domain, per vCPU), network B/s and pps, disk B/s, IOPS and
latency, per VBD and per VIF. This is handy next to a benchmark run.
`"sources"` says where each class of data came from (see the data sources
panel). Domains carry `vm_uuid` and `mem_target`
(bytes), VBDs `sr`, `vdi`, `sr_kind` and `path`, and `srs` holds the per-SR
totals (full UUIDs, latency, top VM by IOPS). Unknown values are `null`.

Some fields say how complete each figure is
(see [When VMs and disks change](#when-vms-and-disks-change)):

- `sources`: each class of data is `lib`, `fallback`, `partial`, `missing`
  or `not_applicable`; `vbd_latency_coverage` and `steal_coverage` count
  the disks and domains that report it.
- `disk_samples` (host, domain, SR) and `host.pcpu_samples`: `available`
  devices with a valid interval out of `total`; `pending` counts new disks
  and disks still connecting, which aren't expected to have one yet.
- Per VBD, `stats_valid`, `warming_up` and `collection_error` say why a
  rate is missing; per domain, `baseline_reset` marks a fresh start.
- `host.pcpu_busy` entries are `null` for a core without a baseline.

For xentop's text format instead, see
[Drop-in replacement for xentop](#drop-in-replacement-for-xentop).

## Drop-in replacement for xentop

xentop-ng also speaks `xentop`'s command line. Scripts that parse
`xentop -b` get the same text, in the same format:

```sh
xentop-ng --xentop -b -i 2 -d 1          # explicit; xentop's options follow --xentop
/opt/xentop-ng/bin/xtop --xentop -b -i 1 # same, through the XCP-ng launcher
```

It also switches to xentop mode, busybox style, when it is started under
the name `xentop`, either directly or through the `xtop` launcher. To make
plain `xentop` run xentop-ng, put a link **earlier in `PATH`** than the
system binary. Never overwrite `/usr/sbin/xentop`.

```sh
ln -s /opt/xentop-ng/bin/xtop /usr/local/sbin/xentop   # or: ./install.sh --xentop-shim
hash -r                                                # forget the cached path
rm /usr/local/sbin/xentop                              # undo
```

On XCP-ng, root's login shells search `/usr/local/sbin` before `/usr/sbin`.
Cron jobs and services usually have a shorter `PATH`, so they keep running
the system xentop.

| xentop option | `-b` (batch) | interactive |
|---|---|---|
| `-b`, `--batch` | xentop's text output | |
| `-d`, `--delay=SECONDS` | seconds between samples (default 3) | refresh interval |
| `-i`, `--iterations=N` | stop after N samples | ignored |
| `-n`, `--networks` | `Net<n> RX: … TX: …` lines | ignored (details view) |
| `-x`, `--vbds` | `VBD <type> <dev> …` lines | ignored (details view) |
| `-v`, `--vcpus` | `VCPUs(sec): …` lines | ignored (details view) |
| `-r`, `--repeat-header` | header before each domain | ignored |
| `-f`, `--full-name` | untruncated NAME column | ignored |
| `-z`, `--dom0-first` | Domain-0 first, rest sorted by name | pins Domain-0 |
| `-p`, `--pcpus` | physical CPU usage table | ignored (always shown) |
| `-h`, `-V` | xentop's help and version text | |

Options are parsed the way xentop parses them: clustered short options
(`-bi2`), `--long=value`, unambiguous prefixes (`--vb`), `atoi()` numbers
(`-d 0.5` means 0), stray arguments ignored. Errors print the usage and exit
0, as xentop does. In batch mode SIGINT/SIGTERM end the run after the current
sample, and a closed pipe ends it silently. Without `-b`, the xentop-ng UI
starts.

The batch format is checked byte for byte in `cargo test`, against the
output of the real `xentop.c`. That source is compiled against a stub
libxenstat that replays the same fixtures (`tests/xentop/harness/`). The
tests also check a capture from a stock XCP-ng 8.3 host. The format
covers column widths that grow with large counters, name sorting, `-f`
widths that persist between samples, `no limit`/`n/a`, VBDs in error
(`-`), `VCPUs(sec)` wrapping and the `-p` table.

Known differences:

- **Network columns are filled in on Open vSwitch hosts.** The stock
  libxenstat loses every VIF there, so xentop prints `NETS 0`. xentop-ng
  fills them in from `/proc/net/dev`, as in its own views.
- **VM names are sanitised.** Control and bidi characters become `?`, and
  the 10-byte NAME truncation never cuts a UTF-8 character in half.
- **CPU(%) is 0.0 when a counter goes backwards** (a reused domain ID) or
  no time has passed. xentop prints a wrapped-around huge number, `inf` or
  `nan`.
- **`-p` labels cores by CPU id.** Offline CPUs are left out and there is no
  128-CPU limit. If no pCPU data is available, it prints
  `No PCPU data available` instead of exiting.
- **qdisk VBDs are labelled `Qdisk`.** xentop has no name for them.
- **`-p`, `-z` and the `--help` text follow upstream xentop (Xen 4.21).**
  XCP-ng 8.3's xentop 4.17 rejects `-p` and `-z`, and its help text differs
  in whitespace.

## Layout

```
src/
  source/xenstat.rs   libxenstat binding (dlopen, optional extended symbols)
  source/fallback.rs  collectors for what the loaded libxenstat lacks
  source/xenstore.rs  VM UUIDs, balloon targets, VBD → SR/VDI from xenstore
  source/xapi.rs      SR/VDI/network names from xapi, when the host runs it
  source/demo.rs      simulated host
  model.rs            raw counters → per-interval rates
  history.rs          ring buffers behind the graphs
  config.rs           preferences file
  ui/                 layout, boxes, braille graphs, meters, heatmap
  ui/columns.rs       domain table columns: one entry per column
  xentop_compat.rs    xentop command line and `xentop -b` output
libxenstat/           libxenstat (and steal-time hypervisor) patches: XCP-ng 4.17 and upstream
build/                container builds for XCP-ng and deploy script
dist/                 release packaging and the XCP-ng installer
.github/workflows/    CI (fmt, clippy, tests, MSRV, cargo-deny, shellcheck) and releases
docs/                 screenshots and the tools that generate them
tests/xentop/         xentop fixtures, golden outputs and the harness that makes them
```

Screenshots and the animated tour are generated from the demo, so they can
be refreshed after any UI change (`--no-config` keeps your own preferences
out of them):

```sh
docs/tools/screenshot.sh docs/xentop-ng.png 200x56 "" -- --demo-cpus 128 --demo-mem 1T --no-config
docs/tools/screenshot.sh docs/detail.png 160x46 "m Enter" -- --demo-cpus 32 --demo-mem 256G --theme xcp-ng --no-config
docs/tools/screenshot.sh docs/sr-view.png 150x36 "1 2 3 v" -- --demo-cpus 32 --demo-mem 256G --no-config
docs/tools/record.sh docs/xentop-ng.gif 160x45 docs/tools/tour.steps -- --demo-cpus 128 --demo-mem 1T --no-config
```

Ideas and possible next steps are in [IDEAS.md](IDEAS.md).

## License

GPL-2.0-only; see [LICENSE](LICENSE). The libxenstat patches follow the
license of the Xen files they modify.

# Feature status

The README lists what the daemon is meant to do. This page says what it does today, based on the open issues. It is maintained by hand, so check the [issue tracker](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues) if something here looks stale.

## Production ready

**Vertical scaling of CPU and memory.** The core loop: read usage, compare against thresholds, adjust cores and memory within limits. This is what the test suite covers and what the majority of closed reports concern.

**Tiers**, host CPU and memory reservation, `ignore_lxc` exclusion, off-peak energy mode, notifications over SMTP, Gotify and Uptime Kuma, JSON metrics log, and the boost and revert mode all sit on that same path.

**Both backends**, CLI over `pct` and the Proxmox REST API, and all three execution modes: local, SSH, Docker.

## CPU core pinning: fixed on `main`, not yet in a release

Between v2.0.2 and today, the three defects that made pinning unusable were all
fixed and closed. If you are reading an older copy of this page, or the release
notes for v2.0.2, that is where the "do not use it" advice came from.

| Issue | What was wrong | Status |
| --- | --- | --- |
| [#77](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/77) | No pin had ever been written. A symlink guard rejected the only path that exists, because `/etc/pve/lxc` is documented as a symlink to `/etc/pve/nodes/<node>/lxc/` | Closed, fixed in [#83](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/pull/83) |
| [#75](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/75) | `p-cores` and `e-cores` were read from `topology/core_type`, an attribute the kernel does not create. On every host of every vendor `p-cores` resolved to all cores, which is no pin at all | Closed, fixed in [#76](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/pull/76) |
| [#78](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/78) | Explicit ranges were syntax-checked but never validated against the host, so `31-0` or `0-999` went into the config and **stopped the container from starting** | Closed, fixed in [#85](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/pull/85) |

**Which version you have decides whether this affects you.** The fixes are on
`main` and are listed under `[Unreleased]` in the
[changelog](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/CHANGELOG.md);
the newest tagged release, v2.0.2, predates all three. The install script pulls
from `main` by default (`LXC_AUTOSCALE_REF`, default `main`), so a fresh install
today has them. An installation pinned to a tag does not.

### One thing to check even after upgrading

A `cpuset` written by the old bug is still in the container config. The fix
deliberately does not remove one: deleting an operator's cpuset because their
configuration has a typo was judged worse than leaving it and saying so. So a
container that was pinned to `0-31` by the `p-cores` defect stays pinned to
`0-31` until a resolvable `cpu_pinning` value replaces it, or you clear it:

```bash
grep -n 'cpuset' /etc/pve/lxc/*.conf     # what is actually set
pct set <ctid> -cpuset ''                # clear one
```

A `cpuset.cpus` line appearing after a `[snapshot-name]` header is inert and can
be ignored.

### What `cpu_pinning` accepts now

`p-cores` and `e-cores` (hybrid Intel only), `l3:N` for one L3 cache domain
(a CCD on AMD), `numa:N` for one NUMA node, `all`, or an explicit range such as
`0-7` or `0,2,4-6`. The `l3:N` and `numa:N` groups are new and work on any CPU
vendor. The reference, including the difference between how `l3:N` and `numa:N`
are numbered, is
[the cpu-pinning guide](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/cpu-pinning).

Asking for a hybrid group on a host that has none now logs a warning naming the
groups that host does have, instead of silently pinning to everything. The
spurious `Command failed (rc=1)` once per cycle on non-hybrid hosts is gone with
it.

## Experimental: horizontal scaling

Container cloning is labelled experimental in the README, and the tracker shows why. Two defects found by inspection rather than by users, both fixed and closed, both the kind that produce a working-looking group:

- [#70](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/70): every clone received the **same static IP**, because the filter compared IP strings against container ids and therefore excluded nothing
- [#71](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/71): the documented `min_instances` key was read as `min_containers` in code and silently discarded, so a group documented never to shrink below two had a floor of one

Treat it as a preview: pilot it, watch what it creates, and do not put it in front of anything that matters yet.

## In flight: autoscaling groups

A larger redesign is being built in the open, tracked as ASG-1 to ASG-14 ([#56](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/56) to [#69](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/69)): a proper backend abstraction, node placement, instance lifecycle, health checks and readiness gates, replacement of unhealthy instances, and a controller loop. The design note is in [`docs/design/asg-horizontal-scaling.md`](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/design/asg-horizontal-scaling).

Nothing to configure yet. It is listed here so that "when will horizontal scaling be solid" has a visible answer.

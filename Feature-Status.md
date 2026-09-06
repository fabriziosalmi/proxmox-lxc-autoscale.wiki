# Feature status

The README lists what the daemon is meant to do. This page says what it does today, based on the open issues. It is maintained by hand, so check the [issue tracker](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues) if something here looks stale.

## Production ready

**Vertical scaling of CPU and memory.** The core loop: read usage, compare against thresholds, adjust cores and memory within limits. This is what the test suite covers and what the majority of closed reports concern.

**Tiers**, host CPU and memory reservation, `ignore_lxc` exclusion, off-peak energy mode, notifications over SMTP, Gotify and Uptime Kuma, JSON metrics log, and the boost and revert mode all sit on that same path.

**Both backends**, CLI over `pct` and the Proxmox REST API, and all three execution modes: local, SSH, Docker.

## Currently broken: CPU core pinning

`cpu_pinning: p-cores` and `cpu_pinning: e-cores` are documented as an Intel hybrid feature. **Do not rely on them right now.** Three open issues:

| Issue | What is wrong |
| --- | --- |
| [#77](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/77) | **No pin has ever been written.** A symlink guard rejects the only path that exists: Proxmox documents `/etc/pve/lxc` as a symlink to `/etc/pve/nodes/<node>/lxc/`, so the resolved path fails the `startswith("/etc/pve/lxc/")` check and every local write is refused as a symlink attack. Independent of the two below, and it affects even an explicit range |
| [#75](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/75) | On AMD hosts the classification silently misfires: `p-cores` resolves to every core, `e-cores` is skipped without a log line. Core detection reads `topology/core_type`, which the kernel only creates for CPUs it marks as hybrid, in practice Intel 12th gen and newer |
| [#78](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/78) | Explicit ranges are syntax-checked but never validated against the host. `"31-0"`, `"0-999"`, `"99"` and `"0,0,0,0"` are all written verbatim into the container config. **An invalid `cpuset.cpus` can stop the container from starting**, which is worse than no pinning |

The shared theme is silence: a tier that looks correctly configured produces no pinning and, in most cases, no error. If you have `cpu_pinning` set in a tier today, assume it is not in effect, and be aware of [#78](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/78) before writing an explicit range by hand.

Two practical notes. `Command failed (rc=1)` once per cycle on a non-Intel host is this and nothing else: the detection shell loop exits 1 when its glob matches nothing. And to check what was left behind on containers you had pinned, `grep -n 'cpuset' /etc/pve/lxc/*.conf`: a `cpuset.cpus` line appearing after a `[snapshot-name]` header is inert, and one fused onto the end of another key is [#77](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/77) case 3.

The full advisory, including what to do now, is [discussion #81](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/discussions/81). [#76](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/pull/76) is open against [#75](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/75) and adds the L3 and NUMA groupings the kernel exposes on every host; the write path in [#77](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/77) has to be fixed before pinning can be trusted on any CPU, Intel included.

## Experimental: horizontal scaling

Container cloning is labelled experimental in the README, and the tracker shows why. Two defects found by inspection rather than by users, both fixed, both the kind that produce a working-looking group:

- [#70](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/70): every clone received the **same static IP**, because the filter compared IP strings against container ids and therefore excluded nothing
- [#71](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/71): the documented `min_instances` key was read as `min_containers` in code and silently discarded, so a group documented never to shrink below two had a floor of one

Treat it as a preview: pilot it, watch what it creates, and do not put it in front of anything that matters yet.

## In flight: autoscaling groups

A larger redesign is being built in the open, tracked as ASG-1 to ASG-14 ([#56](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/56) to [#69](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/69)): a proper backend abstraction, node placement, instance lifecycle, health checks and readiness gates, replacement of unhealthy instances, and a controller loop. The design note is in [`docs/design/asg-horizontal-scaling.md`](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/design/asg-horizontal-scaling).

Nothing to configure yet. It is listed here so that "when will horizontal scaling be solid" has a visible answer.

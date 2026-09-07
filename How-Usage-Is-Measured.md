# How usage is measured

Most reports in this tracker are not scaling bugs. They are measurement bugs: the daemon acted correctly on a number that was wrong. Understanding where the number comes from explains the majority of surprising behaviour.

## CPU

Since **v1.2.0** CPU usage comes from **host-side cgroup accounting**, cgroup v2 or v1, read directly from the Proxmox host. No command runs inside the container.

That matters for three reasons: the figures match what Proxmox shows in its own web UI, nothing depends on LXCFS being installed in the container, and the cost is a file read per container rather than a `pct exec`, which is what used to hurt on hosts with many containers and few cores.

There are two fallbacks, in order, if cgroup accounting is unavailable:

1. `/proc/stat` inside the container, which **requires LXCFS**, otherwise the container sees the host's figures and every container reports roughly the same usage
2. load average estimation, which is a rough approximation and should be treated as such

If you need the `/proc/stat` fallback to be correct, LXCFS must run with `-l`:

```
ExecStart=/usr/bin/lxcfs /var/lib/lxcfs -l
```

then `systemctl daemon-reload && systemctl restart lxcfs`, and restart the containers.

## Memory, and the page cache trap

Memory is read from the same cgroup accounting. There is one subtlety that caused a long-standing bug worth understanding even now that it is fixed.

The raw cgroup counter, `memory.current` on v2 and `memory.usage_in_bytes` on v1, **includes reclaimable page cache**. A container that has read a lot of files shows high memory usage even though the kernel would hand that memory back the moment anything needed it.

Acting on that raw number produced exactly what you would expect: containers that never scaled down despite being below the lower threshold, and containers scaled back up right after an operator had manually scaled them down. Reported with a correct diagnosis in [#51](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/51) and fixed by excluding the reclaimable portion.

### The second half of the trap, fixed in 2.0.3

The first fix subtracted the whole file-backed total. On cgroup v2 that total
includes **shared memory**: tmpfs, `/dev/shm`, shm segments. Shared memory is
swap-backed, so on a container with no swap the kernel cannot reclaim it at all,
and discounting it reports an almost-full container as empty.

Measured on a 512 MB container holding 200 MB in `/dev/shm`: genuinely 39.9%
full, reported as **0.41%**. The daemon shrank it to its floor, the workload
asked for another 60 MB, and the kernel OOM-killed a process inside it while the
daemon still reported under one percent. It could not recover, because by its own
measurement there was nothing to relieve.

From **2.0.3** only `file` minus `shmem` is subtracted. If you are on 2.0.2,
upgrade, or set `memory_exclude_cache: false` to fall back to the pre-2.0.2
accounting, in which containers never scale down. That is the opposite failure
and the safe one.

The workloads affected are ordinary: `/run` is tmpfs in every systemd container,
PostgreSQL's shared buffers are shared memory, and Redis, Chrome and most build
systems use `/dev/shm`.

The same class of mistake, at the host level, is what [#38](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/38) was in the VM sibling project. If you are comparing numbers, be sure you know whether each side counts cache.

## When the daemon disagrees with the Proxmox UI

Check in this order:

1. **Which method is in use.** cgroup accounting agrees with the web UI for CPU. For **memory it deliberately no longer does** from 2.0.3: the UI subtracts the file-backed total whole, this daemon keeps shared memory in the figure, so a container holding tmpfs reads higher here than in the UI. That difference is intended, because this number decides whether to take memory away. The `/proc/stat` fallback without LXCFS `-l` does not agree with either, and the load-average estimate is not meant to.
2. **Whether the two are measuring the same window.** The daemon samples per cycle; the web UI has its own averaging.
3. **Cache, for memory.** See above.

Historic reports of this disagreement: [#6](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/6), [#11](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/11), [#15](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/issues/15). They predate cgroup accounting, which is the fix rather than a workaround, so the first thing to check is your version.

## What to attach when reporting a measurement problem

The daemon's log line for the container, and the host's own view for the same container at the same moment:

```bash
pct status <ctid>
cat /sys/fs/cgroup/lxc/<ctid>/memory.current      # cgroup v2
```

Two numbers taken minutes apart prove nothing. Two taken together are what makes this class of bug fixable.

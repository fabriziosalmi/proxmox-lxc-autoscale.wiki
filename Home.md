# LXC AutoScale Wiki

An async daemon that adjusts CPU and memory of Proxmox LXC containers from real-time usage, running locally, over SSH, or against the Proxmox REST API.

This wiki is the operational companion to the [documentation site](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/). The docs are the reference: installation, configuration, tiers, notifications, Docker, security. The wiki covers three things the reference cannot: which advertised features actually work right now, what went wrong for other people, and how the numbers this daemon acts on are measured.

## Reference material lives on the docs site

- **[Getting started](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/getting-started)**, **[Docker](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/docker)**, **[service management](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/service-management)**
- **[Configuration](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/configuration)**, **[tiers](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/tiers)**, **[defaults](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/reference/defaults)**
- **[Troubleshooting](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/troubleshooting)**, **[logging](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/logging)**, **[security](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/security)**

## In this wiki

- **[Feature status](Feature-Status)**: what is production-ready, what is experimental, and what was recently broken and is now fixed but only on `main`. Read this before enabling anything beyond vertical scaling.
- **[How usage is measured](How-Usage-Is-Measured)**: cgroup accounting, the LXCFS fallback, and why the daemon's numbers can disagree with the Proxmox web UI. Most reports in this tracker start here.
- **[Field notes](Field-Notes)**: closed reports, the cause each turned out to have, and what it means for you.
- **[FAQ](FAQ)**: scope, the sibling projects, and what "experimental" means in practice.

## Asking a question

[Q&A](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/discussions/82) covers the four things worth checking before posting. If you use `cpu_pinning`, read the [advisory](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/discussions/81) first.

## If you are installing today

Vertical scaling of CPU and memory is the mature path: it is what the test suite covers and what most of this tracker is about. Horizontal scaling is still explicitly experimental.

**CPU pinning worked in none of its forms until recently.** The three defects behind that are fixed and closed, but the fixes are on `main` and not in any tagged release yet, and a bad `cpuset` written by the old bug stays in the container config until you replace or clear it. If you have ever set `cpu_pinning`, read [Feature status](Feature-Status) before assuming either that it works or that it does not.

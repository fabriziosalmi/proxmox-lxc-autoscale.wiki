# LXC AutoScale Wiki

An async daemon that adjusts CPU and memory of Proxmox LXC containers from real-time usage, running locally, over SSH, or against the Proxmox REST API.

This wiki is the operational companion to the [documentation site](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/). The docs are the reference: installation, configuration, tiers, notifications, Docker, security. The wiki covers three things the reference cannot: which advertised features actually work right now, what went wrong for other people, and how the numbers this daemon acts on are measured.

## Reference material lives on the docs site

- **[Getting started](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/getting-started)**, **[Docker](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/docker)**, **[service management](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/service-management)**
- **[Configuration](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/configuration)**, **[tiers](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/tiers)**, **[defaults](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/reference/defaults)**
- **[Troubleshooting](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/troubleshooting)**, **[logging](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/logging)**, **[security](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/guide/security)**

## In this wiki

- **[Feature status](Feature-Status)**: what is production-ready, what is experimental, and what is currently broken with an open issue against it. Read this before enabling anything beyond vertical scaling.
- **[How usage is measured](How-Usage-Is-Measured)**: cgroup accounting, the LXCFS fallback, and why the daemon's numbers can disagree with the Proxmox web UI. Most reports in this tracker start here.
- **[Field notes](Field-Notes)**: closed reports, the cause each turned out to have, and what it means for you.
- **[FAQ](FAQ)**: scope, the sibling projects, and what "experimental" means in practice.

## Asking a question

[Q&A](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/discussions/82) covers the four things worth checking before posting. If you use `cpu_pinning`, read the [advisory](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/discussions/81) first.

## If you are installing today

Vertical scaling of CPU and memory is the mature path: it is what the 370-test suite covers and what most of this tracker is about. Horizontal scaling is explicitly experimental, and **CPU pinning currently does not work**, see [Feature status](Feature-Status). Nothing stops you enabling them, but know which of the three you are on before you conclude the daemon is misbehaving.

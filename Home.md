# LXC AutoScale Wiki

An async daemon that adjusts CPU and memory of Proxmox LXC containers from real-time usage, running locally, over SSH, or against the Proxmox REST API.

This wiki is the operational companion to the [documentation site](https://fabriziosalmi.github.io/proxmox-lxc-autoscale/). The docs are the reference: installation, configuration, tiers, notifications, Docker, security. The wiki covers three things the reference cannot: which advertised features actually work right now, what went wrong for other people, and how the numbers this daemon acts on are measured.

## Reference material lives on the docs site

- **[Getting started](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/guide/getting-started.md)**, **[Docker](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/guide/docker.md)**, **[service management](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/guide/service-management.md)**
- **[Configuration](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/guide/configuration.md)**, **[tiers](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/guide/tiers.md)**, **[defaults](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/reference/defaults.md)**
- **[Troubleshooting](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/guide/troubleshooting.md)**, **[logging](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/guide/logging.md)**, **[security](https://github.com/fabriziosalmi/proxmox-lxc-autoscale/blob/main/docs/guide/security.md)**

## In this wiki

- **[Feature status](Feature-Status)**: what is production-ready, what is experimental, and what is currently broken with an open issue against it. Read this before enabling anything beyond vertical scaling.
- **[How usage is measured](How-Usage-Is-Measured)**: cgroup accounting, the LXCFS fallback, and why the daemon's numbers can disagree with the Proxmox web UI. Most reports in this tracker start here.
- **[Field notes](Field-Notes)**: closed reports, the cause each turned out to have, and what it means for you.
- **[FAQ](FAQ)**: scope, the sibling projects, and what "experimental" means in practice.

## If you are installing today

Vertical scaling of CPU and memory is the mature path: it is what the 370-test suite covers and what most of this tracker is about. Horizontal scaling is explicitly experimental, and **CPU pinning currently does not work**, see [Feature status](Feature-Status). Nothing stops you enabling them, but know which of the three you are on before you conclude the daemon is misbehaving.

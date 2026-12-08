# KISIEL

## Keep It Simple: Infrastructure, Experiments, Learning

My homelab, built from scratch and documented as I go. I have 3 years of helpdesk experience and I'm working towards a DevOps / SysAdmin / SRE role.

## Goal of Phase 1

A Raspberry Pi monitoring station that I can reach securely from anywhere and rebuild from this repository.

## Hardware

| Device | Specs | Role |
| :--- | :--- | :--- |
| **Raspberry Pi 5** | 8 GB RAM, 32 GB storage | Always-on monitoring |
| **PC** | Ryzen 7 9700X, 32 GB RAM, 2 TB, Windows 11 + WSL | Admin workstation |
| **3 x Intel NUC** | 2-core i5, 8 GB RAM, 128 GB each | Cluster (later phase) |

## Roadmap

- [x] Raspberry Pi base setup
- [x] Remote access with Tailscale
- [ ] Prometheus and Grafana with Docker Compose
- [ ] Alerting
- [ ] Rebuild the Pi with Ansible
- [ ] Proxmox cluster on the NUCs
- [ ] Lightweight Kubernetes
- [ ] First steps in AWS

## Rules of This Repo

- **No secrets in Git:** No passwords, tokens, or private keys.
- **Every step gets notes:** Document what I did, why, what broke, and how I fixed it.
# Vladyslav Karpenko

Infrastructure engineer in Lombardy, Italy, moving into DevOps and cloud.

I started in networking, with MikroTik and a Cisco CCNA. At KM Trade I built client networks from 2016 to 2020. For six years, from 2020 to July 2026, I ran the company's Linux and Windows servers on Proxmox, with Zabbix monitoring, backups and the networks under them. My VMware ESXi experience is with standalone hosts. Since mid-2026 I have supported several of its former clients remotely.

I learned Terraform and Ansible on AWS and GCP in a mentored DevOps program, and deployed the course application to GKE with Helm. Since then I have worked with Kubernetes and Azure in labs.

I build tools and services with AI coding agents. I define requirements, decide priorities, test user workflows and validate the results. Agents implement the code and handle much of the detailed technical analysis and operations. I use automated tests and independent AI reviews alongside hands-on testing.

## Services I run

They run in Docker on VPS hosts and a bare-metal Proxmox server. Ansible manages the hosts, Caddy is the reverse proxy, and backups go to restic and Proxmox Backup Server.

- [email-to-telegram](https://github.com/Vladkarok/email-to-telegram) forwards mail sent to email aliases into Telegram. It is a live service with external users. Cloudflare Email Routing and a Worker receive the mail, and a Docker app on a VPS delivers it. Pushes to main deploy to staging, and version tags deploy to production. Prometheus, Grafana and Loki monitor it over WireGuard.
- [tg-audio-dl](https://github.com/Vladkarok/tg-audio-dl) is a Telegram bot that downloads audio from YouTube and SoundCloud. It runs as a rootless container with a read-only filesystem, and a version tag builds and deploys it.
- [hik-f2b](https://github.com/Vladkarok/hik-f2b) blocks brute-force logins to Hikvision NVRs. It reads failed logins from the NVR's log and bans the address on the MikroTik router through the RouterOS REST API. It is in beta and has been tested on real devices.
- [discord-translate](https://github.com/Vladkarok/discord-translate) is a Discord bot that translates a message privately for whoever asked.

## Upstream contributions

I made these with AI coding agents too. I set the requirements, ran several rounds of review, tested on my own hardware and decided what to send.

- Linux kernel: patches for the Lenovo WMI platform driver (`lenovo-wmi-other`). They are reviewed and included in a maintainer's series, which is waiting to be applied.
- [Proton-GE](https://github.com/GloriousEggroll/proton-ge-custom/pulls?q=is%3Apr+author%3AVladkarok+is%3Amerged): merged patches for Wine's file dialogs, the X11 pointer grab and file lookup in ntdll.
- Smaller merged changes in [omarchy-pkgs #937](https://github.com/omacom/omarchy-pkgs/pull/937) (voxtype-bin packaging), [Satty #499](https://github.com/Satty-org/Satty/pull/499) (save dialog) and [omarchy-onscreen-keyboard #1](https://github.com/abdxdev/omarchy-onscreen-keyboard/pull/1) (non-Latin layouts).
- Two pull requests for here-document highlighting are open, in [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting/pull/990) and [fast-syntax-highlighting](https://github.com/zdharma-continuum/fast-syntax-highlighting/pull/92).

## Tools for my Linux desktop and coding agents

I use Omarchy (Arch Linux with Hyprland) every day. OSKar and omabump are in the Omarchy plugin marketplace.

- [OSKar](https://github.com/Vladkarok/oskar) is a mouse-driven on-screen keyboard that follows the active keyboard layout. I define its features and interaction, and agents implemented the Rust helper and QML interface. I test it in daily use.
- [omabump](https://github.com/Vladkarok/omabump) shows the installed and newest versions of AI apps and coding-agent CLIs. It installs an update from Omarchy's signed package without a full system update.
- [omavent](https://github.com/Vladkarok/omavent) shows fan speed and CPU temperature. Fan control on Lenovo laptops needs the kernel patches above.
- [skills](https://github.com/Vladkarok/skills) has `cross-review`, a skill for code and plan review by several AI models.
- [wine-thumbs](https://github.com/Vladkarok/wine-thumbs) has the patch series that adds image thumbnails to Wine's file dialog, rebased onto each GE-Proton release.
- [omarchy-fixes](https://github.com/Vladkarok/omarchy-fixes) has fixes for my laptop, including a local pacman repo for patched packages.

## Older repos

- [zabbix](https://github.com/Vladkarok/zabbix) has Zabbix templates, including UPS monitoring through NUT and per-core CPU usage on Linux.
- [tutorials](https://github.com/Vladkarok/tutorials) is where I kept sysadmin notes, like ZFS encryption on Proxmox and a Zabbix install.
- [goaccess-auto-report](https://github.com/Vladkarok/goaccess-auto-report) is a Bash script that pulls web server logs over SSH and builds daily and weekly GoAccess reports.
- [terraform-aws-datainfo](https://github.com/Vladkarok/terraform-aws-datainfo) is a small Terraform module from 2022 that looks up AMI IDs and a Route53 zone for Terragrunt.

## What I'm looking for

Infrastructure, Linux, DevOps or automation/tooling roles where I can contribute my systems experience and keep developing cloud skills. Based in Macherio, open to remote work from Italy or a practical commute in Brianza/Milan, as an employee or on a long-term contract.

English B2, Italian A1 and learning. Authorized to work in Italy.

[LinkedIn](https://www.linkedin.com/in/vladkarok/) · vladyslavkarpenko227@gmail.com

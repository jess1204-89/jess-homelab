jess-homelab

A personal homelab built on recycled hardware, used to practice cloud and security skills (Linux, networking, Zero Trust access, containers, DNS) before applying them in AWS and Azure.

Goal: build hands-on experience toward a Cloud Security Architect role, with real labs instead of certificates alone.

Hardware

Device	Role	Specs
Dell Inspiron 14 3458 (2014)	Always-on server	Intel i3-4005U, 4 GB RAM, 500 GB disk
HP EliteBook 745 G5	Workstation / development	Ryzen 5 PRO 2500U, 16 GB RAM
Samsung Galaxy S10+	Dashboard and alerts panel	Android, Wi-Fi
Targus DOCK182	Single-cable desk setup	USB-C, DisplayLink, Gigabit Ethernet

Architecture (target)

EliteBook (dev)  ──┐
                   ├── Tailscale (private mesh VPN, Zero Trust) ──► Dell server (Ubuntu Server)
Galaxy S10+ (UI) ──┘                                                   ├── Docker
                                                                       ├── AdGuard Home / Pi-hole (DNS filtering)
                                                                       ├── Uptime Kuma (monitoring)
                                                                       └── App hub (FastAPI)

No ports are opened to the internet. All access goes through Tailscale with per-device identity.

Roadmap

• ☑︎ Phase 0a: Boot media. Create a bootable USB with Rufus (Ubuntu Server 26.04.1 LTS)
• ☑︎ Phase 0b: Firmware troubleshooting. UEFI vs Legacy, MBR vs GPT, Secure Boot (see log below)
• ☐ Phase 0c: Install Ubuntu Server with OpenSSH, no desktop environment
• ☐ Phase 1: Secure remote access. SSH keys (FIDO2 / YubiKey), disable password login, UFW firewall, fail2ban
• ☐ Phase 2: Tailscale. Private access from anywhere, ACLs per device
• ☐ Phase 3: Docker. Official Docker Engine install, Docker Compose
• ☐ Phase 4: DNS filtering. AdGuard Home or Pi-hole as the DNS server for the tailnet (ad and tracker blocking)
• ☐ Phase 5: Monitoring. Uptime Kuma with push alerts to the phone
• ☐ Phase 6: CI/CD. Self-hosted GitHub Actions runner for personal projects
• ☐ Phase 7: Backups. Automated daily database backups copied off the server

Troubleshooting log

2026-12-13: USB not booting on Dell Inspiron 3458

Symptom: The USB was not listed in the F12 boot menu at first. After it appeared as UEFI: KingstonDataTraveler, selecting it printed some text and the laptop powered off. Booting without the menu showed "No bootable devices found".

Diagnosis:

• The machine boots in UEFI mode with Secure Boot ON.
• The 2014 firmware likely does not trust the newer signed bootloader in Ubuntu 26.04, so the boot was blocked.
• "No bootable devices found" appeared only because the USB was not selected in time and Windows had been left out of the plan.

Fix:

1. F12 → BIOS Setup → Secure Boot → Secure Boot Enable: Disabled → Apply → Exit.
2. F12 → UEFI: KingstonDataTraveler → Try or Install Ubuntu Server.

Lesson: Check the firmware boot mode (UEFI/Legacy) and Secure Boot state before preparing boot media, and match the USB partition scheme (GPT for UEFI, MBR for Legacy).

Skills practiced

Linux server administration · Boot process and firmware (UEFI, Secure Boot) · SSH hardening · Zero Trust networking (Tailscale) · DNS · Docker · Monitoring · Troubleshooting and documentation

Security notes

• No serial numbers, MAC addresses, IPs, or keys are published in this repo.
• Secrets live in .env files that are excluded by .gitignore.
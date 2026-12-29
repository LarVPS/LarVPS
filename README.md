# LarVPS — Lightweight SSH CLI Manager for Linux VPS (0 MB Panel RAM)

**LarVPS** ([larvps.com](https://larvps.com)) turns a fresh **Ubuntu 20.04/22.04/24.04 LTS** or **AlmaLinux 8/9/10** server into a tuned LEMP + Node.js + n8n production stack using a single install command and 32 numbered SSH menus (`00–32`).

> **Scope & Honest Boundary:** LarVPS is built for webmasters, agencies, and indie developers running **1–30 WordPress, WooCommerce, Laravel, Next.js, or n8n sites on 1–4 GB RAM VPS instances**. It is **not** a replacement for Kubernetes, Terraform, or Ansible in large multi-node enterprise clusters.

---

## Why 0 MB Panel Overhead Matters on 1–4 GB VPS

Traditional web control panels keep a persistent daemon and extra admin port (`8888`, `8090`, `2083`) running 24/7, consuming **300–600 MB of idle RAM**. On a 1–2 GB VPS, that often leaves too little headroom for PHP-FPM and MariaDB, triggering midnight `502 Bad Gateway` and Linux OOM Killer crashes.

- **0 MB Background Panel RAM:** Runs strictly on-demand inside your SSH session.
- **Standard Linux Configs (Zero Lock-in / Fail-Open):** Writes clean native files to `/etc/nginx/`, `/etc/php/`, and `/etc/systemd/system/`. If a license expires or you stop using the CLI, every website, SSL cert, and database keeps running 100% normally.
- **Minimal Attack Surface:** Zero extra web panel ports; native UFW/firewalld anti-lockout, Fail2ban, SFTP chroot per domain, SSH 2FA via Telegram, and nightly malware scanning.
- **Server-Level WordPress Toolkit (`Menu 18`):** 1-click WP Snapshot & Rollback (`18.7`), WP Blueprint cloning (`18.8`), and Nginx FastCGI Cache Auto-Purge (`18.9`) without bloated cache plugins.
- **Modern App & AI Agent Ready:** Native PHP `7.4–8.5`, MariaDB `11.4 LTS`, PostgreSQL On-Demand (`Menu 5.16`), Node.js/Next.js via native `systemd` (`Menu 9.3`), native Docker-free n8n (`Menu 9.5`), and read-only-by-default `larvps-mcp` guardrails (`Menu 31`).

---

## Quick Links

- **Official Website:** https://larvps.com
- **32-Menu Documentation (`00–32`):** https://larvps.com/huong-dan/menu
- **14 Free Browser-Local DevOps Tools (No Signup):** https://larvps.com/cong-cu
  - Nginx + PHP-FPM `pm.max_children` Calculator
  - Nginx Reverse Proxy & WebSocket Generator
  - SSH Key (`ed25519`) & SSL/CSR Inspector
  - Cron Expression Builder & AI Token Cost Estimator
- **Weekly Linux/PHP/WP CVE Radar:** https://larvps.com/canh-bao-bao-mat

---

## Quick Start (Free Tier Forever — 1 Domain, 23/32 Menus)

```bash
curl -sO https://api.larvps.com/install && bash install
```

After installation, type `larvps` in SSH to open the 32-menu console.

---

## Open-Source Companion Snippets

Check our pinned repositories below for battle-tested, MIT-licensed server configs you can use on **any** Ubuntu/AlmaLinux VPS (with or without LarVPS):

- `larvps-vps-configs` — Production Nginx FastCGI Cache (WooCommerce bypass), PHP-FPM Fair-Share calculator script, native `systemd` units for Next.js standalone & isolated AI agents (`MemoryMax` + `ProtectSystem=strict`).

*Contact: `support@larvps.com`*

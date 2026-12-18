# Home Lab & Network Infrastructure

Documentation for my self-hosted home lab server, backup storage, and wireless mesh network. Built to gain hands-on experience with Linux administration, containerized services, remote access security, and home network optimization.

## Overview

- **Server OS:** TrueNAS SCALE
- **Containerization:** Docker
- **Remote Access:** Tailscale VPN
- **Networking:** ASUS RT-AX82U (Primary Router) + ASUS RT-AX57 (AiMesh Node)

---

## TrueNAS SCALE Server

### Purpose
Runs as a centralized local storage and service host so I can manage personal backups locally and self-host services instead of relying on third-party cloud platforms.

### Hardware
- **CPU:** `[e.g., Intel Core i5-XXXX / Ryzen X]`
- **RAM:** `[e.g., 16GB / 32GB]`
- **Storage:** `[e.g., X TB HDDs configured in ZFS mirror / RAIDZ1]`

### Services Running
- **Personal Backup Storage:** ZFS storage pools used for local device backups and file storage.
- **Game Server (Docker):** Self-hosted Minecraft server deployed in Docker for friends, isolated from the host OS and storage pools.

---

## Security & Remote Access Decisions

- **No DMZ Exposure:** Deliberately avoided placing the server in the router's DMZ to protect personal backup storage pools from direct public internet exposure.
- **Tailscale VPN:** Used for encrypted remote access and administration instead of opening SSH or the TrueNAS web UI directly to the internet.
- **Minimal Port Forwarding:** Only exposed the specific port required for the game server rather than opening broad port ranges.

---

## Home Wireless Mesh Network

- **Setup:** ASUS RT-AX82U as the main router paired with an ASUS RT-AX57 AiMesh node for extended coverage.
- **Optimization:** Tuned 5 GHz channels and 160 MHz channel bandwidth to resolve intermittent channel drops, reduce interference, and improve local throughput.

---

## Troubleshooting & Lessons Learned

- `[Optional — 1–2 bullets on a specific problem you hit, like fixing a Docker port binding issue or stabilizing a 5 GHz channel drop, and how you solved it.]`

---

## Planned / In Progress

- **Local AI Assistant:** Experimenting with running a local LLM (Llama / Ollama) for a self-hosted voice/chat assistant.
- **Local Home Control Dashboard:** Planning a local-only interface (iPad/iOS or web) to manage smart lighting (Govee) and view local camera feeds (Hikvision) without exposing feeds to the public internet.
- **AWS Cloud Lab:** Planning a separate brief write-up for a two-tier AWS EC2 + PostgreSQL web application built for coursework.

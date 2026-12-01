# Pi-hole Homelab — Network-Wide DNS Filtering
LAN devices (~20)
      │
      ▼
  Router ── DHCP hands out Pi's IP as DNS
      │
      ▼
  Pi 5 (static IP) ── Pi-hole ── upstream DNS
      │
      ▼
  NVMe boot drive
A Raspberry Pi 5 running Pi-hole as a network-wide DNS sinkhole, filtering ads and trackers for ~20 devices on a home LAN. The Pi boots from NVMe storage, with a separate external drive for personal data.

## Hardware

| Component | Role |
|---|---|
| Raspberry Pi 5 | Host |
| NVMe SSD | Boot drive (OS + Pi-hole) |
| External storage | Personal data (photos, media) — not part of the Pi-hole stack |

## Software

- **OS:** Raspberry Pi OS (latest, flashed via Raspberry Pi Imager)
- **Pi-hole:** installed via the official script:
  ```bash
  curl -sSL https://install.pi-hole.net | bash

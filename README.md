# Pi-hole homelab: network-wide DNS filtering

A Raspberry Pi 5 running Pi-hole v6 as the DNS server for about 20 devices on my home network. Ad, tracker and malware domains get blocked before any device connects to them.

```
LAN devices (~20)
      │
      ▼
  Router ── DHCP hands out the Pi's IP as the DNS server
      │
      ▼
  Pi 5 (reserved IP) ── Pi-hole v6 ── Quad9 (filtered, DNSSEC)
      │
      ▼
  NVMe boot drive
```

## Hardware

| Component | Role |
|---|---|
| Raspberry Pi 5 (Pironman case) | Host |
| NVMe SSD | Boot drive (OS + Pi-hole) |
| External storage | Personal data (photos, media), not part of the Pi-hole setup |

## Setup

- **OS:** Raspberry Pi OS 64-bit, flashed with Raspberry Pi Imager, fully updated.
- **Fixed IP:** a DHCP reservation on the router, so the Pi's address never changes. If it did, every device would lose DNS.
- **Pi-hole v6:** installed with the official script. I downloaded it and read it before running it, instead of piping `curl` into `bash`:
  ```bash
  curl -sSL https://install.pi-hole.net -o pihole-install.sh
  less pihole-install.sh
  sudo bash pihole-install.sh
  ```
- **Upstream DNS:** Quad9 (filtered, DNSSEC). It doesn't log client IPs and blocks known malware domains.
- **Blocklists:** the default list plus [HaGeZi Normal](https://github.com/hagezi/dns-blocklists) (`multi.txt`). One well-maintained list breaks far fewer sites than ten random ones.
- **Network:** the router's LAN DNS setting points at the Pi, with no secondary DNS server. A public secondary like `8.8.8.8` would let devices skip Pi-hole whenever they like.

## Testing

Before switching the network over, I queried the Pi directly:

```bash
nslookup doubleclick.net <pi-ip>   # 0.0.0.0, blocked
nslookup wikipedia.org <pi-ip>     # real IPs, forwarded upstream
```

After the switch, `ipconfig /all` on Windows showed the Pi as the only DNS server, and I checked that the router wasn't also handing out its own IPv6 DNS server, which would let ads leak past Pi-hole.

## Maintenance

| Task | Command | How often |
|---|---|---|
| Update Pi-hole | `pihole -up` | Monthly |
| Update the OS | `sudo apt update && sudo apt full-upgrade -y` | Monthly |
| Rebuild blocklists | automatic weekly, or `pihole -g` | — |
| Fix a broken site | find the blocked domain in the Query Log, then `pihole allow <domain>` | As needed |

If the Pi goes down, every device loses DNS. The quick fix is setting the router's DNS back to automatic, then repairing the Pi.

## Next steps

- Unbound as a private recursive resolver, replacing Quad9
- Ad-blocking away from home through Tailscale
- Regular Teleporter backups of the Pi-hole settings

# Pi-hole homelab: network-wide DNS filtering

A Raspberry Pi 5 running Pi-hole v6 as the DNS server for about 20 devices on my home network. Ad, tracker and malware domains get blocked before any device connects to them.

```
LAN devices (~20)                 Phone / laptop away from home
      │                                     │
      ▼                                     ▼
  Router ── DHCP hands out the          Tailscale (tailnet DNS
      │     Pi's IP as the DNS server    points at the Pi)
      ▼                                     │
  Pi 5 (Ethernet, reserved IP) ◄────────────┘
      │
      ▼
  Pi-hole v6 ── Quad9 (filtered, DNSSEC)
      │
  NVMe boot drive
```

## Hardware

| Component | Role |
|---|---|
| Raspberry Pi 5 (Pironman case) | Host |
| NVMe SSD | Boot drive (OS + Pi-hole), cloned from the original SD card |
| Ethernet | The only network link; the Pi's Wi-Fi is turned off |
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
- **Ethernet only:** the Pi had both Ethernet and Wi-Fi connected, so it had two LAN addresses. I checked which one the router hands out as DNS (the Ethernet one), then turned Wi-Fi off with `sudo nmcli radio wifi off`.
- **Network:** the router's LAN DNS setting points at the Pi, with no secondary DNS server. A public secondary like `8.8.8.8` would let devices skip Pi-hole whenever they like.

## Testing

Before switching the network over, I queried the Pi directly:

```bash
nslookup doubleclick.net <pi-ip>   # 0.0.0.0, blocked
nslookup wikipedia.org <pi-ip>     # real IPs, forwarded upstream
```

After the switch, `ipconfig /all` on Windows showed the Pi as the only DNS server, and I checked that the router wasn't also handing out its own IPv6 DNS server, which would let ads leak past Pi-hole.

## Ad-blocking away from home

Phones and laptops on my Tailscale network use Pi-hole for DNS wherever they are, so ads are blocked on mobile data too.

1. On the Pi, stop Tailscale from rewriting the Pi's own DNS, which would create a loop:
   ```bash
   sudo tailscale set --accept-dns=false
   ```
2. Pi-hole: **Settings → DNS → Interface settings → Permit all origins**, so it answers Tailscale's `100.x` addresses.
3. Tailscale admin console → **DNS**: add the Pi's Tailscale IP (`tailscale ip -4`) as a global nameserver and turn on **Override DNS servers**.
4. Test: phone on mobile data with Tailscale on, then look for its `100.x` address in the Query Log.

"Permit all origins" is only safe if the router doesn't forward port 53 to the Pi. Otherwise anyone on the internet could use it as an open resolver. Before step 2 I checked ports 53, 80 and 443 from outside with canyouseeme.org, and all three were closed.

## Backups

Pi-hole's **Settings → Teleporter → Export** saves the blocklists, upstream DNS and allow/deny rules to one zip file. I keep a copy in cloud storage, off the Pi, and export again after big changes. The zip contains the admin password hash, so it never goes in this repo.

## Maintenance

| Task | Command | How often |
|---|---|---|
| Update Pi-hole | `pihole -up` | Monthly |
| Update the OS | `sudo apt update && sudo apt full-upgrade -y` | Monthly |
| Rebuild blocklists | automatic weekly, or `pihole -g` | — |
| Teleporter export | Settings → Teleporter → Export | After big changes |
| Fix a broken site | find the blocked domain in the Query Log, then `pihole allow <domain>` | As needed |

If the Pi goes down, every device loses DNS, including devices on Tailscale away from home. I found this out by shutting the Pi down. The quick fix is setting the router's DNS back to automatic (or switching Tailscale off on a device), then repairing the Pi.

## Next steps

- Unbound as a private recursive resolver, replacing Quad9

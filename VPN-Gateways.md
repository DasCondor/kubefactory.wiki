# VPN gateways

> Documentation snapshot from [README.md](https://github.com/DasCondor/kubefactory/blob/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/README.md) at commit [`20d7c81`](https://github.com/DasCondor/kubefactory/commit/20d7c81ccd79febe89ea1a9990c84d230ebbfffe). Check the [current source](https://github.com/DasCondor/kubefactory/blob/main/README.md) for updates.

> See [VPN gateway limitations](https://github.com/DasCondor/kubefactory/wiki/Known-Limitations#vpn-gateways) before relying on this feature; KubeFactory does not test for leaks.

### VPN gateways: both sides of the tunnel

A VPN container shows what it changes. A tunnel rises from it with two
signs: **INSIDE**, by the machine, its addresses on your network and what it
carries; **OUTSIDE**, at the top of the tunnel, the address the internet sees,
with the product, provider, VPN type and server countries.

- **Docker:** every container that uses a VPN container's network
  (`network_mode: service:gluetun`) gets a direct pipe straight to it, and its
  panel says it has no network of its own.
- **Kubernetes sidecar** (and the demo): the VPN is drawn as its own unit on
  the pod's roof, piped straight into the machine it carries.
- **An image with the VPN built in** (transmission-openvpn, binhex's `*vpn`
  images): the tunnel rises from the machine itself.

**Esc > VPN tunnels** lists every VPN with both sides, **Check now**, **Go
there**, and any downloader (qBittorrent, Deluge, Transmission, SABnzbd...) that
is **not** behind a VPN. The machine's own panel shows the same under
**NETWORK**.

Recognised images: Gluetun, the PIA client, transmission-openvpn, binhex `*vpn`
images (with `VPN_ENABLED=yes`), hotio images (with `VPN_ENABLED=true`), the
OpenVPN client, LinuxServer WireGuard, NordLynx and the NordVPN clients, the
ExpressVPN, Surfshark, PIA WireGuard and Proton VPN clients, and Cloudflare
WARP (`VPN_REGISTRY` in `scripts/kutil.gd`). Only the provider, type and
countries settings each image documents are read: never keys or passwords.

The outside address: Gluetun records it itself (`/tmp/gluetun/ip`), read with
the container's own `head` at most once a minute, with no call to the
internet. For any other VPN, **Check now** asks `ipinfo.io` from **inside** the
container (so through its tunnel), with its own `wget` or `curl`, only when you
press it; it is written to the audit log.

# Docker media lab

A demo of a self-hosted media server on Docker, with every connection, port and volume traceable. Pick it from **Demo worlds**:

- **Docker media lab:** seven services on one host. Plex, Seerr (the successor to Overseerr), Tautulli with its exporter, Prometheus, Grafana and a Blackbox prober.
- **Docker media lab + gatherer:** fifteen services. It adds Sonarr, Radarr, Jackett, a downloader, a Gluetun VPN gateway, Syncthing, a file-sync receiver and gatherer metrics.

Everything is **SIMULATED**: sample files, simulated requests, probes, VPN traffic and notifications. No Docker engine or VPN account is needed. A real Compose version of the lab is described [below](#run-it-for-real).

![The whole lab on the connection whiteboard](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/whiteboard-media-lab.webp)

## One host or two

`host_count` in `media-lab.json` sets the layout of the gatherer world. Change it to `1` or `2`, then restart the game.

- **1 host (default):** everything shares the host's private Docker bridge.
- **2 hosts:** Sonarr, Radarr, Jackett, the downloader, Gluetun, Syncthing and gatherer metrics move to a separate gathering node. Three private routes cross the management VLAN 40 between the hosts: requests (Seerr to Sonarr and Radarr), metrics (gatherer metrics to Prometheus) and file sync (outbox to inbox).

In a desktop package the file sits beside the executable. The browser demo uses the bundled copy.

## Things to try

1. Open **Esc → Docker media lab**. **View the factory** shows both ends of the network, and **Trace connections** lists every route by kind with a **Trace** button for each.
2. Switch Plex and Seerr between **Loopback**, **LAN** and **VLAN 30**. In **Ports and readiness**, pick a client network to see whether it would reach them. Tautulli, Grafana and Prometheus stay on loopback, and the exporters stay internal.
3. Open the **prometheus-data**, **library**, **inbox** and **outbox** cards. The disk panel lists each container's mount, path and access, and shows capacity once per volume.
4. The sample library starts at 90% used, so the HUD shows a **DISK WARNING**. The warning appears only above the threshold in Settings (87% by default) and clears when usage drops back.
5. With the gatherer: **Visit the sync lever** and press E (or tap the action control) to pause or resume file sync. With a file in the inbox, **Import one file** copies it into the library that Plex mounts read-only. Both actions follow the normal permission tiers.
6. Send a simulated Seerr alert to Discord, or turn the Discord route off. No webhook address appears anywhere in the game.

![A shared disk: one total, every container that mounts it](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/lab-shared-disk.webp)

## Files and configuration

Double-click a card on the [whiteboard](Connection-Whiteboard), or choose **Config / storage files**, to browse a container's mounted folders. Text files open in the [text editor](Text-Editor), and saving asks first. Other apps that mount the same storage see the change, and a backup is kept.

![A container's mounted volume and its files](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/lab-storage-files.webp)

![Saving a shared file asks first](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/lab-save-approval.webp)

## Run it for real

[`examples/docker-media`](https://github.com/DasCondor/kubefactory/tree/main/examples/docker-media) is the same stack as Docker Compose files for a real Docker engine:

- `compose.yaml`: the single-node stack.
- `compose.playback.yaml`: Plex playback reporting through the Tautulli exporter.
- `compose.sync.yaml` and `compose.gather.yaml`: a second gathering node that sends files over Syncthing.

Its README walks through setup, optional LAN or VLAN publishing, and a reversible failure exercise. Point desktop KubeFactory at that Docker engine (**Esc → Switch cluster**) to see the real containers, ports and mounts.

Not yet tried end to end against real infrastructure: real LAN and VLAN clients, a real Plex playback, and Syncthing between two machines. See [Known limitations](Known-Limitations).

Related: [Connection whiteboard](Connection-Whiteboard) · [Block builder](Block-Builder) · [VPN gateways](VPN-Gateways) · [Ports and shared disks](Ports-and-Shared-Disks)

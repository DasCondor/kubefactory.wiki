# Connection whiteboard

The whiteboard draws every container in a demo world as a card and every declared connection as a wire between them. It is available in all demo worlds: the Kubernetes cluster, Home Assistant, Dev containers, the Media suite and both Docker media labs.

Open it from **Esc → Connection whiteboard** (**Whiteboard** in the phone menu), or from **Network and shared data → Visual whiteboard**. In the Docker media lab it is also in the **Docker media lab** menu, and a copy stands in the factory.

![The whiteboard in the Docker media lab with the gatherer: every container, volume and outside destination](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/whiteboard-media-lab.webp)

## Reading the board

- **Cards** are containers. The first line is the listener (for example `5055/tcp`) or *No listener*. The labelled rows are the kinds of connection the card takes part in. Inputs are on the left and outputs on the right.
- **Wires** run from the caller or writer to the target, in the color of their kind. The legend under the toolbar lists the kinds the world uses: **LAN**, **API**, **Metrics**, **Files**, **Storage mounts**, **HTTPS**, **VPN** and **Alerts**.
- In the Docker media labs, volumes (`plex-config`, `prometheus-data`, `inbox`, `library`, …) and outside destinations (**WWW OUT**, **LAN / VLAN IN**, Discord) are cards as well.
- Replicas each get their own card, for example every `node-exporter` or `kube-proxy` pod.

Everything on the board is **SIMULATED**: the demo's declared routes, not measured traffic. A live cluster or Docker engine reports no application-to-application traffic, so the whiteboard is a demo view.

## Using it

| Control | What it does |
| --- | --- |
| **All / Reporting / Storage / LAN / VLAN / Internet / VPN** | Narrows the board to one group of connections. |
| **Fit board**, **+**, **-** | Fits everything in view, or zooms. Drag blank space to pan. |
| **Spider layout** | Lays the board out again around a hub (Prometheus where there is one). |
| **Find app / storage…** | Jumps to a card. |
| **Trace selected** | Closes the board and highlights that card's routes in the factory. |
| **Inspect selected** | Opens the card's ports and readiness, or the shared disk for a volume. |
| **Config / storage files**, or double-click a card | Opens the container's mounted files in the [text editor](Text-Editor). Saving asks first, and keeps a backup. |
| **Show every route** | Shows all routes on the board and all pipes in the factory. |
| **Edit / export YAML** | Opens the map as Compose or Kubernetes YAML. Exporting asks for approval and changes nothing in a cluster. |
| **Save whiteboard** | Keeps the card positions on this device. Each demo world keeps its own layout. |

Drag a card to move it. On a phone, drag cards or blank space with one finger.

## The other demo worlds

**Home Assistant:** the hub calls MQTT, Z-Wave, Matter, Frigate, Music Assistant, the Wyoming voice services and the recorder database. Zigbee2MQTT and Frigate publish to Mosquitto, and Grafana reads InfluxDB.

![Home Assistant at the center of its integrations](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/whiteboard-home-assistant.webp)

**Kubernetes cluster:** the shop's frontend, cart, checkout, catalog database and Redis, with Prometheus scraping the node exporters.

![The shop and monitoring in the Kubernetes demo](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/whiteboard-kubernetes.webp)

**Dev containers:** Gitea and Woodpecker CI, the agents' BuildKit builds pushed to the registry, the sccache compiler cache, MinIO artifacts, and every dev container pushing to Gitea.

![The build farm in the Dev containers demo](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/whiteboard-dev-containers.webp)

The **Media suite** shows its requests, index searches, download queues, file imports and Prometheus scrapes. Its VPN routes are drawn in the factory and listed in [VPN tunnels](VPN-Gateways) rather than on the board: each per-app Gluetun runs inside its pod, so it has no card of its own.

Related: [Docker media lab](Docker-Media-Lab) · [Block builder](Block-Builder) · [Ports and shared disks](Ports-and-Shared-Disks)

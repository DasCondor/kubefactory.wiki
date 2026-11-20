# The Krew and Foreman

> Documentation snapshot from [README.md](https://github.com/DasCondor/kubefactory/blob/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/README.md) at commit [`20d7c81`](https://github.com/DasCondor/kubefactory/commit/20d7c81ccd79febe89ea1a9990c84d230ebbfffe). Check the [current source](https://github.com/DasCondor/kubefactory/blob/main/README.md) for updates.

### The Krew: operations center (key `K`)

Bob, Gauge and six more workers watch the cluster and report findings on one
board. Open it with `K`, from the pause menu, or at a worker's station past
Gauge's desk:

- **Sentinel (security)**: privileged containers, the Docker engine socket or
  host paths mounted, host network or process namespaces, explicit root,
  powerful added capabilities, and floating image tags.
- **Scout (network)**: Services that select no pods or have no ready pods,
  Services reachable from outside, and ports published on every address of
  the host.
- **Scrappy (cleanup)**: finished pods older than an hour and, after a scan
  you start, unused images and volumes no container is attached to.
- **Archie (storage)**: databases, brokers, registries, metrics stores and
  caches that keep their data nowhere lasting (no volume, or only scratch
  space), and Docker data in volumes without a name. Archie only reports.
- **Forge (build)**: after a scan, images in use that exist only on this
  machine (built here, never pushed), and build cache no build is using. On
  Docker's containerd image store the engine does not record where an image
  came from, and Forge says so rather than guess.
- **Blueprint (architect)**: drift between what a workload's definition asks
  for and what runs: fewer ready replicas, or a Compose service with stopped
  containers. A rollout in progress is not drift: Blueprint waits two minutes.

Each finding shows its evidence, a proposed change and its risk. The Krew never
acts on its own: Sentinel and Scout only propose, and Scrappy's removals run
only when you press the approval button, through the same tier and read-only
checks as every other action. Unattached volumes are reported but never
offered for removal. A finding moves to **Resolved** only when the next state
shows the condition is gone. Findings in system namespaces are lowered one
level. The board exports to Markdown or JSON in the log folder. Demo findings
are marked **SIMULATED**.

#### Sentinel's common fixes

Some findings are routine in a media or homelab stack. For these, Sentinel adds a
**Common fix** (in green) with a Compose and a Kubernetes example under the
general proposal. It still only proposes.

| Finding | Common fix |
| --- | --- |
| A VPN gateway (Gluetun) adds `NET_ADMIN` | Expected: the tunnel needs it. Keep it on the gateway container only; the apps sharing its network get none. The finding is lowered one level and its title says *expected for a VPN gateway*. |
| A VPN gateway mounts `/dev/net/tun` | Pass it as a device (`devices: [/dev/net/tun:/dev/net/tun]`), not a mounted folder. |
| A node exporter mounts host folders | Mount `/proc`, `/sys` and `/` read-only. |
| A media app mounts host folders | Mount only the folder it needs, with the library read-only for players. |
| Plex, Jellyfin or Emby on the host network | Publish the server port (Plex `32400`, Jellyfin `8096`) and set the server's own address. Keep host networking only if a TV must discover it on its own. |
| A floating image tag (`latest`) | Pin the version that runs now (LinuxServer images publish one per release) and let the image updater propose the next. |

`NET_ADMIN` on anything that is not a VPN gateway keeps its severity and the
general advice. The Markdown export includes the common fix.

![Sentinel's findings with a common fix and examples](https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/images/sentinel-common-fixes.webp)

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/krew-stations.webp" width="100%" alt="The Krew's stations">
<p align="center"><i>The Krew's stations past Gauge's desk.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/krew-stations-browser.webp" width="100%" alt="The same stations as the browser build draws them">
<p align="center"><i>The same stations as the browser build draws them.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/web-high.webp" width="100%" alt="The browser's High preset: the library models on the same renderer">
<p align="center"><i>The browser's High preset: the library models on the same renderer.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/krew-panel.webp" width="100%" alt="Sentinel's findings in the operations center">
<p align="center"><i>The Krew's board: every finding with its evidence, a proposed fix and its risk.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/krew-scrappy.webp" width="100%" alt="Scrappy's cleanup awaiting approval">
<p align="center"><i>Scrappy's cleanup waits for your approval.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/krew-second-row.webp" width="100%" alt="Archie, Forge and Blueprint in the second row">
<p align="center"><i>Archie, Forge and Blueprint in the second row.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/krew-roster.webp" width="100%" alt="All eight workers on the board">
<p align="center"><i>All eight workers on the board.</i></p>

### Foreman: incidents and plain-language questions (key `H`)

Foreman supervises the Krew from the operations desk at the end of its row
(or press `H`). With no AI at all, he correlates every worker's findings into
**incidents**, one per affected resource, with every worker that saw it and
the proposals already waiting for you, and writes the shift brief. That works
everywhere, including the browser demo, and exports to Markdown.

Optionally, choose an **AI provider** under **AI providers...**: a local
**Ollama** or **LM Studio**, **OpenAI**, **Claude**, or any OpenAI-compatible
endpoint. Then ask in plain words ("why is checkout failing?"). Foreman's figure
changes to that provider's model.

- The question goes out with a short, redacted summary of the world, which you
  can read first (**Show what is sent**). Passwords, tokens, keys and your home
  folder are stripped.
- A provider that is not on this computer gets nothing until you set
  **Cloud: ALLOWED** for it.
- The answer is shown as text. Any action it proposes is checked against a
  short list of tools (restart or scale a workload, remove a pod, cordon a
  node, run a Krew worker's proposal) and against what really exists. Anything
  else is refused and shown as refused. An accepted proposal is a button: it
  runs only when you press it, through the same tiers, read-only mode and
  confirmation as the tools.
- Keys are kept by the companion with Windows' per-user protection, never in
  the game's files or logs. If the provider stops answering, Foreman says so and
  offers the rules; he never switches to another provider by himself.

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/foreman-station.webp" width="100%" alt="Foreman's desk; his figure follows the chosen provider">
<p align="center"><i>Foreman's desk; his figure follows the chosen provider.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/foreman-answer.webp" width="100%" alt="An answer with one checked proposal and one refused (test provider, simulated world)">
<p align="center"><i>An answer with one checked proposal and one refused (test provider, simulated world).</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/foreman-providers.webp" width="100%" alt="Adding an AI provider">
<p align="center"><i>Adding an AI provider.</i></p>

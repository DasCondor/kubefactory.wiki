# Overview

> Documentation snapshot from [README.md](https://github.com/DasCondor/kubefactory/blob/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/README.md) at commit [`20d7c81`](https://github.com/DasCondor/kubefactory/commit/20d7c81ccd79febe89ea1a9990c84d230ebbfffe). Check the [current source](https://github.com/DasCondor/kubefactory/blob/main/README.md) for updates.

## ✨ Why use it

- 🛠️ **It manages the real thing.** Every action goes to your cluster with your own kubeconfig, or to your own `docker`, as you: logs, events, rolling restarts, scaling, cordon and drain, deleting pods and workloads, deploying and removing complete stacks. Nothing sits in between and no credentials are stored.
- 🏠 **Made for your own gear.** Point it at a homelab cluster, a cloud cluster, Docker on your PC or several Docker hosts, or your Komodo servers. Compose projects show up as namespaces, and Porter deploys ready-made stacks: a media server, a monitoring dashboard, WordPress, databases.
- 🔒 **Look without handing over root.** Other Docker hosts open read-only, a ready-made proxy makes each host refuse changes on its own, and Komodo connections only ever read.
- 🗺️ **See the whole cluster at a glance.** Nodes are platforms, pods are machines, services are pipelines into them. A failing pod throws a red light column you can see from anywhere.
- 🔧 **Six tools, five tiers.** From a harmless scanner to the Mk.5 Demolisher. Stronger actions take a longer hold, and the worst ones make you type the target's name.
- 👴 **Bob, the pod fixer.** An old hand with a repair stand, a live fix list, a diagnosis for every failure, and a zinger for every operator.
- 🤖 **The Krew watches for you.** Sentinel (security), Scout (network), Scrappy (cleanup), Archie (storage), Forge (build), Blueprint (drift) and Gauge (resources) report findings with evidence, a proposed fix and its risk. Nothing changes until you approve it.
- 🧑‍✈️ **Foreman, with or without AI.** He groups the Krew's findings into incidents with no AI at all; add Ollama, LM Studio, OpenAI, Claude or your own endpoint to ask in plain words. What an AI proposes is checked and still needs your approval.
- 🤖 **Porter, the dock worker.** Asks what you want built and cranes a complete app setup onto the cluster.
- 🧯 **Guard rails on the dangerous parts.** Read-only mode, tool tiers, hold-to-confirm, typed confirmation for the worst actions, and an audit log of everything you do.
- 👥 **Use it as a team.** Colleagues on the same cluster show up as avatars, each held to the tool tier the admin allows. Or run one KubeFactory **server** and let everyone connect to it with a token, holding no credentials of their own.
- 🧩 **Extend it.** Backend plugins add new kinds of sources in any language; they run only once you trust them.
- ⚙️ **Play it your way.** Rebind every key, use a controller, set the field of view and interface size, and pick a colour-blind palette, all in the game. A minimap shows where everything is.
- 🧪 **Try it safely first.** Four simulated demo worlds let you use every tool without touching anything real.
- 📺 **Screens that show the real thing.** Each machine's screen steps through its application's own page, its metrics, its log and its storage. Click it to open it full size.
- 💻 **Windows, Linux, macOS and the browser.** Built with Godot 4.3. Every release package carries a checksum and a signed record of how it was built.

## 📸 A quick tour

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/overview.webp" width="100%" alt="Overview of a simulated cluster with an alarm beam over a failing pod">
<p align="center"><i>Nodes are platforms, pods are machines; a red beam marks a failing pod from anywhere in the yard.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/machines.webp" width="100%" alt="A database machine: type plate, the pod's real name with its icon, and its screen">
<p align="center"><i>Every machine says what it is: a type plate, the real pod name with an icon for what it runs, and a screen.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/screens.webp" width="100%" alt="One screen stepping through dashboard, metrics, logs and storage">
<p align="center"><i>One screen, four views: dashboard, metrics, logs and storage. <code>R</code> steps through them.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/storage.webp" width="100%" alt="A machine with its storage door open and the file browser beside it">
<p align="center"><i>Open a machine's door (<code>F</code>) to browse its volumes, read-only.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/tools.webp" width="100%" alt="The six handheld tools, each with its own display">
<p align="center"><i>Six tools, five tiers. Each one's display shows what it is pointed at and what the trigger would do.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/confirm.webp" width="100%" alt="Typed confirmation before deleting a workload">
<p align="center"><i>The strongest actions make you type the target's name.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/connect.webp" width="100%" alt="The connection wizard listing kubeconfig contexts">
<p align="center"><i>Connect with a kubeconfig, no <code>kubectl</code> needed.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/datapad.webp" width="100%" alt="The datapad showing cluster warning events as a ledger">
<p align="center"><i>The datapad: pod logs, cluster events and the audit ledger.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/demos.webp" width="100%" alt="The demo chooser">
<p align="center"><i>Four simulated demo worlds to try everything safely.</i></p>

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/demo-media.webp" width="100%" alt="The media suite demo: Plex, the arr apps and Grafana all running">
<p align="center"><i>The media suite world: Plex, Sonarr, Radarr, Jackett and friends, all healthy.</i></p>

## 📱 On a phone or tablet (browser demo)

The browser demo has touch controls. They switch on by themselves on a phone or
tablet; a desktop browser with a mouse and keyboard keeps the desktop controls.
Menus fill the screen and scroll; on a phone held upright they are drawn
sideways, so turn the phone to read them.

| Control | What it does |
|---|---|
| Left thumb joystick | move and strafe |
| Drag anywhere else | look around |
| **ACTION** | whatever the crosshair offers: open screen, inspect, logs, build. Hold it for a tool's action |
| **JUMP** | jump; twice quickly for the hoverpack |
| **AIM** | turn to the nearest machine ahead |
| Bottom bar | Scanner, Datapad, Build Gun, All tools |
| **MENU** | the game menu: touch controls on/off, look sensitivity |

Landscape is the comfortable way to play; portrait works too. Choosing a tool
never uses it, and the strong tools keep their hold and typed confirmation.
Add `?touch=1` to the address to force the controls on, `?touch=0` to keep
them off on a laptop with a touch screen. The browser demo is the simulation
only, and says so on screen the whole time.

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/docs/mobile.webp" width="100%" alt="Touch controls in landscape and portrait, and a machine's screen opened full size">

Checked at phone and tablet sizes; the latest menu changes have not yet been
tried on a real iPhone or Android phone. See
[Known limitations](https://github.com/DasCondor/kubefactory/wiki/Known-Limitations).

## 🔒 Security

KubeFactory needs no server, account or credentials of its own: it uses your
kubeconfig and your `docker`, as you (server mode is optional, see
[SERVER](https://github.com/DasCondor/kubefactory/wiki/Server-Mode)). (A kubeconfig you paste into the wizard is
saved in your user folder; nothing else is kept.) Your cluster permissions are the security boundary; the
in-game tiers and confirmations are guard rails. App lists are treated as
untrusted input. See [SECURITY.md](https://github.com/DasCondor/kubefactory/wiki/Security) for the details and for how to
report a problem.

## 📄 License

MIT, see [LICENSE](https://github.com/DasCondor/kubefactory/blob/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/LICENSE). KubeFactory is built with the Godot Engine (MIT);
notices for it and for the third-party names used are in
[THIRDPARTY.md](https://github.com/DasCondor/kubefactory/wiki/Third-Party-Notices). KubeFactory is an independent project and is
not affiliated with Kubernetes, Portainer, Docker or any cloud provider.

## ☕ Support development

<p align="center">
  <img src="https://raw.githubusercontent.com/DasCondor/kubefactory/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/.github/dascondor-logo.png" alt="DasCondor logo" width="64" height="64"><br>
  If this project was useful to you, you can <a href="https://buymeacoffee.com/dascondor">buy me a coffee</a> to support future work. Contributions are voluntary.
</p>

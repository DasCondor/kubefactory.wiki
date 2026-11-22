<div align="center">
<img src="https://raw.githubusercontent.com/wiki/DasCondor/kubefactory/kubefactory-logo.png" alt="KubeFactory logo" width="160">
</div>

# KubeFactory wiki

KubeFactory turns Kubernetes pods and Docker containers into machines you can inspect in a first-person factory. The [browser demo](https://dascondor.github.io/kubefactory/) uses simulated clusters. The screenshots and recordings below come from the media demo in this build.

![VPN pipes entering the factory side of the Internet Output station](https://raw.githubusercontent.com/DasCondor/kubefactory/main/docs/wiki/media/vpn-inputs.webp)

| Start here | What you can follow |
| --- | --- |
| [Media demo](https://github.com/DasCondor/kubefactory/wiki/Media-Demo) | Plex and Jellyfin, app dashboards, failed ports, downloads, and libraries |
| [VPN gateways](https://github.com/DasCondor/kubefactory/wiki/VPN-Gateways) | One VPN per app or a shared gateway, from the first pipe to the WWW outlet |
| [Ports and shared disks](https://github.com/DasCondor/kubefactory/wiki/Ports-and-Shared-Disks) | Configured ports, backend readiness, and every container on a shared volume |
| [Mobile demo](https://github.com/DasCondor/kubefactory/wiki/Mobile-Demo) | Touch controls and switching between portrait and landscape |
| [Connection whiteboard](https://github.com/DasCondor/kubefactory/wiki/Connection-Whiteboard) | Every container and connection as an isometric diagram, in 2D or as cards, in every demo world |
| [Clean slate](https://github.com/DasCondor/kubefactory/wiki/Clean-Slate) | Set up a Docker host or a Kubernetes cluster (Docker Desktop, kind or k3s) from nothing |
| [Host service](https://github.com/DasCondor/kubefactory/wiki/Host-Service) | Keep a KubeFactory server running for a team, online while Docker or Kubernetes restart |
| [Docker media lab](https://github.com/DasCondor/kubefactory/wiki/Docker-Media-Lab) | Plex, Seerr and reporting on Docker, a VPN gatherer on one or two hosts, file sync |
| [Block builder](https://github.com/DasCondor/kubefactory/wiki/Block-Builder) | Plan a setup as blocks and routes, then export it as Compose or Kubernetes YAML |


The visual guides cover the development build. See [Releases](https://github.com/DasCondor/kubefactory/releases) for versioned builds and the [changelog](Changelog) for verification status.

## Start here

- [Overview](Overview) - features, screenshots and mobile controls.
- [Getting started](Getting-Started) - demo worlds, downloads, installation, editions and running from source.
- [Connections](Connections) - Kubernetes, Docker, Komodo, servers and plugins.
- [Clean slate](Clean-Slate) - no Docker or cluster yet? Set one up with an install script.
- [Factory and controls](Factory-and-Controls) - the world, tools, settings and graphics.

## Use KubeFactory

- [Storage and machine screens](Storage-and-Machine-Screens) and [LiveView](LiveView).
- [The Krew and Foreman](Krew-and-Foreman) - findings, incidents and optional AI.
- [Porter and Bob](Porter-and-Bob) - deployments and diagnostics.
- [VPN gateways](VPN-Gateways) - visualizing VPN tunnels and their limits.
- [Connection whiteboard](Connection-Whiteboard), [Docker media lab](Docker-Media-Lab) and [Block builder](Block-Builder) - trace, explore and plan setups.
- [Text editor](Text-Editor) - edit configuration and view container files.
- [Logs](Logs), [teams](Teams), [server mode](Server-Mode), the [host service](Host-Service) and [Docker hosts](Docker-Hosts).
- [Security](Security) and [known limitations](Known-Limitations) - read before connecting real infrastructure.

## Develop and contribute

- [Contributing](Contributing) and [contributors](Contributors).
- [Development guide](Development-Guide), [architecture](Architecture) and [backend plugins](Backend-Plugins).
- [Code signing](Code-Signing) - release signing status and setup.
- [Changelog](Changelog) - release history and known verification gaps.
- [Documentation index](Documentation-Index) and the navigation sidebar list the detailed guides and project status pages.

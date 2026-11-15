# VPN gateways

> Documentation snapshot from [README.md](https://github.com/DasCondor/kubefactory/blob/a7a1dc61fe5ec86adb791d20dfc92c00686fcda3/README.md) at commit [`a7a1dc6`](https://github.com/DasCondor/kubefactory/commit/a7a1dc61fe5ec86adb791d20dfc92c00686fcda3). Check the [current source](https://github.com/DasCondor/kubefactory/blob/main/README.md) for updates.

> See [VPN gateway limitations](https://github.com/DasCondor/kubefactory/wiki/Known-Limitations#vpn-gateways) before relying on this feature; KubeFactory does not test for leaks.

### VPN gateways: both sides of the tunnel

A VPN container (Gluetun) shows what it changes. A tunnel rises from its
machine with two signs: **INSIDE**, by the machine, its addresses on your
network and the containers whose traffic it carries; **OUTSIDE**, at the top
of the tunnel, the address the internet sees, with the provider, the VPN type
and the server countries. On Docker every container that uses Gluetun's
network (`network_mode: service:gluetun`) gets a line into it, and its panel
says it has no network of its own. The same two sides are in the machine's
panel under **NETWORK**.

The outside address is the one Gluetun records itself (`/tmp/gluetun/ip`),
read with the container's own `head` at most once a minute: KubeFactory makes
no call to the internet to find it. Of Gluetun's settings only the provider,
type and countries are read; its keys and passwords never are.

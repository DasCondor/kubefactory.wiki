# Teams

> Documentation snapshot from [README.md](https://github.com/DasCondor/kubefactory/blob/a7a1dc61fe5ec86adb791d20dfc92c00686fcda3/README.md) at commit [`a7a1dc6`](https://github.com/DasCondor/kubefactory/commit/a7a1dc61fe5ec86adb791d20dfc92c00686fcda3). Check the [current source](https://github.com/DasCondor/kubefactory/blob/main/README.md) for updates.

## 👥 Teams (multi-user)

Two ways to share a cluster: everyone connects with their own login (below),
or one person runs a **KubeFactory server** and everyone connects to it with a
token, holding no cluster credential at all ([docs/SERVER.md](https://github.com/DasCondor/kubefactory/wiki/Server-Mode)).

Several people can work on the same cluster at once, each with their own login.
They see each other as avatars, share an action feed, and are held to a tool-tier
policy the cluster admin sets. Limited accounts work: a namespace-only user sees
that namespace, and tools they have no permission for are locked. Mk.5 actions
require typing the target's name. See **[ADMIN.md](https://github.com/DasCondor/kubefactory/wiki/Administration)** for setup; `tools\dev-users.ps1`
creates two test logins on the dev cluster so you can try it in three windows.
`tools\package.ps1` builds a zip to hand out.

<img src="https://raw.githubusercontent.com/DasCondor/kubefactory/a7a1dc61fe5ec86adb791d20dfc92c00686fcda3/docs/multiuser.webp" width="100%" alt="Two other players shown as robot avatars">
<p align="center"><i>Other people on the cluster appear as avatars.</i></p>

# LiveView

> Documentation snapshot from [README.md](https://github.com/DasCondor/kubefactory/blob/20d7c81ccd79febe89ea1a9990c84d230ebbfffe/README.md) at commit [`20d7c81`](https://github.com/DasCondor/kubefactory/commit/20d7c81ccd79febe89ea1a9990c84d230ebbfffe). Check the [current source](https://github.com/DasCondor/kubefactory/blob/main/README.md) for updates.

## 📺 LiveView: the application's own page (key `V`)

Press `V` anywhere for the LiveView list, or on a machine to open that
machine's screen. From there a running application's web page goes on the
machine's screen or opens in a window. It is the real page: your mouse and keyboard work, so
you can use Grafana, Portainer or Sonarr from inside the factory.

- Docker: published ports are offered straight away.
- Kubernetes: Services are offered and reached through a private port-forward
  on this computer only.
- Simulated worlds have no real application behind them, so LiveView has no
  page to open there. Instead, the demo's Grafana machines show a dashboard of
  the simulated cluster's own figures, and its Plex and Tautulli machines show
  simulated streams. Each has two views you can switch between when it is open
  full size. Every such screen carries a SIMULATED banner, and none of it
  appears on a real cluster.

### Grafana and Tautulli

LiveView > **Grafana and Tautulli...** points KubeFactory at ones you already
run (any address, including one behind a reverse-proxy sub-path).

- **Grafana:** search your dashboards, pick a whole dashboard or one panel,
  set its time range and variables, and it opens as the real Grafana page.
  You sign in yourself in that page. An optional service-account token
  (Viewer) is used only to list dashboards and panels.
- **Tautulli:** current Plex activity as totals (streams, direct play, direct
  stream, transcodes, bandwidth), in a panel or pinned to the screen of your
  Plex or Tautulli machine. It reads no user, address or title, and it cannot
  stop a stream or change anything. A figure Tautulli does not report shows as
  "unavailable", never as 0.
- **Tokens** go to the companion once, are sealed with Windows' own per-user
  protection, and are never shown again, sent to the game, or put in a link.

Verified against real Grafana OSS 10.4.10, 11.2.0, 12.3.0 and 13.0.0, and a
real Tautulli 2.19.1 (without a Plex server, so real stream counts are not yet
tested). See [docs/KNOWN_LIMITATIONS.md](https://github.com/DasCondor/kubefactory/wiki/Known-Limitations).

The page is drawn by the Edge or Chrome already on your computer, in a private
profile that is deleted when you close the display. Links to other hosts are
blocked. Up to four displays run at once; ones you walk away from slow down.

The files next to the exe are yours to edit: `policy.json`, `catalogs.json`,
`log-providers.json`, `portainer.json`, `bob.json` and the app setups in `apps\`.
(Running from source, the same files are in `config\`.)
Per-user settings, audit logs and saved logs live in
`%APPDATA%\Godot\app_userdata\KubeFactory`.

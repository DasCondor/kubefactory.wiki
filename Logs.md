# Logs

> Documentation snapshot from [README.md](https://github.com/DasCondor/kubefactory/blob/a7a1dc61fe5ec86adb791d20dfc92c00686fcda3/README.md) at commit [`a7a1dc6`](https://github.com/DasCondor/kubefactory/commit/a7a1dc61fe5ec86adb791d20dfc92c00686fcda3). Check the [current source](https://github.com/DasCondor/kubefactory/blob/main/README.md) for updates.

## 📜 Logs

The datapad (L) has three ledgers: pod logs, cluster events, and an audit trail
of everything done through the game. The audit trail and saved logs are written
to `%APPDATA%\Godot\app_userdata\KubeFactory\logs`.

Pod logs can come from several providers; pick one on the datapad. Configure
them in `log-providers.json`:

| Provider | Needs |
|---|---|
| Kubernetes API | nothing |
| Grafana Loki | `loki.url` (optionally `query`, `tenant`, `user`) |
| AWS CloudWatch | aws CLI; `cloudwatch.log_group` (guessed for EKS Container Insights) |
| Azure Monitor | az CLI; `azure.workspace_id` (ContainerLogV2) |
| Google Cloud Logging | gcloud CLI |

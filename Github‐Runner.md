# GitHub Runner Add-on

Runs a self-hosted GitHub Actions runner on your HA device — useful for triggering local deployments without exposing SSH.

---

## ⚙️ Configuration

| Option | Description | Example |
|---|---|---|
| `repo_url` | Your GitHub repository URL | `https://github.com/you/repo` |
| `runner_token` | Token from GitHub → Settings → Actions → Runners | `AABCDEF...` |
| `runner_name` | Friendly name for this runner | `ha-runner` |

> ⚠️ Runner tokens expire after 1 hour — generate one right before starting.

---

## 🚀 Installation
1. Go to your GitHub repo → **Settings → Actions → Runners → New self-hosted runner**
2. Copy the token shown
3. Install the add-on, paste `repo_url` and `runner_token`, and start
4. The runner should appear as **Idle** in GitHub within seconds

---

## 🩺 Troubleshooting
- **Offline** — token may have expired; regenerate and restart
- **Jobs don't trigger** — ensure your workflow uses `runs-on: self-hosted`

---
[Back to Home](Home)
# Unpackerr Add-on

Runs [Unpackerr](https://github.com/Unpackerr/unpackerr) as an HA add-on. Automatically extracts `.rar`/`.zip` archives so Sonarr, Radarr, Lidarr, and Readarr can import them without manual intervention.

---

## 📋 Requirements
- At least one supported media manager (Sonarr, Radarr, Lidarr, Readarr)
- Shared media volumes accessible from HA

---

## ⚙️ Configuration

```toml
[sonarr]
  url = "http://<sonarr-ip>:8989"
  api_key = "your_sonarr_api_key"
  paths = ["/media/downloads"]

[radarr]
  url = "http://<radarr-ip>:7878"
  api_key = "your_radarr_api_key"
  paths = ["/media/downloads"]
```

---

## 🩺 Troubleshooting
- **Not extracting** — check `api_key`, `url`, and `paths` values
- **Permission denied** — ensure the container has write access to your download directory

---
[Back to Home](Home)
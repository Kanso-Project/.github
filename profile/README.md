<div align="center">
  <img src="../images/logo_transparent.png" alt="Kanso-Project Kodi Addons" width="520" />
  <p><em>Simplicity, structural clarity, and lightweight architecture for Kodi 21 (Omega) &amp; Kodi 22 (Piers) media centers.</em></p>

  <a href="https://kanso-project.github.io">Kodi Repo &amp; File Manager Source</a> •
  <a href="https://github.com/Kanso-Project/plugin.video.kanso">Kanso Video Add-on</a> •
  <a href="https://github.com/Kanso-Project/database.anime.kanso">Anime Mapping DB</a> •
  <a href="https://github.com/Kanso-Project/development.kanso">Development &amp; Contributor Guide</a> •
  <a href="https://github.com/orgs/Kanso-Project/repositories">All Repositories</a>
</div>

---

### Overview

**Kanso-Project** develops clean, high-performance Kodi add-ons and utilities built around the principle of *Kanso* (簡素) — eliminating clutter and non-essential overhead across low-RAM Android TV devices and desktop Kodi setups.

### Multi-Channel Repository Architecture (`v2.0.0` · SHA-256 Verified)

`repository.kanso` routes Kodi clients automatically to the matching gzip-compressed, SHA-256-verified channel on `https://kanso-project.github.io/`:

| Repository | Channel(s) | Type | Description |
| :--- | :---: | :--- | :--- |
| **[repository.kanso](https://github.com/Kanso-Project/repository.kanso)** | `repo` | Kodi Repository | Multi-channel repository installer (`v2.0.0`) with SHA-256 verification |
| **[resource.images.studios.kanso.coloured](https://github.com/Kanso-Project/resource.images.studios.kanso.coloured)** | `repo` | Resource Pack | Coloured anime production studio logos |
| **[resource.images.studios.kanso.white](https://github.com/Kanso-Project/resource.images.studios.kanso.white)** | `repo` | Resource Pack | Monochrome white anime production studio logos |
| **[plugin.video.kanso](https://github.com/Kanso-Project/plugin.video.kanso)** | `omega` · `piers` | Video Add-on | Flagship anime streaming, Discover Hub, SmartPlay &amp; multi-tracker watchlist add-on |
| **[plugin.autowidget.kanso](https://github.com/Kanso-Project/plugin.autowidget.kanso)** | `omega` · `piers` | Widget Engine | Auto-refreshing dynamic widget helper for Kodi skins and Kanso hubs |
| **[service.kanso](https://github.com/Kanso-Project/service.kanso)** | `omega` · `piers` | Service + Module | Background sync/OAuth daemon and shared `kanso_service` runtime primitives |
| **[service.scraper.kanso](https://github.com/Kanso-Project/service.scraper.kanso)** | `omega` · `piers` | Scraper Service | Standalone 6-Torrent + 5-Embed anime scraper module &amp; optional `:5124` HTTP API |
| **[context.kanso](https://github.com/Kanso-Project/context.kanso)** | `omega` · `piers` | Context Menu | Widget-aware context menu actions for skins and `MyVideoNav` |
| **[service.subtitles.kanso](https://github.com/Kanso-Project/service.subtitles.kanso)** | `omega` · `piers` | Subtitle Service | Native VideoOSD subtitle provider bridge (8 providers) |
| **[metadata.anime.kanso](https://github.com/Kanso-Project/metadata.anime.kanso)** | `omega` · `piers` | Metadata Scraper | Kodi library TV show, episode &amp; movie anime scraper (`v2.1.0`) — Alpha Phase |
| **[service.kanso.megacloud](https://github.com/Kanso-Project/service.kanso.megacloud)** | `omega` · `piers` | Service + Module | Dual-mode MegaCloud/Rabbitstream decryptor (`kanso_megacloud` module + optional `:4000` HTTP solver) |
| **[service.kanso.flaresolverr](https://github.com/Kanso-Project/service.kanso.flaresolverr)** | `omega` | Solver Service | Experimental Linux-only headless FlareSolverr Proof of Concept. Available for reference, NOT RECOMMENDED FOR PRODUCTION USE |
| **[database.anime.kanso](https://github.com/Kanso-Project/database.anime.kanso)** | Releases | Data Pipeline | Automated 14-source anime ID mapping &amp; slim `v2.9` metadata SQLite DB releases |
| **[development.kanso](https://github.com/Kanso-Project/development.kanso)** | Governance | Dev &amp; Tooling | Public workspace standards, cross-repo docs, bootstrap/verification scripts, plans &amp; shared skills |

### Contributor Quickstart

Bootstrap the full multi-repository workspace with the public **[development.kanso](https://github.com/Kanso-Project/development.kanso#contributor-quickstart)** repo:

```bash
mkdir Kanso-Project && cd Kanso-Project
git clone https://github.com/Kanso-Project/development.kanso.git
python3 development.kanso/scripts/setup_workspace.py --clone-all
```

### Kodi File Manager Installation

1. Open **Kodi** → **Settings** (gear icon) → **File Manager** → **Add source**.
2. Enter **`https://kanso-project.github.io/`** and name it **`kanso`**.
3. Go to **Settings** → **Add-ons** → **Install from zip file** → **`kanso`** → **`repository.kanso-2.0.0.zip`**.
4. Select **Install from repository** → **Kanso Project Repository**.

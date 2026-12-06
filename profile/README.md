<div align="center">
  <img src="../images/logo_transparent.png" alt="Kanso-Project Kodi Addons" width="520" />
  <p><em>Simplicity, structural clarity, and lightweight architecture for Kodi 20 / 21 / 22 media centers.</em></p>

  <a href="https://kanso-project.github.io">Kodi Repo & File Manager Source</a> •
  <a href="https://github.com/Kanso-Project/plugin.video.kanso">Kanso Video Add-on</a> •
  <a href="https://github.com/Kanso-Project/database.anime.kanso">Anime Mapping DB</a> •
  <a href="https://github.com/orgs/Kanso-Project/repositories">All Repositories</a>
</div>

---

### Overview

**Kanso-Project** develops clean, high-performance Kodi add-ons and utilities built around the principle of *Kanso* (簡素) — eliminating clutter and non-essential overhead across Android TV (1GB RAM) and desktop Kodi setups.

### Repositories (`v1.0.0`)

| Repository | Type | Description |
|---|---|---|
| **[repository.kanso](https://github.com/Kanso-Project/repository.kanso)** | Kodi Repository | Official repository installer pointing to `https://kanso-project.github.io/` |
| **[plugin.video.kanso](https://github.com/Kanso-Project/plugin.video.kanso)** | Video Add-on | Flagship anime streaming, SmartPlay & multi-tracker watchlist add-on |
| **[service.kanso](https://github.com/Kanso-Project/service.kanso)** | Service + Module | Background sync/OAuth daemon and shared `kanso_service` runtime primitives |
| **[context.kanso](https://github.com/Kanso-Project/context.kanso)** | Context Menu | Widget-aware context menu actions for skins and `MyVideoNav` |
| **[service.subtitles.kanso](https://github.com/Kanso-Project/service.subtitles.kanso)** | Subtitle Service | Native VideoOSD subtitle provider bridge |
| **[metadata.anime.kanso](https://github.com/Kanso-Project/metadata.anime.kanso)** | Metadata Scraper | Kodi library TV/movie anime scraper & S01E01 filename standardizer |
| **[service.kanso.megacloud](https://github.com/Kanso-Project/service.kanso.megacloud)** | Solver Service | Local Megacloud/Vidcloud HTTP solver (`:4000`) |
| **[service.kanso.flaresolverr](https://github.com/Kanso-Project/service.kanso.flaresolverr)** | Solver Service | Local headless FlareSolverr service for Cloudflare challenges |
| **[resource.images.studios.kanso.coloured](https://github.com/Kanso-Project/resource.images.studios.kanso.coloured)** | Resource Pack | Coloured anime production studio logos |
| **[resource.images.studios.kanso.white](https://github.com/Kanso-Project/resource.images.studios.kanso.white)** | Resource Pack | Monochrome white anime production studio logos |
| **[database.anime.kanso](https://github.com/Kanso-Project/database.anime.kanso)** | Data Pipeline | Automated 14-source anime ID mapping & metadata SQLite DB releases |

### Kodi File Manager Installation

1. Open **Kodi** → **Settings** (gear icon) → **File Manager** → **Add source**.
2. Enter **`https://kanso-project.github.io/`** and name it **`kanso`**.
3. Go to **Settings** → **Add-ons** → **Install from zip file** → **`kanso`** → **`repository.kanso-1.0.0.zip`**.
4. Select **Install from repository** → **Kanso Project Repository**.

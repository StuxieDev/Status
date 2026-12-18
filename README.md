<p align="center">
  <img src="https://projects.stuxie.dev/assets/img/projects/stuxiedev-status-icon.png" height="100" alt="StuxieDev Status icon">
</p>

# StuxieDev Status

### *Live status of StuxieDev's websites and projects, powered by [GitHup](https://githup.stux.group).*

**Status page:** [status.stuxie.dev](https://status.stuxie.dev)

<!-- A live badge: reads the overall status straight from data/summary.json. -->
[![StuxieDev status](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FStuxieDev%2FStatus%2Fmain%2Fdata%2Fsummary.json&query=%24.status&label=status&style=for-the-badge)](https://status.stuxie.dev)

## Current status

Updated by GitHup whenever the status page is rebuilt (hourly, and when a status changes).

<!-- githup:start -->
<!-- This table is written by GitHup (https://github.com/StuxGroup/GitHup); edits here are overwritten. -->

**All systems operational** · [Live status page](https://status.stuxie.dev/)

| Group | Monitor | Status | Uptime (24 h) | Uptime (7 d) | Uptime (30 d) | Response time (24 h) |
| ----- | ------- | ------ | ------------- | ------------ | ------------- | -------------------- |
| | [StuxieDev](https://stuxie.dev/) | Up | 100.00% | 100.00% | 99.12% | 945 ms |
| | [StuxieDev Media CDN](https://global.media.stuxie.dev/icon.png) | Up | 100.00% | 100.00% | 100.00% | 260 ms |
| | [StuxieDev Links](https://links.stuxie.dev/) | Up | 100.00% | 100.00% | 99.29% | 314 ms |
| | [StuxieDev Social](https://social.stuxie.dev/) | Up | 100.00% | 100.00% | 100.00% | 1047 ms |
| | [Get your own Kat](https://kat.stuxie.dev/kat.js) | Up | 100.00% | 100.00% | 99.29% | 195 ms |
| Projects | [Projects](https://projects.stuxie.dev/) | Up | 100.00% | 100.00% | 100.00% | 174 ms |
| Projects | [TIGHC](https://tighc.stuxie.dev/) | Up | 100.00% | 100.00% | 100.00% | 184 ms |
| Projects | [TS4RLS](https://ts4rls.stuxie.dev/) | Up | 100.00% | 100.00% | 100.00% | 143 ms |
| Projects | [TWRAR](https://twrar.stuxie.dev/) | Up | 100.00% | 100.00% | 100.00% | 163 ms |
| Projects | [SNAIRK](https://snairk.stuxie.dev/) | Up | 100.00% | 100.00% | 100.00% | 167 ms |
| Projects | [Fluxer.Music](https://fluxer.music/api/health) | Up | 100.00% | 100.00% | 100.00% | 926 ms |
| Projects | [Setup.Fluxer.Now](https://setup.fluxer.now/api/health) | Up | 100.00% | 100.00% | 100.00% | 898 ms |
| Projects | [Fluxer.Life](https://fluxer.life/api/health) | Up | 100.00% | 100.00% | 100.00% | 772 ms |
| Projects | [Fluxer.Dad](https://fluxer.dad/api/health) | Up | 100.00% | 100.00% | 100.00% | 837 ms |
| Projects | [Stoots Website](https://stoots.stuxie.dev/api/health) | Up | 100.00% | 100.00% | 100.00% | 737 ms |
| Projects | [Stoots Docs](https://docs.stoots.stuxie.dev/) | Up | 100.00% | 100.00% | 100.00% | 160 ms |
| StuxieDev Archives | [archives.stuxie.dev](https://archives.stuxie.dev/) | Up | 100.00% | 100.00% | 99.29% | 530 ms |
| StuxieDev Archives | [archives.stuxiedev.com](https://archives.stuxiedev.com/) | Up | 100.00% | 100.00% | 99.29% | 632 ms |
| StuxieDev Archives | [RoboStux v1](https://v1.robo.st/) | Up | 100.00% | 100.00% | 100.00% | 742 ms |
| StuxieDev Archives | [RoboStux v2](https://v2.robo.st/) | Up | 100.00% | 100.00% | 100.00% | 819 ms |
| StuxieDev Archives | [RoboStux v3](https://v3.robo.st/) | Up | 100.00% | 100.00% | 100.00% | 751 ms |
<!-- githup:end -->

## What's monitored

Regularly, GitHup checks each monitor in [`.githup.yml`](.githup.yml). The workflow asks GitHub for a check every 5 minutes, but GitHub runs scheduled workflows best-effort and often less often, so the status page shows the real rhythm it measured ("checked about every … (last 24 h)"). When a run starts late, it checks up to 4 times, 5 minutes apart, to fill the gap:

- **StuxieDev**, the **StuxieDev media CDN**, **StuxieDev Links** and **StuxieDev Social**, at the top of the page
- **Projects:** the projects hub (projects.stuxie.dev), TIGHC, TS4RLS, TWRAR, SNAIRK, Fluxer.Music, Setup.Fluxer.Now, Fluxer.Life, Fluxer.Dad, the Stoots website and the Stoots docs
- **StuxieDev Archives:** archives.stuxie.dev and archives.stuxiedev.com. The archived RoboStux websites
  (v1, v2 and v3.robo.st) are monitored by [RoboStux's own status page](https://status.robo.st), not here
- **Related:** links to [RoboStux](https://robo.st) and [its own status page](https://status.robo.st). They are plain links, not monitored here, and are left out of the table above

To add a site, add a monitor to the right group there (or a new group). A group can also hold `links:` instead of monitors, for sites that should be listed but not checked.

When a site goes down, GitHup opens an Issue on this repository (labelled `githup`,
`incident`, `status` and the monitor's slug) and closes it with the downtime when it recovers.
To announce planned maintenance, open an Issue yourself with the `githup` and `incident` labels
(plus the monitor's slug to link it); it shows on the status page.

## How it works

- **`.github/workflows/status.yml`** runs a GitHup `check` on a 5-minute schedule, which GitHub runs best-effort (with `fill-gaps`, up to 4 checks when a run starts late) and commits the
  results to `data/` as `github-actions[bot]`. When a status changes, hourly, and on pushes, it
  builds the GitHup status page into `_site` (with `site-dir`), and deploys it with `actions/deploy-pages`.
- **`site.icons: icons` in `.githup.yml`** makes GitHup use the icons in `icons/` (the bi-ring avatar with a status
  jewel) for `/favicon.ico`, the apple-touch-icon and the web manifest, instead of its default heartbeat.
- **`legal:` in `.githup.yml`** makes GitHup generate the **Boring Legal Stuff** hub at `/legal/`
  with its six sub-pages, a themed `404.html`, a `/sitemap/` page, `sitemap.xml` and `robots.txt`
  (the base URL is `site.url`). Nothing is hand-made, and the footer shows only
  **Powered by GitHup**. This repo's own `CHANGELOG.md` and `VERSION.md` are for this repo only.
- **`data/`** is the monitoring history, created by the first check. Don't edit it by hand.
- **The status table above** is written by GitHup's `readme` mode between the
  `<!-- githup:start -->` and `<!-- githup:end -->` markers. Don't edit inside them.

## Local development

```bash
./dev-server.sh                 # or dev-server.bat on Windows; add a port as the last argument
./dev-server.sh --no-dev-mode   # production rendering
./dev-server.sh --lan           # also open it from a phone on your local network
```

`dev-server` generates 90 days of example data, builds the status page into `.dev/public` with
`DEV_MODE` on, with its legal pages, 404 and sitemap, and serves it at
`http://127.0.0.1:8000`. It uses GitHup from `$GITHUP_PATH`, a sibling `../GitHup` checkout, or
a fresh clone in `.dev/GitHup`. Pass `--lan` to open it on a phone or another device on your local network: the server
then listens on every interface instead of 127.0.0.1 only, and prints the addresses to open (usually the 192.168.x.x
one; allow Python through the firewall if asked).

## Hosting

GitHub Pages, deployed by Actions (**Settings → Pages → Source: GitHub Actions**), with the custom
domain `status.stuxie.dev` set in the Pages settings. DNS: a `CNAME` record for `status` pointing
at `stuxiedev.github.io`. The repository is public, so the page's live refresh can read
`data/summary.json` straight from GitHub.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Versioning

This project uses [Date Versioning](https://datevers.ing): each release is numbered by its UTC release date as `YY.MM.DD` (for example `26.10.23`), with `-1`, `-2`… for later releases the same day. See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

Work and releases happen on the `test` branch. Changes reach `staging` and then `main` (live) only through pull requests: `test` → `staging` → `main`. See [CONTRIBUTING.md](CONTRIBUTING.md) for the release steps.

## License

&copy; 2026 StuxieDev. All rights reserved. This repository is not licensed for reuse or
redistribution, see [LICENSE](LICENSE).

---

*Built & Maintained by <img src="https://global.media.stuxie.dev/icon.png" height="14" alt="StuxieDev" valign="middle"> [StuxieDev](https://github.com/StuxieDev), powered by [GitHup](https://githup.stux.group).*

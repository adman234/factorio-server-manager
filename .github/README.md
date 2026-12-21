# Factorio Server Manager (adman234's fork)

This is a fork of [OpenFactorioServerManager/factorio-server-manager](https://github.com/OpenFactorioServerManager/factorio-server-manager),
created by Mitch Roote and maintained by knoxfighter and Jannaahs. The full upstream
README is [README.md](../README.md), and the docs are in [docs/](../docs/).

The fork stays close to upstream so it can be synced with GitHub's **Sync fork**
button. On top of upstream it carries:

- **Fixes not merged upstream yet:** saving the map on shutdown, preventing double
  starts, and Docker image hardening. These are offered upstream in
  [#459](https://github.com/OpenFactorioServerManager/factorio-server-manager/pull/459);
  once that is merged, the sync brings in the same change.
- **An image on GHCR**, `ghcr.io/adman234/fsm`, built from this repository's source
  by [ghcr-publish.yml](workflows/ghcr-publish.yml). It is smoke tested before it is
  published and rebuilt weekly for base-image security fixes.
- **A guard on upstream's Docker Hub push job** so it does not run (and fail) in forks.
- **Renovate for the fork's own workflow only.** npm, Go and upstream's workflows are
  updated upstream and arrive with the sync.

The fork's changes were written with Claude. Review them before relying on them.

## Running it

```bash
docker run -d --name FactorioServer \
  -e FSM_AUTOSTART=true \
  -p 9999:80/tcp \
  -p 34197:34197/udp \
  -v /path/to/appdata/fsm_saves:/opt/factorio/saves \
  -v /path/to/appdata/fsm_mods:/opt/factorio/mods \
  -v /path/to/appdata/fsm_config:/opt/factorio/config \
  -v /path/to/appdata/fsm_data:/opt/fsm-data \
  ghcr.io/adman234/fsm:latest
```

The volumes are the same as the upstream image's. See [docs/docker.md](../docs/docker.md)
for the other settings, and its "Stopping" section for the stop timeout that lets the
map save.

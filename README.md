# Docker OBS Headless

OBS Studio in a container, accessible in the browser via noVNC.
Includes the obs-gstreamer and obs-irl-source plugins.

## Docker image

    ghcr.io/erazor2k/docker-obs-headless:latest

| Tag | Description |
|---|---|
| `latest` | Latest build |
| `<OBS version>` | Latest build with this OBS version |
| `<OBS version>-<YYYYMMDD>` | Build from a specific day, for rollbacks |

AMD64 only. The image was previously published on Docker Hub as
`erazor/docker-obs-headless`.

## Installation

Copy `.env.example` to `.env`, adjust the values and run:

    docker compose up -d

The example `compose.yaml` expects Traefik and an external network
named `traefik-net`.

## Environment variables

| Variable | Description | Default |
|---|---|---|
| PUID | User ID that runs OBS | 1000 |
| PGID | Group ID that runs OBS | 1000 |
| TZ | Time zone | Empty |
| VNC_PASSWORD | VNC password, only the first 8 characters count | Empty |

## Ports and volumes

| Port / path | Description |
|---|---|
| 8080 | noVNC web interface |
| 5900 | VNC |
| 4455 | obs-websocket, if enabled in OBS |
| /config | OBS configuration |

## Unclean shutdowns

OBS starts normally after a crash or a hard container stop. The dialog
that offers safe mode is skipped, because it would block OBS until
someone confirms it.

## Updates

GitHub Actions rebuilds and tests the image weekly.

    docker compose pull
    docker compose up -d

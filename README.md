# SlideBolt

SlideBolt is a home-automation runtime: plugins for Zigbee, Wi-Fi lights, ESPHome,
cameras, Home Assistant, Alexa and Asterisk phones, Lua automations, an HTTP and
MCP API, and a web UI. This repo is the installable product: the image, a compose
file to run it, and the settings it takes.

## Install

Needs Linux (x86_64) with Docker and the compose plugin.

```bash
git clone https://github.com/slidebolt/release slidebolt && cd slidebolt
cp .env.example .env
# Set UI_DB_PASSWORD and UI_SESSION_SECRET (openssl rand -hex 32), plus any
# integrations you use.
docker compose up -d
```

Open `http://<this machine>:49101`. The setup page connects the UI to SlideBolt
and creates its first admin token; then create your UI account.

Android and other native clients can use LAN discovery and code pairing once
`SB_API_PUBLIC_URL` points at the installation's trusted HTTPS `/core` route.
See [the Android client quickstart](docs/android-client.md).

Data lives in `./data` (`SB_DATA_DIR`). Back it up, and the `ui-db-data` volume,
to keep devices, scripts and accounts.

SlideBolt uses the host network so plugins can discover devices on your LAN. Its
ports: UI 49101, UI API 40001, sb-api 29011, messaging 4222, Home Assistant link
39444, zigbee-host 47831, asterisk-host 47832, agent 4096. Keep them behind your
firewall: SlideBolt is meant for a trusted home network.

## Options

| You have | Do this |
|---|---|
| A Zigbee USB coordinator | Set `ZIGBEE_ADAPTER` and `COMPOSE_FILE=compose.yml:compose.zigbee.yml` |
| WiZ or Kasa lights | Set `WIZ_SUBNET` / `KASA_SUBNET` |
| An HDHomeRun tuner | Set `HDHOMERUN_DEVICES`; recordings are written below `TV_RECORDING_DIR` |
| ESPHome devices | Set `ESPHOME_API_KEY` (and the dashboard settings to find devices) |
| Home Assistant | Install [slidebolt-hacs](https://github.com/slidebolt/slidebolt-hacs), set `HA_URL` and `HA_LONG_LIVED_ACCESS_TOKEN` |
| Asterisk phones | See [stack/asterisk](stack/asterisk/README.md) |
| Local speech recognition and synthesis | Add `compose.speech.yml`; see [Speech providers](docs/speech-providers.md) |
| An OpenCode API key | Set the agent section of `.env` and `COMPOSE_PROFILES=agent`; save the scripts in [stack/scripts](stack/scripts) |
| A Codex or Claude API key | Set its agent name, credential, MCP token, and choose its full entity key in `INTENT_LISTENERS` |

Leave an integration's settings empty and its plugin stays idle.

## Upgrade

```bash
docker compose pull && docker compose up -d
```

Pin `SLIDEBOLT_VERSION` in `.env` to stay on one release.

## What is in this repo

| Path | What |
|---|---|
| `compose.yml`, `compose.zigbee.yml`, `compose.speech.yml`, `.env.example` | Running SlideBolt |
| `image/` | The image: Dockerfile, entrypoint, nginx config, UI database bootstrap, `go.work` |
| `versions.env` | The tag of every repo in the image |
| `build.sh` | Builds the image from those tags, or from a local workspace |
| `opencode/` | The OpenCode agent container |
| `stack/` | Asterisk configuration and Lua scripts that SlideBolt features rely on |

## Releasing

Every component repo is released first, layer by layer (see the workspace's
`GIT.md`). Then, in a workspace where every repo's HEAD is on its new tag:

```bash
./build.sh --pin ..                     # versions.env := the tag at each HEAD
./build.sh --workspace .. --tag test    # optional: build and test locally
git commit -am "release vX.Y.Z" && git push origin main   # no tag: promotion creates it
```

Do not push the release tag yourself: promotion refuses a version whose tag
already exists. Component tags publish their portable binaries first. The standalone Jenkins
candidate job then builds and tests the complete product. Its promotion job
waits for every component asset, publishes the immutable
`ghcr.io/slidebolt/release:vX.Y.Z` image and GitHub Release assets, verifies
them, and only then advances `:latest`. GitHub Actions remains a read-only
independent build check and is not a second publisher.

Every image carries `/app/build-manifest.json`: the release and the commit of
every repo it was built from.

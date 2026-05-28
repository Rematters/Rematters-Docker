# Rematters-Docker

Standalone Docker variant of Rematters (based on the current Home Assistant app backend and UI).

## Quick start

```bash
cp .env.example .env
mkdir -p data
echo "{}" > data/options.json
docker compose up -d --build
```

Open: `http://localhost:8099`

## Persistent data

- Vault JSON: `./data/rematters.json`
- Options: `./data/options.json`
- Local backups: `./data/backups/`

## Environment

- `REMATTERS_PORT` (default `8099`)
- `REMATTERS_INGRESS_FILTER` (default `0`, keep disabled for normal Docker use)

## Cloud sync options

Set in `data/options.json`:

```json
{
  "cloud_enabled": true,
  "cloud_url": "https://rematters.casa",
  "cloud_token": "rm_..."
}
```

## Notes

- Home Assistant Supervisor APIs are not available in this Docker variant.
- `Pull from HA` only works when `SUPERVISOR_TOKEN` and Supervisor endpoint are present.

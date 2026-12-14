# kinkyscheduler — direct (no decoy / login)

Same app as [`../docker`](../docker), but **`/` opens the calendar immediately**. No white decoy page, no `/acceso` login.

Uses `OPEN_ACCESS=1` and a single auto user (`DEFAULT_USER=local` by default). Data is separate under `./data` (does not share with multi-user `docker/`).

Default HTTPS port: **7681** (multi-user stays on **7680**).

## Run

```bash
cd docker-direct
cp .env.example .env   # optional edit
chmod +x gen-certs.sh
./gen-certs.sh         # once — or copy certs/ from ../docker
docker compose up -d --build
```

Open:

```
https://PI_IP:7681
```

Accept the self-signed cert warning on first visit.

## Notes

- Builds from `../docker` (same Dockerfile / app image sources).
- Container names: `kinkyscheduler-direct`, `kinkyscheduler-direct-caddy`.
- Can run beside the multi-user stack; use different ports.
- Woffu credentials still saved in the UI under that auto user.
- Logout does nothing useful here — you stay on the auto user.

## Update

```bash
docker compose up -d --build
```

(`./data` is kept.)

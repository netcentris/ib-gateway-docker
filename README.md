# IB Gateway Docker

This repository builds Docker images for Interactive Brokers Gateway. [IBC](https://github.com/IbcAlpha/IBC) controls Gateway, Xvfb runs its GUI headlessly, and x11vnc optionally provides a VNC view.

## Gateway versions in this checkout

| Image purpose | Dockerfile | Gateway version | Installer release channel | IBC |
| --- | --- | --- | --- | --- |
| Test candidate | [`latest/Dockerfile`](./latest/Dockerfile) | `10.53.1b` | `latest` | `3.23.0` |
| Production pin | [`stable/Dockerfile`](./stable/Dockerfile) | `10.53.1b` | `latest` | `3.23.0` |

Both images pin the full Gateway version. `10.53.1b` is above IBKR's `1050.1` minimum. The stable Dockerfile uses the upstream `latest` release channel because that is where the tested [installer](https://github.com/UnusualAlpha/ib-gateway-docker/releases/tag/ibgateway-latest%4010.53.1b) is published; the version pin prevents future releases from being picked up automatically. Test a new version with the `latest` image before changing the stable pin.

## Credentials and configuration

Create a root-level `.env` file locally. Git ignores `.env` files at any depth; never commit account credentials. Restrict access to the file, for example with `chmod 600 .env`.

```text
TWS_USERID=your-account-id
TWS_PASSWORD=your-account-password
TRADING_MODE=paper
READ_ONLY_API=no
VNC_SERVER_PASSWORD=choose-a-vnc-password
IB_AUTO_CLOSE_DOWN=yes
CLOSE_DOWN_AT=Friday 23:59
TZ=America/Chicago
```

| Variable | Purpose |
| --- | --- |
| `TWS_USERID`, `TWS_PASSWORD` | IBKR login credentials. |
| `TRADING_MODE` | `paper` or `live`. Compose defaults to `paper`; use paper mode while testing. |
| `READ_ONLY_API` | Set the API to read-only (`yes` or `no`). |
| `VNC_SERVER_PASSWORD` | Enables the VNC server when non-empty. |
| `IB_AUTO_CLOSE_DOWN`, `CLOSE_DOWN_AT` | IBC scheduled Gateway shutdown settings. |
| `TZ` | Container timezone; defaults to `America/Chicago`. |

## Test a new Gateway version

Build the candidate image from the `latest` directory:

```bash
docker build --tag ib-gateway-latest:test ./latest
```

Start it in paper mode with host ports bound to localhost:

```bash
docker run --detach \
  --name ib-gateway-latest-test \
  --restart=no \
  --env-file .env \
  --env TRADING_MODE=paper \
  --publish 127.0.0.1:14001:4001 \
  --publish 127.0.0.1:14002:4002 \
  --publish 127.0.0.1:15900:5900 \
  ib-gateway-latest:test
```

When `VNC_SERVER_PASSWORD` is set, forward port `15900` from the host to your workstation (for example, with VS Code's **Ports** view or an SSH tunnel). Connect the VNC client to `localhost:15900` and enter the VNC password. Confirm the Gateway version and paper-account login in the GUI before promoting that version to the stable image.

After testing, stop and remove the test container:

```bash
docker stop ib-gateway-latest-test
docker rm ib-gateway-latest-test
```

## Run the stable image locally

The root [`docker-compose.yml`](./docker-compose.yml) builds from `./stable` and reads the root `.env` file:

```bash
docker compose up --build --detach
```

The API ports are bound to localhost. The current Compose file publishes VNC on all host interfaces (`0.0.0.0:5900`); change that mapping to `127.0.0.1:5900:5900` and use a tunnel if VNC should only be reachable locally.

For the AWS ECR build and Swarm rollout, see [`stable/README.md`](./stable/README.md).

## Security

The IB API uses an unencrypted, unauthenticated TCP connection. Do not expose its ports to untrusted networks; use localhost bindings or a protected tunnel. VNC is password-protected when enabled, but should also be kept private.

Ignoring `.env` prevents future additions from being tracked, but does not erase credentials from earlier Git history. Rotate any credentials that were previously committed or pushed.

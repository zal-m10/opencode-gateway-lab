# Server deployment (three-ENI topology)

This directory records how the gateway is actually deployed on the VPS, as an
addition to the source snapshot in this repository. It is **deployment state**,
not a build recipe: the image that runs in production is a local build that is
**not reproducible from this repository alone** (see `docs/INVESTIGATION.md`
and the note below).

## What runs

| Component | Detail |
|---|---|
| Gateway engine | 3 containers of `opencode2api`, `network_mode: host` |
| Listen ports | `127.0.0.1:18080`, `127.0.0.1:18082`, `127.0.0.1:18083` |
| WARP exits | one AWS ENI prefix per engine, `warp.source_ipv6 = <prefix>::/80`, `pool_size: 10` |
| Load balancer | HAProxy on `0.0.0.0:8080`, roundrobin + `/healthz` checks (`ofu-balancer.service`) |
| Web UI | `0.0.0.0:8081` (per engine config; the first engine is the one normally opened) |
| Upstream mode | anonymous inference only, `models.free_only: true`, `rotation.sota` |

Request path: client -> `:8080` -> HAProxy -> one of the three engines -> WARP
exit inside that engine's ENI prefix -> upstream.

## Important caveats

- The production image tag is `opencode2api:v1.4.6-refresh-429-sse-1ccbf692`.
  Its labels record a baseline commit (`4dc833c`, this repository's snapshot)
  plus local patch digests (`patch-sha256`, `sse-release-sha256`,
  `sse-runtime-source-sha256`). Rebuilding this repository produces a
  **different binary** (different streaming internals); the local SSE patch
  source is not published here.
- IPv6 policy routing (source-based rules per ENI prefix) is configured
  manually on the host and **does not survive a reboot** unless made permanent
  in netplan. Verify with `ip -6 rule` after boot.
- `state/` directories are per engine; the primary engine uses the docker
  volume `stack_ofu-engine`, the other two use bind mounts.

## Bring-up

```bash
# 1. Prepare one config per engine (copy the example).
cp deploy/config.three-eni.example.json /root/ofu-engine-2/config.json
# edit: listen port, warp.source_ipv6, webui listen (if exposed)

# 2. Start the engines.
docker compose -f deploy/compose-three-eni.yaml up -d

# 3. Start the load balancer.
sudo cp deploy/systemd/ofu-balancer.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now ofu-balancer

# 4. Verify.
curl -s http://127.0.0.1:18080/healthz
curl -s http://127.0.0.1:8080/healthz
```

## Files

| File | Purpose |
|---|---|
| `compose-three-eni.yaml` | three engines, host networking, per-engine healthcheck |
| `haproxy-three-eni.cfg` | `:8080` frontend, roundrobin, HTTP health checks |
| `systemd/ofu-balancer.service` | runs HAProxy with the config above |
| `systemd/opencode-wrapper.service` | separate local wrapper service (sanitized) |
| `config.three-eni.example.json` | sanitized engine config template |

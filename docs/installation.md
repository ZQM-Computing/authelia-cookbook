# Installation and runtime prerequisites

## Required software

- Docker Engine and Docker Compose plugin.
- Python 3.11+ for the standard-library smoke tests.
- A local-only disposable test environment.
- No real accounts, production credentials, domains, or upstream services.

Install Docker Engine and Compose using the official [Docker Engine installation guide](https://docs.docker.com/engine/install/) for the host OS. Verify `docker --version` and `docker compose version`. Do not add the user to privileged Docker groups without understanding that Docker access is effectively host-level control.

## Run the isolated fixtures

From `examples/02-proxy-integration/`:

```sh
docker compose config --quiet
docker compose up -d --no-build
python -m unittest -v test_proxy_smoke.py
docker compose down --volumes --remove-orphans
```

The fixture publishes only loopback test listeners at 127.0.0.1:18080 and 127.0.0.1:18443. Authelia and protected upstreams are not host-published. The teardown removes Compose volumes; use only this disposable fixture directory and verify its project identity before teardown. The CI-generated password is throwaway; never commit a real password/hash.

## Status

README reports runtime checks for the pinned local fixture. This is not production certification or proof of direct-origin protection. Do not reuse the demo bypass policy or anonymous/default credentials in a real deployment.

# TinyAuth

TinyAuth provides a login page and a forward-auth endpoint for reverse proxies. Deploying this blueprint exposes TinyAuth through Pangolin. To protect other applications, configure forward auth separately on their reverse proxy.

## Setup

Configure the root `.env` and start the Pangolin site first. From the repository root, initialize TinyAuth and generate a bcrypt credential with `htpasswd` (Apache utilities). Enter the password when prompted.

```bash
./bin/blueprint init tinyauth
htpasswd -nBC 12 alice
```

In `services/tinyauth/.env`, replace `USERS=CHANGE_ME` with the full output line wrapped in single quotes. Keep each `$` literal so Compose passes the hash unchanged. For example, the format is `USERS='alice:$2y$12$...'`. Replace the entire example with your own entry.

- `SERVICE_SUBDOMAIN` defaults to `tinyauth`. Set only the prefix. TinyAuth and Pangolin both use `https://${SERVICE_SUBDOMAIN}.${BASE_DOMAIN}`.
- `APP_IMAGE` defaults to `ghcr.io/steveiliop56/tinyauth:v4`. Set a specific compatible v4 tag to pin a release.
- Pangolin reaches TinyAuth over HTTP on port 3000 on the shared network. No host port is published. Shared Pangolin authentication settings still apply to the login page.
- TinyAuth stores state in `/data`, backed by `services/tinyauth/data/`. Preserve this directory when recreating the container.

Review the auth labels and configuration, then start TinyAuth. The rendered configuration includes the password hash, so keep it private.

```bash
./bin/blueprint auth tinyauth
./bin/blueprint config tinyauth
./bin/blueprint up tinyauth
```

To recreate the service environment from the example, back up your settings first. `./bin/blueprint init --force tinyauth` overwrites the service `.env`. Restore your credentials before starting again.

## Smoke test

With the default container name and a single-quoted `USERS` entry, run this check from the repository root. It compares the running container's credentials with the saved value without printing the hash.

```bash
(
  set -eu
  users=$(sed -n "s/^USERS='\(.*\)'$/\1/p" services/tinyauth/.env)
  test -n "$users"
  domain=$(docker inspect -f '{{index .Config.Labels "pangolin.public-resources.tinyauth.full-domain"}}' tinyauth)
  env_lines=$(docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' tinyauth)
  echo "$env_lines" | grep -Fxq "USERS=$users"
  echo "$env_lines" | grep -Fxq "APP_URL=https://$domain"
  published=$(docker port tinyauth)
  test -z "$published"
)
```

Open the public URL through Pangolin. Check that TinyAuth rejects an incorrect password and accepts the generated credential. Run `./bin/blueprint up tinyauth --force-recreate` and verify that the saved state under `services/tinyauth/data/` survives recreation.

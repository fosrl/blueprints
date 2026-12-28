# Forgejo

Forgejo hosts Git repositories, issues and pull requests in one container with SQLite.
Pangolin terminates HTTPS and forwards HTTP to port 3000 on the shared network.
Forgejo disables SSH cloning and publishes no host ports.

## Setup

Configure the root `.env` for your Pangolin site and DNS domain. Run all commands
from the repository root.

```bash
./bin/blueprint init forgejo
```

Edit `services/forgejo/.env` to change `SERVICE_SUBDOMAIN` or `RESOURCE_NAME`.
Keep `SERVICE_CONTAINER_NAME=forgejo` so auth labels attach to the service.
Create `services/forgejo/data` and give `USER_UID` and `USER_GID` (both default
to 1000) write access. This directory stores configuration, repositories and SQLite.

Before starting, restrict the installer to your account with Pangolin SSO.
For example, set `RESOURCE_AUTH_SSO_ENABLED=true` and
`RESOURCE_AUTH_SSO_USER_0` to your account email. Check inherited access too.
Resource settings override global scalars but add to global user and role lists.
Review the generated labels locally because they can contain secrets.

```bash
./bin/blueprint auth forgejo
./bin/blueprint config forgejo
./bin/blueprint up forgejo
```

Open the printed URL, select SQLite, keep the displayed public HTTPS URL and
create the administrator account in the installation form. Sign in as the
administrator. Before relaxing access, set `DISABLE_REGISTRATION = true` under
`[service]` in `services/forgejo/data/gitea/conf/app.ini` and restart with
`./bin/blueprint cmd forgejo restart`.

## Test the configuration

With the default subdomain, blueprint name and SSO enabled, this check requires
`jq` and exits successfully when it prints `true`. Replace `example.org` with
your root `BASE_DOMAIN`.

```bash
./bin/blueprint config forgejo --format json | jq -e --arg host forgejo.example.org '
  .services.forgejo |
  .labels["pangolin.public-resources.forgejo.full-domain"] == $host and
  .labels["pangolin.public-resources.forgejo.targets[0].method"] == "http" and
  .labels["pangolin.public-resources.forgejo.targets[0].port"] == "3000" and
  .labels["pangolin.public-resources.forgejo.auth.sso-enabled"] == "true" and
  .environment.FORGEJO__server__ROOT_URL == ("https://" + $host + "/") and
  .environment.FORGEJO__server__DISABLE_SSH == "true" and
  .environment.FORGEJO__database__DB_TYPE == "sqlite3" and
  any(.volumes[]; .type == "bind" and .target == "/data" and (.source | endswith("/forgejo/data"))) and
  (.ports | length) == 0'
```

## Git over HTTPS

Interactive Pangolin login can redirect Git requests to a browser sign-in page.
Use a policy that lets Git clients reach Forgejo directly and rely on Forgejo
permissions for private repositories. Create a repository with a README, copy
its HTTPS clone URL and test a push using your Forgejo credentials.

```bash
git clone https://forgejo.example.org/owner/demo.git
cd demo
git commit --allow-empty -m "Check HTTPS push"
git push
```

## Updates and shutdown

Back up `services/forgejo/data` while stopped. To change versions, update
`FORGEJO_TAG` in the service `.env` before pulling. To recreate that file from
the example, save your settings first and run `./bin/blueprint init --force forgejo`.

```bash
./bin/blueprint down forgejo
./bin/blueprint pull forgejo
./bin/blueprint up forgejo
```

Sign in again and check that the repository and pushed commit survived.

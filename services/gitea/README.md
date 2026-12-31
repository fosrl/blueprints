# Gitea

Gitea hosts Git repositories, issues and pull requests in one container with SQLite.
Pangolin handles HTTPS and forwards HTTP to port 3000. The explicit target port
keeps Pangolin from selecting the image's SSH port. Gitea disables SSH cloning
and Compose publishes no host ports.

## Setup

Configure the root `.env` for your Pangolin site and run from the repository root.

```bash
./bin/blueprint init gitea
mkdir -p services/gitea/data
```

The defaults need no application secrets. In `services/gitea/.env`, change
`SERVICE_SUBDOMAIN` or `RESOURCE_NAME` if desired. Keep `SERVICE_CONTAINER_NAME=gitea`
so generated auth labels attach to the service. Give `USER_UID` and `USER_GID`
(both default to 1000) write access to `services/gitea/data`. This directory
holds the repositories, configuration and SQLite database.

Restrict the installation wizard to your account before starting. For example,
enable Pangolin SSO with `RESOURCE_AUTH_SSO_ENABLED=true` and set
`RESOURCE_AUTH_SSO_USER_0` to your email. Check inherited users and roles too.
Review the generated labels locally since they can contain secrets.

```bash
./bin/blueprint auth gitea
./bin/blueprint config gitea
./bin/blueprint up gitea
```

Open the printed HTTPS URL, select SQLite3 and keep the public base URL.
Expand Administrator Account Settings and create your administrator account
before clicking Install Gitea. Sign in and review registration settings before
opening access to others.

## Test the configuration

With the default subdomain and SSO enabled, replace `example.org` with your
root `BASE_DOMAIN`. This test prints `true` on success and requires jq.

```bash
./bin/blueprint config gitea --format json | jq -e --arg host gitea.example.org '
  .networks.pangolin.external == true and
  (.services.gitea |
    .container_name == "gitea" and
    (.networks | has("pangolin")) and
    .labels["pangolin.public-resources.gitea.full-domain"] == $host and
    .labels["pangolin.public-resources.gitea.targets[0].method"] == "http" and
    .labels["pangolin.public-resources.gitea.targets[0].port"] == "3000" and
    .labels["pangolin.public-resources.gitea.auth.sso-enabled"] == "true" and
    .environment.GITEA__server__ROOT_URL == ("https://" + $host + "/") and
    .environment.GITEA__server__DISABLE_SSH == "true" and
    .environment.GITEA__database__DB_TYPE == "sqlite3" and
    any(.volumes[]; .type == "bind" and .target == "/data" and (.source | endswith("/gitea/data"))) and
    (.ports | length) == 0)'
```

## Clone over HTTPS

Interactive Pangolin login can redirect Git clients to a browser sign-in page.
Use a policy that lets Git requests reach Gitea and enforce private repository
access in Gitea. Create a repository with a README, copy its HTTPS URL and
use it in place of the example below. Authenticate with Gitea when prompted.

```bash
git clone https://gitea.example.org/owner/demo.git
```

## Updates and persistence

Run `./bin/blueprint down gitea` and back up `services/gitea/data` while stopped.
To upgrade, set `GITEA_TAG` in the service `.env` to the desired stable version
and run `./bin/blueprint pull gitea`. Start with `./bin/blueprint up gitea` and
verify you can sign in and open the same repository.

To recreate the service environment from an updated example, save your
overrides first and run `./bin/blueprint init --force gitea`.

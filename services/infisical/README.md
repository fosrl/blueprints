# Infisical

Infisical is an open-source secrets manager that this blueprint publishes through Pangolin.

The `infisical` service listens on HTTP port 8080 and joins both the Pangolin network and a private network. Redis and PostgreSQL use only the private network. With `BASE_DOMAIN=example.com` in the root `.env`, the default URL is `https://infisical.example.com`.

## Setup

From the repository root, run `./bin/blueprint init infisical` to generate `ENCRYPTION_KEY`, `AUTH_SECRET`, and `POSTGRES_PASSWORD` in `services/infisical/.env`.

Before starting the stack, pin `INFISICAL_TAG` to a specific release for production. Configure the optional SMTP settings for email invitations.

The first person to sign up through the web interface becomes the instance administrator. Keep access restricted until you create that account. If the CLI, SDK, Terraform provider, or Kubernetes operator needs access to `/api`, set `RESOURCE_AUTH_SSO_ENABLED=false` in the service `.env`. This disables interactive Pangolin SSO for the entire resource. Clients still authenticate with Infisical.

```bash
./bin/blueprint up infisical
./bin/blueprint logs infisical
./bin/blueprint pull infisical
```

## Backups

Never change `ENCRYPTION_KEY` after first boot. Infisical needs the original key to decrypt existing data. Back up `services/infisical/.env`, `services/infisical/data/postgres/`, and `services/infisical/data/redis/` together.

Use `./bin/blueprint init --force infisical` only to recreate the configuration before first boot. It overwrites the service `.env` and generates new secrets.

## Configuration test

After initialization, run this check with the default service settings. It verifies the HTTP target, database password, Redis URL, and network assignments without printing secrets.

```bash
./bin/blueprint config infisical --format json | jq -e '
  .services as $s |
  $s.infisical as $app |
  $s["infisical-database"].environment as $db |
  $app.expose == ["8080"] and
  $app.labels["pangolin.public-resources.infisical.targets[0].port"] == "8080" and
  $app.environment.DB_CONNECTION_URI == "postgres://infisical:\($db.POSTGRES_PASSWORD)@infisical-database:5432/infisical" and
  $app.environment.REDIS_URL == "redis://infisical-redis:6379" and
  ($app.networks | keys) == ["infisical", "pangolin"] and
  ($s["infisical-database"].networks | keys) == ["infisical"] and
  ($s["infisical-redis"].networks | keys) == ["infisical"]
'
```

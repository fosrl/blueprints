# Keycloak

Keycloak provides identity and access management for applications using OpenID Connect or SAML.

## Configure and start

Configure the Pangolin site and `BASE_DOMAIN` in the root `.env`. Run these commands from the repository root.

```bash
./bin/blueprint init keycloak
./bin/blueprint auth keycloak
```

Review the effective Pangolin authentication labels before deployment. Inherited SSO, basic authentication, passwords or PINs can block public OpenID Connect discovery, login and token requests. If Keycloak should handle login itself, set `RESOURCE_AUTH_SSO_ENABLED=false` in `services/keycloak/.env` to override inherited SSO. Review any other `GLOBAL_AUTH_*` restrictions and rerun `./bin/blueprint auth keycloak` after edits.

In `services/keycloak/.env`, adjust `SERVICE_SUBDOMAIN`, `KC_BOOTSTRAP_ADMIN_USERNAME`, image tags or PostgreSQL settings before first startup. Pangolin terminates HTTPS and forwards HTTP to `SERVICE_PORT` (default `8080`). Keep the rendered configuration private because it contains passwords.

```bash
./bin/blueprint config keycloak
./bin/blueprint up keycloak
./bin/blueprint ps keycloak
```

Wait for PostgreSQL to become healthy and Keycloak to start. Open `https://<SERVICE_SUBDOMAIN>.<BASE_DOMAIN>/admin/` (for example, `https://keycloak.example.org/admin/`). Sign in with `KC_BOOTSTRAP_ADMIN_USERNAME` and the generated `KC_BOOTSTRAP_ADMIN_PASSWORD` from `services/keycloak/.env`.

In the `master` realm, create a permanent user, set a non-temporary password and assign the `admin` realm role. Verify access in a separate session before deleting the temporary bootstrap administrator.

## Smoke test

Replace the example URL with your public URL. This Python 3 test checks that discovery returns the expected HTTPS issuer without a Pangolin login.

```bash
python3 - https://keycloak.example.org <<'PY'
import json
import sys
from urllib.request import urlopen

issuer = sys.argv[1] + '/realms/master'
with urlopen(issuer + '/.well-known/openid-configuration', timeout=15) as response:
    actual = json.load(response)['issuer']
if actual != issuer:
    raise SystemExit(f'Expected {issuer}, got {actual}')
print(actual)
PY
```

Create a test realm in the administration console. Run `./bin/blueprint down keycloak` followed by `./bin/blueprint up keycloak` and verify the realm still appears. PostgreSQL stores realms, users and credentials in `services/keycloak/data/postgres/`.

## Recreate the environment

Back up `services/keycloak/.env` before running `./bin/blueprint init --force keycloak`. This recreates the file from the example and generates new secrets. **Regenerating secrets does not rotate passwords in an existing database.** Restore the original database credentials before restarting or update the PostgreSQL role password separately. Change existing administrator passwords in Keycloak.

# Pi-hole

Pangolin serves the Pi-hole admin UI over HTTPS and routes VPN DNS through a separate private Host resource. Only TCP and UDP port 53 are published on the Docker host.

## Setup

Prepare the root `.env` as described in the repository README. From the repository root, run

```sh
./bin/blueprint init pihole
./bin/blueprint up-base
```

On Linux, the shared Docker bridge gateway is a candidate for the DNS address. Inspect the network created by `up-base` (replace `pangolin_default` if you changed `PANGOLIN_DOCKER_NETWORK`) and check both protocols for port conflicts.

```sh
docker network inspect pangolin_default --format '{{range .IPAM.Config}}{{println .Gateway}}{{end}}'
sudo ss -lntup 'sport = :53'
docker ps --filter publish=53
```

Resolve any listener conflicts on the chosen address or wildcard addresses before starting. Edit two values in `services/pihole/.env`.

- `PIHOLE_DNS_IP` must be a stable private IPv4 address on the Docker host reachable from the Pangolin site. The same numeric address serves as the private destination and the host bind, so container IP changes are harmless. Recheck the gateway if you recreate the network.
- `PIHOLE_DNS_ROLE` must name an existing Pangolin role authorized to use DNS.

**Any device that can reach the bind directly bypasses Pangolin access rules.** Never use `0.0.0.0` or a public IP. Restrict routing and Docker forwarding with firewall rules so untrusted networks cannot reach either protocol. Pi-hole [listens on all interfaces inside the container](https://docs.pi-hole.net/docker/configuration/), so keep the shared network trusted too.

Optionally set `PIHOLE_TAG` and `TZ` (defaults `latest` and `UTC`). Keep `SERVICE_PORT=80` and `SERVICE_CONTAINER_NAME=pihole` for HTTP targeting and generated auth. Start Pi-hole with

```sh
./bin/blueprint up pihole
```

Open `https://${SERVICE_SUBDOMAIN}.${BASE_DOMAIN}/admin/` and use the generated `PIHOLE_PASSWORD` from the service `.env` after Pangolin authentication. Pi-hole stores its configuration in `./data/etc-pihole` under the service directory.

## VPN DNS

Follow [Pangolin's Pi-hole example](https://docs.pangolin.net/manage/clients/dns#example-pi-hole-over-the-tunnel). Enable **Override DNS** and **DNS Over Tunnel**. Set the primary upstream to `PIHOLE_DNS_IP`'s numeric value. Leave the secondary upstream and match domains empty.

On an authorized remote VPN client, set `PIHOLE_DNS_IP` in the shell to the deployed address. Check an allowed name over UDP and TCP.

```sh
dig @"$PIHOLE_DNS_IP" example.org A +notcp
dig @"$PIHOLE_DNS_IP" example.org A +tcp
```

Confirm `dig example.com` resolves, then temporarily deny `example.com` in Pi-hole. Clear the client DNS cache and repeat `dig example.com` through the default resolver. Verify the block in Pi-hole's query log and confirm `dig example.org` still resolves. Remove the temporary deny rule. Repeat both direct queries from a remote VPN client without the role and verify neither receives a DNS response.

## Compose smoke test

Run from a clean checkout with the root `.env` prepared and default SSO enabled. The example IP and role apply only to rendering. This test needs Docker Compose and Python 3 and starts no containers.

```sh
set -e
./bin/blueprint init pihole
./bin/blueprint auth pihole
PIHOLE_DNS_IP=172.30.0.1 PIHOLE_DNS_ROLE=Member ./bin/blueprint config pihole --format json | python3 -c '
import json, sys
s = json.load(sys.stdin)["services"]["pihole"]
password = s["environment"]["FTLCONF_webserver_api_password"]
assert password and password != "GENERATE_PIHOLE_PASSWORD"
labels = s["labels"]
ui = "pangolin.public-resources.pihole."
dns = "pangolin.private-resources.pihole-dns."
assert labels[ui + "auth.sso-enabled"] == "true"
assert labels[ui + "protocol"] == "http"
assert labels[ui + "targets[0].port"] == "80"
assert all(k.startswith(ui) and v != "53" for k, v in labels.items() if k.startswith("pangolin.public-resources."))
assert labels[dns + "roles[0]"] == "Member"
ip = labels[dns + "destination"]
assert ip == "172.30.0.1"
assert sorted((p["host_ip"], str(p["published"]), p["target"], p["protocol"]) for p in s["ports"]) == [(ip, "53", 53, proto) for proto in ("tcp", "udp")]
'
for ip in '' CHANGE_ME; do
  if PIHOLE_DNS_IP="$ip" PIHOLE_DNS_ROLE=Member ./bin/blueprint config pihole --quiet; then
    echo "Unexpectedly accepted DNS address [$ip]" >&2
    exit 1
  fi
done
```

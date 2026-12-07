# Navidrome

Configure the repository's root `.env` for your Pangolin site, then initialize the service from the repository root.

```sh
./bin/blueprint init navidrome
```

In `services/navidrome/.env`, set `NAVIDROME_MUSIC_PATH` to the host directory containing your music. The default is `services/navidrome/music/`. The container user needs read access to the files, traversal access to the library directories, and write access to `services/navidrome/data/` for its database. Use `NAVIDROME_TAG` to pin the image version.

```sh
./bin/blueprint up navidrome
```

Open `https://music.<BASE_DOMAIN>` (or your configured subdomain), create the initial administrator account, and play a track after the library scan.

## Persistence test

With one audio file in the configured library, verify playback, then recreate the container.

```sh
./bin/blueprint up navidrome --force-recreate
```

Sign in with the same account and play the same track again.

## Configuration test

After init, run this from the repository root to check the rendered defaults and mount permissions.

```sh
./bin/blueprint config navidrome --format json | python3 -c '
import json, sys
service = json.load(sys.stdin)["services"]["navidrome"]
mounts = {mount["target"]: mount for mount in service["volumes"]}
assert service["container_name"] == "navidrome"
assert "4533" in service["expose"]
assert service["labels"]["pangolin.public-resources.navidrome.targets[0].method"] == "http"
assert mounts["/music"]["read_only"]
assert not mounts["/data"].get("read_only", False)
'
```

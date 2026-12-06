# Birdhouse station releases

Signed software releases for Birdhouse listening stations. A station checks
this channel each night and installs a newer release on its own; nothing here
needs to be downloaded by hand.

    https://raw.githubusercontent.com/pcaritj/birdhouse-releases/main/

| File | What it is |
| --- | --- |
| `manifest.json`, `manifest.json.sig` | The latest release, and its signature. |
| `manifest-X.Y.Z.json`, `.sig` | The same for each release, by version. |
| `birdhouse-pi-X.Y.Z.tar.gz` | The release itself. Its SHA-256 is in the signed manifest. |
| `release-signers` | The public key every release is signed with. |

A station installs a release only if the manifest's signature verifies against
the key the station was given when it was set up, and the archive matches the
manifest. The copy of the key here is for checking by hand; a station never
reads it from this repository.

```sh
curl -sO https://raw.githubusercontent.com/pcaritj/birdhouse-releases/main/manifest.json
curl -sO https://raw.githubusercontent.com/pcaritj/birdhouse-releases/main/manifest.json.sig
curl -sO https://raw.githubusercontent.com/pcaritj/birdhouse-releases/main/release-signers
ssh-keygen -Y verify -f release-signers -I birdhouse-release -n birdhouse-release \
  -s manifest.json.sig < manifest.json
```

Key fingerprint: `SHA256:yr979J4Jo2Aw2ssPn7fd7wSXrOWLbf5PtmdMWEdc6vY`

Latest release: see `manifest.json`.

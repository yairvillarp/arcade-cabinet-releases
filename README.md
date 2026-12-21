# arcade-cabinet-releases

Signed update bundles for the arcade cabinet. This repository holds **release assets only**: no source code, no keys, no workflows.

Each release `v<version>` has three files:

| File | What it is |
|---|---|
| `bundle-<version>.zip` | The update: front end and tools (Windows), cabinet config, branding |
| `update.json` | Manifest: version, channel, SHA-256 and size of the bundle, target cabinets |
| `update.json.minisig` | minisign (Ed25519) signature of `update.json` |

- **Channels:** normal releases are the `stable` channel; prereleases are the `test` channel.
- **What cabinets install:** a cabinet installs a release only if the signature verifies with the public key built into its image, the bundle matches the signed SHA-256, and the version in `update.json` matches the release tag. Anything else is refused.
- **Signing:** releases are signed offline on the build machine. The signing key never touches GitHub.

Public key (`release.pub`):

```
untrusted comment: minisign public key
RWQICtLfs59/UVIhjLfCwaXjr37+CVVwyG3SjWIYD2BlKzbCXIvmqqVc
```

Verify a release by hand:

```sh
minisign -Vm update.json -P RWQICtLfs59/UVIhjLfCwaXjr37+CVVwyG3SjWIYD2BlKzbCXIvmqqVc
shasum -a 256 bundle-<version>.zip   # must equal "sha256" in update.json
```

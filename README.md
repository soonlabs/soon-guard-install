# Soon Guard installer

Public bootstrap for Soon Guard. It asks you to authorize GitHub, then downloads the private installer.

```bash
curl -fsSL https://raw.githubusercontent.com/soonlabs/soon-guard-install/main/install.sh -o install.sh
shasum -a 256 -c SHA256SUMS
bash install.sh
```

`SHA256SUMS` is the checksum for `install.sh`.

# smsm-mods-dist

What the SMSM launcher reads. No code: the mods' sources are in a private repository.

- `registry/stable.json` (customers) and `registry/testing.json` (testers): every mod, its version, the game builds it
  fits (file hashes), and its pack's download address, size and SHA-256.
- `registry/<channel>.json.sig`: an ECDSA P-256 signature of that file by the owner's offline key. The launcher trusts
  nothing here without it, so neither this repository nor GitHub can change what customers install.
- Packs: release assets of this repository, tagged `<mod>-v<version>`.
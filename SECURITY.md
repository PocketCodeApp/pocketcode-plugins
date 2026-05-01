# Security Policy

## Supported releases

Only the **latest** `plugins-vN` release is supported. Older releases are
kept for reproducibility but receive no security updates.

## Verifying downloads

Every file in a release is listed in `manifest.json` with its SHA-256
checksum. The Pocket Code app verifies these automatically before installing.
If you download files manually you can verify with:

```bash
sha256sum <file>
```

and compare against the value in `manifest.json`.

## Reporting a vulnerability

If you discover a vulnerability in one of the **upstream projects** packaged
here, please report it directly to the upstream maintainers (see
`THIRD_PARTY_LICENSES.md` for links).

For issues specific to **our patches or the runner code**, open a private
security advisory in the main
[Pocket Code repository](https://github.com/PelayoNaredo/PocketCode).

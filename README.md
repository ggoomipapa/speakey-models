# Speakey Models

Public host for ML / NLP model artifacts used by the
[Speakey](https://speakey.app) Korean voice input app.

This repository **contains only model files** distributed under
their respective open-source licenses. No application source code,
API keys, or proprietary configuration is published here — those
remain in the private app repository.

## Releases

### `kiwi-v1` — Kiwi Korean morphological analyzer (LGPL 3.0)

| File | Size | Purpose |
|---|---|---|
| `cong.mdl` | 76 MB | language / congestion model |
| `multi.dict` | 12 MB | multi-token dictionary |
| `nounchr.mdl` | 9.7 MB | noun character model |
| `sj.morph` | 8.5 MB | Sejong morpheme data |
| `default.dict` | 3.1 MB | default vocabulary dictionary |
| `checksums.txt` | — | SHA-256 of each model file |
| `LICENSE_KIWI.txt` | — | upstream license + attribution |

Original source: <https://github.com/bab2min/Kiwi>

The Speakey app downloads these files lazily on first Korean
mode use, avoiding ~109 MB of APK bloat. App-side download is
verified against `checksums.txt` before being trusted.

## Why a separate repo?

- Main Speakey app source code remains private.
- Model files are public-license artifacts and can safely live
  on a public release endpoint.
- App downloads use anonymous HTTPS — no GitHub token shipped
  in the APK.

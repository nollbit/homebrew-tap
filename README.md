# nollbit/homebrew-tap

```sh
brew trust nollbit/tap
brew install nollbit/tap/monolepo
```

Homebrew asks you to trust third-party taps before it loads their formulae.

Installs `monolepo` and `docker-credential-monolepo`. Run the Lore client
bundled in `monolepo` as `monolepo lore`, authorized by `monolepo login`; the
formula installs no `lore` command, so it coexists with other Lore installs.
Supported on macOS Apple Silicon and Linux (x86_64, ARM64).

`Formula/monolepo.rb` follows the release running on monolepo.com: a scheduled
workflow regenerates it from `https://monolepo.com/tools/manifest.json` every
15 minutes and commits when the version changes. Downloads are
content-addressed, so an outdated formula fails its download instead of
installing a different binary.

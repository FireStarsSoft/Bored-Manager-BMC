# Bored Manager — BMC module

Control server BMCs through IPMI over LAN: power, boot device, UID LED, sensors, event logs and fleet health.

This repository develops and packages the module independently of
[Bored Manager](https://github.com/FireStarsSoft/Bored-Manager).
See [the module guide](bmc/README.md) for requirements, pages and behaviour,
and [the current changelog](bmc/CHANGELOG.md) for changes.
Older releases are available on [GitHub Releases](https://github.com/FireStarsSoft/Bored-Manager-BMC/releases).

## Install and update

Open **Settings → Modules** in Bored Manager. Select **BMC** in the
official/catalog list, enter `FireStarsSoft/Bored-Manager-BMC`, or use
**From file** with `bmc-<version>.zip` from GitHub Releases.
Review the installer's checks before applying.

The current [manifest](bmc/module.json) requires Bored Manager **0.6.0**
or newer. A fresh install is **disabled**; enable it on the same page.
Use **Check for updates**, then the installed module's **Update** button when
a newer release is offered.

## Development

Run commands from this repository's root. CI uses Node.js 20 and `npm ci`.

```sh
npm ci
npm run check
npm run pack
```

`npm run check` runs `sdk:check`, `typecheck`, `test`, `specs` and
`compile`, in that order. These scripts are also available individually.
`npm run pack` writes `dist/bmc-<version>.zip` and its `.sha256` file;
install the ZIP through **From file** to try it in an app.

| Path | Purpose |
|---|---|
| `bmc/` | Packaged module: manifest, TypeScript main code, JSON UI specs and module docs |
| `shared/` | App shared APIs used to typecheck and test the module |
| `vendor/` | App compiler and local host shims |
| `sdk.lock.json` | Pinned app ref and hashes of vendored files |
| `tests/` | Unit tests and module harness |
| `scripts/` | SDK sync, validation, compilation and packaging |

### SDK updates

When the app compiles the module, `@shared/*` imports resolve to the **app's** shared APIs.
The local copies let this repository check the module without an app checkout.
Do not edit files covered by `sdk.lock.json` directly: update the app, then
use `node scripts/sync-sdk.mjs --ref <tag>` and rerun `npm run check`.

- `npm run sdk:check`: offline hash check of the vendored files.
- `npm run sdk:sync`: download the pinned copies again.
- `npm run sdk:drift`: compare the pin with upstream `main` (network required).

The app's [module rules](https://github.com/FireStarsSoft/Bored-Manager/blob/main/docs/MODULE-RULESET.md),
[SDK guide](https://github.com/FireStarsSoft/Bored-Manager/blob/main/docs/MODULES.md)
and [repository guide](https://github.com/FireStarsSoft/Bored-Manager/blob/main/docs/MODULE-REPO.md)
define the shared contracts.

## Release procedure

1. Update `version` in `bmc/module.json` and add the matching changelog entry.
2. Run `npm run check` and `npm run pack`. Keep the module's README and changelog
   in the package; the packer and app installer warn when either is missing.
3. When ready to publish, tag `v<version>` and push the tag. The release workflow
   checks the tag against the manifest, reruns validation and publishes the ZIP
   and hash. Keep that ZIP the only one attached to the release.
4. Update the app's `registry/modules.json` with the released version,
   download URL, published archive hash and verification date. Catalog verification
   depends on that exact archive; repository ownership alone does not verify it.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
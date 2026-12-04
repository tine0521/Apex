# ApeX / FX remote files

The Android app reads `apex_catalog.json`, `apex_preparation.json`,
`apex_custom.json`, `apex_upgrade.json`, and `apex_radiant.json` from this
repository. Keep those filenames at the root of the `main` branch.

Prepared ZIP files can be stored under `archives/`. Put their direct raw URLs
in each catalog item's `archive_url`, and put the file's lowercase SHA-256 in
`sha256`.

The app validates HTTPS URLs, archive size, ZIP paths, destination paths, and
SHA-256 values before installation. Every changed destination is backed up and
can be restored from History.

Engine 12 treats catalog presentation IDs as hints. A bundled verified index
corrects them before installed AllLanguageEN and HeroCostume validation, so a
portrait filename is never blindly used as a presentation row.

`apex_upgrade.json` uses schema 2 and contains the contextual hero -> current
skin -> compatible target recipes. Older flat Upgrade data is rejected so it
cannot silently replace this mapping in the app cache.

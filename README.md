# sensei-support
A simple page to provide support for the Sensei app (iOS and Android), including its privacy policy.

## Pages

- `index.html`: the app, the store links, support and the privacy policy (the URL given to the App Store and Google Play: keep it at the root).
- `news.html`: the release notes, read from `whats-new.json` (one card per minor version) and `patches.json` (one line per patch, in the card of its minor version), with the dates of `dates.json`.
- `assets/site.css`, `assets/site.js`: the look and the FR / EN / ES switch.

## Release notes

`whats-new.json` is a copy of the app's `Sensei/whats_new.json` at the release tag, never edited here. At each minor release (X.Y.0), copy it again:

    git -C ../Sensei show vX.Y.Z:Sensei/whats_new.json > whats-new.json

`patches.json` belongs to this site. At each patch release (X.Y.Z), add one short line in French, English and Spanish, from the store release notes; skip a patch with nothing visible to the user. It starts at 1.13.1.

`dates.json` belongs to this site too: once a version shown on the page is live on both stores, add its day (`"1.14.0": "YYYY-MM-DD"`). Until then the page shows it without a date. (1.5.0 has the day of its tag: the store day was not recorded.)

# Review-mode screenshots

Native macOS captures of IDF v3.1.0, taken on 30 November 2026.

- **JFIC:** manager source with abstract-management access.
- **JFIC-Review:** regular reviewer source backed by an abstracts file.
- **Event:** JFIC - JACoW Fake International Conference, event 37 on indico.jacow.org.

The capture used the local v3.1.0 executable inside a temporary macOS app bundle so the native capture tool could address its windows. Source settings were copied into a temporary configuration. Existing credentials stayed in the OS keyring. No reviews were submitted, export policies changed or export files saved. The original running development app and its configuration were left unchanged.

All ten images were retaken with the windows **not maximized**. The main window uses the **1280 × 800** preset. The review workspace uses its restored normal size, **837 × 653**; the native Save dialog uses its natural size. The review form and settings panels were scrolled where needed to show the relevant controls. Captures are at Retina resolution (2 image pixels per logical pixel).

The JPEG files keep the original resolution and are not UI mockups. People's names and affiliations are redacted with grey bars: the signed-in account in the title bar and "Reviewing as" label, abstract authors and their affiliations, the over-cap reviewer and their affiliation, and the account in the API token label. Redacted files end in `_p`. `09-export-idfa-save-dialog.jpg` shows no names and is unchanged. The un-redacted originals are kept only locally, outside the repository. The reviewer deck (`../index.html`, images 01–06) and the abstract manager deck (`../manager/index.html`, images 07–10) embed them using relative paths and open them in a full-screen viewer. The example cap is **25 per reviewer per track**, while the app default is 10. Example review counts and audit values are snapshots, not instructions or policy defaults.

`manifest.json` records each image’s role, caption and SHA-256 digest. Keep these assets together with both decks when copying them for offline use.

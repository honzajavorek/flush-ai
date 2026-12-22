# Firefox extension build (signed, unlisted)

Originally https://github.com/honzajavorek/flush-ai/issues/8

The Chrome extension build (`dist/extension`) lets the tool run from a single toolbar icon, with no bookmarks bar. Do the same for regular Firefox, and it must survive a browser restart.

## Constraints

- A temporary add-on (`about:debugging`) is wiped on restart, so it's not enough.
- Release Firefox only installs signed extensions. The route is signing as **unlisted** on addons.mozilla.org (free, automated, no public listing), which gives a permanent `.xpi`.

## Plan

- Build a separate `dist/extension-firefox` with its own manifest, leaving the Chrome one as is:
  - `background.scripts` instead of `background.service_worker`
  - `browser_specific_settings.gecko.id` (unique ID)
  - `world: 'MAIN'` needs Firefox 128+, so set `strict_min_version`
- Sign with `npx web-ext sign --channel=unlisted` using AMO API credentials. Keep the credentials out of the repo.
- Document the install and signing steps in the README.

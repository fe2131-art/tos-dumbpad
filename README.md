# dumbpad for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dumbpad 1.0.5,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/DumbWareio/DumbPad
Help / documentation: https://github.com/DumbWareio/DumbPad
Source repository: https://github.com/fe2131-art/tos-dumbpad
Publisher: fe2131-art

## Package contents

The submitted package (`dumbpad-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dumbpad-fe2131art.lang`, `dumbpad-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dumbpad#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dumbpad (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: DumbPad is a self-hosted collaborative notepad; your notes are stored only as files (notepads.json and .txt files) in the TOS data folder on this NAS and are never sent anywhere by the app. The app makes no outbound calls at all: no telemetry, no analytics, no update checks and no external fonts or CDN (verified in the upstream source: server.js has no external URL except localhost, all CSS, JavaScript, icons and syntax-highlighting assets are served locally from the image, and the service worker only fetches /api/config from this same server to version its local cache). Live collaborative editing runs over a same-origin WebSocket on your LAN only; no data leaves the NAS. Authentication is off by default (DUMBPAD_PIN is unset), so anyone who can reach port 19512 can read and edit your notes; set a 4-10 digit PIN in the package environment (DUMBPAD_PIN) to require PIN login (5 failed attempts lock PIN entry for 15 minutes by default). Keep port 19512 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. This package is not affiliated with or endorsed by the DumbPad project (DumbWareio).

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: DumbPad is a self-hosted collaborative notepad; your notes are stored only as files (notepads.json and .txt files) in the TOS data folder on this NAS and are never sent anywhere by the app. The app makes no outbound calls at all: no telemetry, no analytics, no update checks and no external fonts or CDN (verified in the upstream source: server.js has no external URL except localhost, all CSS, JavaScript, icons and syntax-highlighting assets are served locally from the image, and the service worker only fetches /api/config from this same server to version its local cache). Live collaborative editing runs over a same-origin WebSocket on your LAN only; no data leaves the NAS. Authentication is off by default (DUMBPAD_PIN is unset), so anyone who can reach port 19512 can read and edit your notes; set a 4-10 digit PIN in the package environment (DUMBPAD_PIN) to require PIN login (5 failed attempts lock PIN entry for 15 minutes by default). Keep port 19512 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. This package is not affiliated with or endorsed by the DumbPad project (DumbWareio).

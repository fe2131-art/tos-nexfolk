# nexfolk for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nexfolk 0.9.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/DerKezorm/nexfolk
Help / documentation: https://github.com/DerKezorm/nexfolk
Source repository: https://github.com/fe2131-art/tos-nexfolk
Publisher: fe2131-art

## Package contents

The submitted package (`nexfolk-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nexfolk-fe2131art.lang`, `nexfolk-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nexfolk#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nexfolk (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: nexfolk sends no telemetry or analytics. Its update check is on by default but asks GitHub for the newest release only when the operator opens the About page, at most once a day, sending nothing but the question itself, and the operator can switch it off. As packaged it otherwise contacts outside systems only for things you configure or trigger yourself: mail through a mail server you set up, sign-in through an OpenID Connect provider you add, importing or syncing contacts from iCloud, Google or another CardDAV server you connect, picking a contact photo from your own Immich, connecting another nex app, and birthday reminders to a browser push service (Google, Apple, Mozilla or Microsoft) for a browser you subscribed, encrypted so the push service cannot read them. The author's push relay is disabled in this package. Nothing is sent to the nexfolk project or this package's publisher. The web UI at http://<NAS>:18997/ is plain HTTP: on first start read the random setup code, new at every restart until set up, from the container log in the TOS Container Manager and create the first account, the operator, with it; only someone who can read the log can claim the instance, and further accounts are by invitation only. CardDAV answers over HTTPS only, so phones need an HTTPS reverse proxy with the public address set in nexfolk. Keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: nexfolk sends no telemetry or analytics. Its update check is on by default but asks GitHub for the newest release only when the operator opens the About page, at most once a day, sending nothing but the question itself, and the operator can switch it off. As packaged it otherwise contacts outside systems only for things you configure or trigger yourself: mail through a mail server you set up, sign-in through an OpenID Connect provider you add, importing or syncing contacts from iCloud, Google or another CardDAV server you connect, picking a contact photo from your own Immich, connecting another nex app, and birthday reminders to a browser push service (Google, Apple, Mozilla or Microsoft) for a browser you subscribed, encrypted so the push service cannot read them. The author's push relay is disabled in this package. Nothing is sent to the nexfolk project or this package's publisher. The web UI at http://<NAS>:18997/ is plain HTTP: on first start read the random setup code, new at every restart until set up, from the container log in the TOS Container Manager and create the first account, the operator, with it; only someone who can read the log can claim the instance, and further accounts are by invitation only. CardDAV answers over HTTPS only, so phones need an HTTPS reverse proxy with the public address set in nexfolk. Keep the port on a trusted LAN only and never expose it to the internet.

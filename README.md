# rsshub for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for rsshub 2026.12.10,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/DIYgod/RSSHub
Help / documentation: https://docs.rsshub.app/
Publisher: fe2131-art

## Package contents

The submitted package (`rsshub-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `rsshub-fe2131art.lang`, `rsshub-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: when a route runs, RSSHub fetches the external website that route targets, so the request goes to that user-chosen site; the welcome page loads CDN assets in the browser. No analytics or telemetry is sent. Root-start exemption: the wrapper must start as root to generate the access key in the TOS data folder and chown that folder (and the image log directory) to the node user; it then drops privileges and the server runs as the unprivileged node user (uid 1000).

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: when a route runs, RSSHub fetches the external website that route targets, so the request goes to that user-chosen site; the welcome page loads CDN assets in the browser. No analytics or telemetry is sent.

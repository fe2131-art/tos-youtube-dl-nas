# youtube-dl-nas for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for youtube-dl-nas 26.1105,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/hyeonsangjeon/youtube-dl-nas
Help / documentation: https://github.com/hyeonsangjeon/youtube-dl-nas
Source repository: https://github.com/fe2131-art/tos-youtube-dl-nas
Publisher: fe2131-art

## Package contents

The submitted package (`youtubedlnas-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `youtubedlnas-fe2131art.lang`, `youtubedlnas-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-youtube-dl-nas#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-youtube-dl-nas (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the only outbound connections are yt-dlp fetching the URLs you submit, and the media and subtitle files behind them, from those source sites. Automatic yt-dlp and nlptutti package updates are turned off and no webhook URL or API token is configured, so there is no telemetry, analytics or version check. Downloads, queue state, the generated login files and any cookies file stay in the app data folder only. Root-start exemption: Root is used only at startup: the wrapper creates the generated login files in data/metadata if missing and the upstream runtime chowns the download and state folders to uid 1000, then drops privileges with gosu; the web app, MCP server and nginx run as 1000:1000, not root.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the only outbound connections are yt-dlp fetching the URLs you submit, and the media and subtitle files behind them, from those source sites. Automatic yt-dlp and nlptutti package updates are turned off and no webhook URL or API token is configured, so there is no telemetry, analytics or version check. Downloads, queue state, the generated login files and any cookies file stay in the app data folder only.

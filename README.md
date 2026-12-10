<p align="center"><img src="./assets/logo.png" alt="FCord" width="140"></p>

# FCord

FCord adds a configurable plugin catalog, themes, profile customization and optional media tools to the official Discord client. Developed by [ellecrydansmesdm](https://github.com/ellecrydansmesdm).

[Download FCord 1.8.4 for Windows x64](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/FCord-Setup-1.8.4.exe) · [Release notes](https://github.com/ellecrydansmesdm/Fcord/releases/tag/v1.8.4) · [Website](https://fhubcore.dev/fcord) · [Community support](https://discord.gg/W2YgEStqJ4)

## Current release

FCord **1.8.4** (December 10, 2026) shows a "What's new in FCord" window after each update with the notes of the version you just received, redraws and animates every FCord badge, and stops Linux and macOS from reporting a failed update check while their files are on the way. It also flags LoudMicKit modules that need an import and makes MultiFFloodPanel's file mode compact, with a cooldown after a rate limit. Windows x64 is the Stable release. Linux x64, the Chromium extension and the Mozilla-signed Firefox extension are Beta and also at 1.8.4. macOS stays on 1.8.3 for now (see Known limits).

| Available asset | Channel | Purpose |
| --- | --- | --- |
| [FCord-Setup-1.8.4.exe](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/FCord-Setup-1.8.4.exe) | Stable | Windows 10 / 11 x64 installer with Install, Repair and Uninstall |
| [fcord-dist.zip](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/fcord-dist.zip) | Stable | Windows x64 payload used by the installer and by the updater of FCord 1.8.2 and older |
| [fcord-dist-fserver.zip](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/fcord-dist-fserver.zip) | Stable | Same Windows x64 payload with FClient's audio server in `fserver/`, used by the updater from 1.8.3 on |
| [FCord-Setup-1.8.4-linux-x64.deb](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/FCord-Setup-1.8.4-linux-x64.deb) | Beta | Debian / Ubuntu x64 installer package |
| [FCord-Setup-1.8.4-linux-x64.AppImage](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/FCord-Setup-1.8.4-linux-x64.AppImage) | Beta | Linux x64 portable AppImage installer |
| [fcord-dist-linux-x64.zip](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/fcord-dist-linux-x64.zip) | Beta | Linux x64 payload used by the installer and the in-client updater |
| [FCord-Setup-1.8.3-macos-arm64.dmg](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.3/FCord-Setup-1.8.3-macos-arm64.dmg) | Beta, 1.8.3 | macOS Apple Silicon disk image (not notarized) |
| [FCord-Setup-1.8.3-macos-x64.dmg](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.3/FCord-Setup-1.8.3-macos-x64.dmg) | Beta, 1.8.3 | macOS Intel disk image (not notarized) |
| [fcord-dist-macos-arm64.zip](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.3/fcord-dist-macos-arm64.zip) | Beta, 1.8.3 | macOS Apple Silicon payload used by the installer and the in-client updater |
| [fcord-dist-macos-x64.zip](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.3/fcord-dist-macos-x64.zip) | Beta, 1.8.3 | macOS Intel payload used by the installer and the in-client updater |
| [FCord-1.8.4-chromium.zip](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/FCord-1.8.4-chromium.zip) | Beta | Unpacked Chromium MV3 browser extension archive |
| [FCord-1.8.4-firefox.xpi](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/FCord-1.8.4-firefox.xpi) | Beta | Firefox extension signed by Mozilla (Firefox 140 or newer): open the file in Firefox to install it |
| [checksums.txt](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/checksums.txt) | — | SHA-256 hashes of all release files |
| [release-manifest.json](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/release-manifest.json) | — | Ed25519-signed update metadata |
| [download-manifest.json](https://github.com/ellecrydansmesdm/Fcord/releases/download/v1.8.4/download-manifest.json) | — | Machine-readable download selection and channels |

SHA-256 of `FCord-Setup-1.8.4.exe`: `070c2f258432cfa041845d14b6b0f490b587a33b45f3dc032bbae109659ec503`

Windows 10 / 11 (x64) is physically validated (Stable). Chromium MV3 is validated automatically (load, runtime on Discord, settings kept) and published as Beta. Linux x64 (1.8.4) and macOS (Apple Silicon and Intel, not notarized, 1.8.3) are validated automatically against the official Discord client (install, update, runtime, repair, uninstall) and published as Beta; the macOS Intel build is tested under Rosetta 2 on Apple Silicon, not on an Intel Mac. The Firefox extension is signed by Mozilla and checked in Firefox (permanent install, load on Discord, settings kept), also published as Beta.

## Install or repair

1. Install the official Discord channel you use, and open it once. Stable, Canary and PTB are supported.
2. Close that Discord channel. Other Discord channels can stay open.
3. Download the installer above and compare its SHA-256 with `checksums.txt`.
4. Run Setup, select the Discord channel, then choose **Install**. Use **Repair** for an existing FCord installation, including after an official Discord update.
5. Open Discord and find FCord in User Settings.

On Windows, the installer requires Microsoft Edge WebView2. The release manifests are Ed25519-signed; the Windows executable has no Authenticode signature and the macOS disk images are not notarized, so Windows SmartScreen or macOS Gatekeeper shows an unknown-publisher prompt the first time. Do not disable antivirus or delete Discord modules to work around an installation failure: keep the diagnostic and use Repair or support.

## Updates and removal

From 1.4.0, FCord shows a notice when a new version is published and installs it from inside the client. A corrupt, incomplete, wrongly signed or older update is refused without changing anything.

**Upgrading from 1.8.3, 1.8.2, 1.8.1, 1.8.0, 1.7.8, 1.7.7, 1.7.6, 1.7.5, 1.7.1, 1.7.0, 1.6.7, 1.6.6, 1.6.5, 1.6.1, 1.6.0, 1.5.1, 1.5.0, 1.4.8, 1.4.7, 1.4.6, 1.4.5 or 1.4.0:** select **Install** in the update notice, then **Restart**. Settings, plugins, themes and saved accounts are kept. On a very busy PC the 1.4.0 updater can stop on "runtime lock timed out"; nothing is changed in that case: select Retry, or close Discord and run `FCord-Setup-1.8.4.exe`, which installs over it and keeps everything. After going back from 1.4.6 to 1.4.5, sign in to FCord Cloud again. If you used AutoDeleter's automatic deletion, turn it on again once after updating to 1.7.0 (its option was renamed).

**Upgrading from 1.3.x:** close Discord and run `FCord-Setup-1.8.4.exe`. Settings, plugins and QuickCSS are kept; the 1.3.x in-client updater does not work with the current Discord.

**Uninstall** restores Discord's original `app.asar` for the selected channel. Personal Discord data and FCord settings are kept. Do not manually remove `app.asar`, `_app.asar`, `build_info.json` or module folders.

Public release assets are immutable. A later correction receives a new public version; an existing binary is not silently replaced under the same tag.

## Known limits

- Plugins rely on Discord's internal code and can stop working after a Discord update until FCord is updated. Some optional plugins are less tested than the default set.
- Client modifications are not endorsed by Discord. Plugins that automate actions can put an account at risk; use them knowingly.
- Settings exports made with FCord 1.4.5 or older could contain account tokens. If you shared one, change the password of each Discord account it covered (this signs out every session) and sign in to FCord Cloud again. The [1.4.6 release notes](https://github.com/ellecrydansmesdm/Fcord/releases/tag/v1.4.6) give the details.
- macOS: since December 10, Discord for macOS (0.0.427) installs through a small launcher that downloads the app on first start. FCord's macOS installer does not find that layout yet: Discord installs made before that date still work with FCord 1.8.3, and the next FCord version brings macOS once the installer supports it.
- See the [release notes](https://github.com/ellecrydansmesdm/Fcord/releases/tag/v1.8.4) for the exact scope of this version.

## License and source code

- **Why the development repository is private**: this is the developer's choice. It protects the project's identity, discourages opportunistic copies, rebranded builds and distributions that pass themselves off as FCord, and lets development continue calmly. The repository may be opened to the public in the future; no date has been announced.
- **License**: FCord's desktop runtime contains code from Vencord and other projects licensed under GPL-3.0-or-later, and is distributed under that license ([LICENSE](LICENSE), [NOTICE](NOTICE.txt)).
- **Source code of releases**: the private development repository (history, branches, work in progress) is not published. What the GPL requires is the source code of each release, which is provided on request for at least three years: open an issue titled "Source code request" with the version number.
- **Name and logo**: the FCord name, logo and mascot are not covered by the GPL (section 7(e)). Modified or unofficial builds must not use them or present themselves as FCord.

## Support

Report the FCord version, Discord channel and version, the operation attempted and the displayed error through [community support](https://discord.gg/W2YgEStqJ4). A sanitized installation diagnostic is useful. Never send a Discord token, password, cookie, session folder or two-factor code.

[Website](https://fhubcore.dev/) · [Plugin catalog](https://fhubcore.dev/plugins) · [Documentation](https://fhubcore.dev/documentation) · [All releases](https://github.com/ellecrydansmesdm/Fcord/releases)

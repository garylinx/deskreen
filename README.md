# Deskreen CE (Community Edition)

![platform](https://img.shields.io/badge/platform-Windows%20%7C%20MacOS%20%7C%20Linux-lightgrey)
(Over 2M downloads during 5 years since launch)

![Deskreen Logo](https://raw.githubusercontent.com/pavlobu/deskreen/master/resources/icon.png)

## Deskreen turns any device with a web browser into a secondary screen for your computer

## To learn more visit our website: [deskreen.com](https://deskreen.com)

## [Donate to support Deskreen Open-Source](https://deskreen.com/#contribute)

Deskreen is an `electron.js` based application that uses `WebRTC` to make a live stream of your computer screen to a web browser on any device. It is available for MacOS, Windows and Linux operating systems.
The current open-source Community Edition version has limited features. If you need more features please consider upgrading to [Pro](https://deskreen.com/download) version for more features when it is released.

## Multiple Viewing Devices

This fork supports multiple viewing devices at the same time. Connect and approve
each device one at a time; after sharing starts for one viewer, Deskreen creates a
new QR code and connection URL for the next viewer. Every viewer uses an independent
WebRTC session and can be disconnected separately from the connected devices list.

## Install on macOS or Windows

The easiest installation method is to download the correct installer from a
GitHub Release:

- Apple Silicon Mac (`M1` or newer): `deskreen-ce-*-arm64.dmg`
- Intel Mac: `deskreen-ce-*-x64.dmg`
- Windows: `.msi` for a normal installation, or `.exe` for the portable version

On macOS, open the DMG and drag Deskreen CE to Applications. Locally built files
are not Apple-notarized, so the first launch may require right-clicking the app,
choosing **Open**, and confirming once.

To build an unsigned installer locally, install Node.js 23 or newer, clone the
repository, and install dependencies:

```bash
npm ci
npm --prefix src/client-viewer ci
```

Then run the command for the target computer:

```bash
# Apple Silicon Mac
npm run build:mac:unsigned:arm64

# Intel Mac
npm run build:mac:unsigned:x64

# Windows (run this command on Windows)
npm run build:win:unsigned
```

Installers are written to the `dist` directory.

## Automated Releases

Pushing a version tag such as `v3.2.17` starts the GitHub Actions release
workflow. The version is taken from the tag, so the generated application and
installer filenames match the release version. After every build succeeds, the
workflow publishes one GitHub Release containing exactly these installers:

- macOS Apple Silicon DMG
- macOS Intel DMG
- Windows x64 MSI
- Windows x64 portable EXE

GitHub also generates the release changelog from merged pull requests since the
previous release. Pull request labels group breaking changes, features, and bug
fixes; add the `skip-changelog` label to omit a pull request.

```bash
git tag v3.2.17
git push origin v3.2.17
```

These automated installers are unsigned. macOS users may need to right-click
the app and choose **Open** on first launch, and Windows may display a SmartScreen
warning until signing certificates are configured.

---

### ▶️ [See how people use Deskreen on Youtube](https://www.youtube.com/results?search_query=deskreen) (video tutorials, demos, use cases for Deskreen day to day usage)

---

## [Deskreen Frequently Asked Questions](https://deskreen.com/faq)

---

### Prerequisites

You will need to have `node>=v23` `npm>=10` installed.


1. git clone this repo
2. `npm i`
3. `cd ./src/client-viewer && npm i && cd ../..`
4. `npm run clean && npm run build && npm run start` -- run in prod like mode

#### for more npm scripts look at `package.json`

## Starting with Custom Local IP

You can start Deskreen CE with a custom local IP address using the `--local-ip` or `--ip` CLI flag. This is useful when you want to specify a particular network interface IP address.

### macOS

```bash
# Using open command (recommended)
open -a "Deskreen CE" --args --ip 192.168.1.100

# Or using the executable directly
/Applications/Deskreen\ CE.app/Contents/MacOS/Deskreen\ CE --ip 192.168.1.100

# Get your IP automatically and launch
open -a "Deskreen CE" --args --ip "192.168.1.100"
```

### Windows

```powershell
# Using Start-Process (PowerShell)
Start-Process "Deskreen CE" -ArgumentList "--ip", "192.168.1.100"

# Or using the executable directly
"C:\Program Files\Deskreen CE\Deskreen CE.exe" --ip 192.168.1.100

# Or from Command Prompt
start "" "C:\Program Files\Deskreen CE\Deskreen CE.exe" --ip 192.168.1.100
```

### Linux

```bash
# If installed via AppImage
./Deskreen\ CE-*.AppImage --ip 192.168.1.100

# If installed via .deb/.rpm package (usually in /usr/bin or /opt)
deskreen-ce --ip 192.168.1.100

# Or using full path
/opt/Deskreen\ CE/deskreen-ce --ip 192.168.1.100
```

**Note:** Replace `192.168.1.100` with your actual local IP address. You can find your IP using:
- **macOS/Linux:** `ipconfig getifaddr en0` or `ifconfig | grep "inet "`
- **Windows:** `ipconfig` (look for IPv4 Address)

When using the `--ip` or `--local-ip` flag, the app will use the specified IP for QR codes and connection URLs, while still monitoring the actual network interface status for WiFi connection detection.

## Maintainer

- [Pavlo (Paul) Buidenkov](https://www.linkedin.com/in/pavlobu)

## License

AGPL-3.0 License © [Pavlo (Paul) Buidenkov](https://github.com/pavlobu/deskreen)

## Copyright

Electron-Vite MIT License © [electron-vite](https://github.com/alex8088/electron-vite)

React MIT License © [Facebook, Inc. and its affiliates](https://github.com/facebook/react)

Vite MIT License © [Vite.js](https://github.com/vitejs/vite)

Electron Builder MIT License © [electron-builder contributors](https://github.com/electron-userland/electron-builder)

Apache 2.0 © [blueprintjs](https://github.com/palantir/blueprint)

simple-peer MIT. Copyright © [Feross Aboukhadijeh](http://feross.org/)

tweetnacl ISC License © Dmitry Chestnykh, Devi Mandiri, and contributors (https://github.com/dchest/tweetnacl-js)

darkwire.io MIT License © [darkwire/darkwire.io](https://github.com/darkwire/darkwire.io)

And many many others...

## Thanks

🙏 Many thanks to all 🌍 open source community members and maintainers of libraries used in this project.

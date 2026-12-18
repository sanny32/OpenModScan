# OpenModScan

[![GitHub all releases](https://img.shields.io/github/downloads/sanny32/OpenModScan/total?logo=github&cacheSeconds=3600)](https://github.com/sanny32/OpenModScan/releases)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/sanny32/OpenModScan?logo=github&cacheSeconds=3600)](https://github.com/sanny32/OpenModScan/releases/latest)
[![License](https://img.shields.io/github/license/sanny32/OpenModScan)](LICENSE.md)
[![Compatible with .mbmap](https://img.shields.io/badge/compatible-.mbmap-0A7EA4?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZmZmZiIgZmlsbC1ydWxlPSJldmVub2RkIj4KICA8dGl0bGU+bWJtYXA8L3RpdGxlPgogIDxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDAgLTAuNTUpIj4KICAgIDxyZWN0IHg9IjEuNDUiIHk9IjUuMyIgd2lkdGg9IjIuNiIgaGVpZ2h0PSIyLjYiIHJ4PSIwLjUiLz4KICAgIDxyZWN0IHg9IjUuOTUiIHk9IjUuMyIgd2lkdGg9IjIuNiIgaGVpZ2h0PSIyLjYiIHJ4PSIwLjUiLz4KICAgIDxyZWN0IHg9IjEwLjQ1IiB5PSI1LjMiIHdpZHRoPSIyLjYiIGhlaWdodD0iMi42IiByeD0iMC41Ii8+CiAgICA8cGF0aCBkPSJNMS41NSAxOS4zVjEyLjQ1QTMuNDUgMy40NSAwIDAgMSA3LjI1IDkuODM1QTMuNDUgMy40NSAwIDAgMSAxMi45NSAxMi40NVYxOS4zYTAuNSAwLjUgMCAwIDEtMC41IDAuNUgxMS4wNWEwLjUgMC41IDAgMCAxLTAuNS0wLjVWMTIuNDVBMS4wNSAxLjA1IDAgMCAwIDguNDUgMTIuNDVWMTkuM2EwLjUgMC41IDAgMCAxLTAuNSAwLjVINi41NWEwLjUgMC41IDAgMCAxLTAuNS0wLjVWMTIuNDVBMS4wNSAxLjA1IDAgMCAwIDMuOTUgMTIuNDVWMTkuM2EwLjUgMC41IDAgMCAxLTAuNSAwLjVIMi4wNWEwLjUgMC41IDAgMCAxLTAuNS0wLjVaIi8+CiAgICA8cGF0aCBkPSJNMTUuMDUgNS44YTAuNSAwLjUgMCAwIDEgMC41LTAuNUgxNi45NWEwLjUgMC41IDAgMCAxIDAuNSAwLjVWOUgxOUEzLjQ1IDMuNDUgMCAwIDEgMjIuNDUgMTIuNDVWMTYuMzVBMy40NSAzLjQ1IDAgMCAxIDE5IDE5LjhIMTUuNTVhMC41IDAuNSAwIDAgMS0wLjUtMC41Wk0xNy40NSAxMS40VjE3LjRIMTlBMS4wNSAxLjA1IDAgMCAwIDIwLjA1IDE2LjM1VjEyLjQ1QTEuMDUgMS4wNSAwIDAgMCAxOSAxMS40WiIvPgogIDwvZz4KPC9zdmc+Cg==)](https://github.com/nobrega8/mbmap-library)

OpenModScan is a free and open-source Modbus Master (Client) utility supporting both Modbus-TCP and Modbus-RTU protocols.

<img width="1292" height="759" alt="image" src=".github/assets/omodscan-main.png" />

<img width="1292" height="759" alt="image" src=".github/assets/omodscan-connect.png" />


## Features

The following Modbus functions are available:

Discrete Coils/Flags

    0x01 - Read Coils
    0x02 - Read Discrete Inputs
    0x05 - Write Single Coil
    0x0F - Write Multiple Coils

Registers

    0x03 - Read Holding Registers
    0x04 - Read Input Registers
    0x06 - Write Single Register
    0x10 - Write Multiple Registers
    0x16 - Mask Write Register

## Modbus Logging

<img width="1292" height="759" alt="image" src=".github/assets/omodscan-log.png" />

    
## Extended Featues
- Modbus Address Scan
  
  <img width="952" height="519" alt="image" src=".github/assets/omodscan-address-scan.png" />

- Modbus Scanner (support protocols: Modbus RTU, Modbus TCP and Modbus RTU over TCP)
  
  <img width="803" height="719" alt="image" src=".github/assets/omodscan-scanner.png" />

- Modbus Message Parser

  <img width="674" height="463" alt="image" src=".github/assets/omodscan-msg-parser.png" />

- Modbus User Message

  <img width="529" height="722" alt="image" src=".github/assets/omodscan-user-msg.png" />

- Device maps: open a [`.mbmap.json`](https://github.com/nobrega8/mbmap-library/blob/main/SPEC.md) file (File > Open) or pick one from the [mbmap-library](https://github.com/nobrega8/mbmap-library) (File > Device Map Library...). Each block of registers opens in its own window, with the data type, byte and word order, device id and the register names as address descriptions


# Building
  Building is available via cmake (with installed Qt version 5.15 and above) or Qt Creator. Supports both OS Microsoft Windows and Linux.

## Project structure

```text
src/
  app/            Application entry point, resources, translations and platform metadata
  core/           Data simulation, device maps, persistence types and shared utilities
    modbus/       Clients, scanners, protocol types and messages
  ui/             Main window, document views and UI helpers
    dialogs/      Dialog classes and Qt Designer forms
    widgets/      Reusable controls and widgets
  tests/          Qt Test suites linked to omodscan_core
  cmake/          Shared build, translation and packaging helpers
```

CMake builds `omodscan_core` and `omodscan_ui` as static libraries and links
`omodscan` to the UI library. The dependency direction is `app → ui → core`;
`core` has no dependency on Qt Widgets. Configure from `src` as before;
application bundles and test executables remain in the build directory root.
See [the test guide](src/tests/README.md) for running the regression suites.

## Microsoft Windows Building

The minimum supported version of Microsoft Windows for building OpenModScan from sources is Windows 10.

1. Install latest [git](https://git-scm.com/downloads/win) version
2. Run Windows PowerShell terminal as an Administrator
3. Clone OpenModScan sources from github repository
```powershell
git clone https://github.com/sanny32/OpenModScan.git
```
4. Go to OpenModScan folder
```powershell
cd OpenModScan
```
5. Allow script execution in PowerShell terminal
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```
6. Run the build script
```powershell
.\build.ps1
```
If you need to specify Qt framework major version (5 or 6), you can do it in the parameters
  - `.\build.ps1 -qt5` or  `.\build.ps1 -qt6`

The build script supports building the application only for 64-bit architecture.

## Linux Building
1. Install [git](https://git-scm.com/downloads/linux) for your Linux distribution
2. Run the following commands from the console:
```bash
git clone https://github.com/sanny32/OpenModScan.git
```
```bash
cd OpenModScan
```
```bash
./build.sh
```

If you need to specify Qt framework major version (5 or 6), you can do it in the parameters
  - `./build.sh -qt5` or  `./build.sh -qt6`

## Updating translations

Normal builds compile the committed `.ts` catalogs into `.qm` resources in the build directory without modifying the catalogs. Generated `.qm` files are not committed.

After adding or changing interface text, update the catalogs explicitly:

```bash
cmake --build <build-directory> --target update_translations
```

Edit the `.ts` files in Qt Linguist and commit the changed source text and translations. Source locations are omitted, so moving code or changing line numbers does not change the catalogs.

# About supported operating systems

The following minimum operating system versions are supported for OpenModScan:

- <img src="docs/icons/logo_windows7.svg" width="16" height="16" /> **Microsoft Windows 7**
- <img src="docs/icons/logo_debian.svg" width="16" height="16" /> **Debian Linux 11**
- <img src="docs/icons/logo_ubuntu.svg" width="16" height="16" /> **Ubuntu Linux 22.04**
- <img src="docs/icons/logo_mint.png" width="16" height="16" /> **Mint Linux 22**
- <img src="docs/icons/logo_zorin.png" width="16" height="16"> **Zorin OS 18**
- <img src="docs/icons/logo_fedora.svg" width="16" height="16" /> **Fedora Linux 41**
- <img src="docs/icons/logo_rocky.png" width="16" height="16" /> **Rocky Linux 9.7**
- <img src="docs/icons/logo_opensuse.svg" width="16" height="16" /> **OpenSuse Linux 15.6**
- <img src="docs/icons/logo_alt.png" width="16" height="16" /> **Alt Linux 11**
- <img src="docs/icons/logo_astra.png" width="18" height="18" /> **Astra Linux 1.7**
- <img src="docs/icons/logo_redos.png" width="16" height="16" /> **RedOS 8**
- <img src="docs/icons/logo_arch.svg" width="16" height="16" /> **Arch** (manual building only)

# Install from [binary distributions](https://github.com/sanny32/OpenModScan/releases/latest)

Below are the methods for installing OpenModScan for different OS.

Version 2 uses separate package names, the `/opt/OpenModScan2` installation directory on Linux, and the `omodscan2` launcher. On Windows, it installs as `Open ModScan 2`.

## <img src="docs/icons/logo_windows.svg" width="16" height="16"> Microsoft Windows
Run the installer:

- For 32-bit Windows: `qt5-omodscan2-2.0.0_x86.exe`
- For 64-bit Windows: `qt5-omodscan2-2.0.0_x64.exe` or `qt6-omodscan2-2.0.0_x64.exe`


## macOS (Apple Silicon, macOS 12 or later)
Download `qt6-omodscan2_2.0.0_arm64.dmg`, open it, and drag `Open ModScan 2.app` to Applications.

The bundle includes the Qt runtime. The application uses an ad-hoc signature; the DMG is not notarized with Apple.

## <img src="docs/icons/logo_debian.svg" width="20" height="20"> Debian • <img src="docs/icons/logo_ubuntu.svg" width="20" height="20"> Ubuntu • <img width="20" height="20" src="docs/icons/logo_mint.png" /> Mint • <img src="docs/icons/logo_zorin.png" width="20" height="20"> Zorin • <img width="22" height="22" src="docs/icons/logo_astra.png" /> Astra Linux
### Install
Install the DEB package from the command line:
```bash
sudo apt install ./qt6-omodscan2_2.0.0-1_amd64.deb
```
or if you want to use Qt5 libraries:
```bash
sudo apt install ./qt5-omodscan2_2.0.0-1_amd64.deb
```

### Remove
To remove the DEB package run:
```bash
sudo apt remove qt6-omodscan2
```
or for Qt5 package:
```bash
sudo apt remove qt5-omodscan2
```

## <img src="docs/icons/logo_redhat.svg" width="24" height="24"> RedHat • <img src="docs/icons/logo_fedora.svg" width="20" height="20"> Fedora • <img src="docs/icons/logo_rocky.png" width="20" height="20"> Rocky • <img width="20" height="20" src="docs/icons/logo_redos.png" /> RedOS Linux
### Install
Install the RPM package from the command line:
```bash
sudo dnf install ./qt6-omodscan2-2.0.0-1.x86_64.rpm
```

### Remove
To remove the RPM package run:
```bash
sudo dnf remove qt6-omodscan2
```

## <img src="docs/icons/logo_alt.png" width="24" height="24"> Alt Linux
### Install
Install the RPM package from the command line as root user:
```bash
apt-get install ./qt6-omodscan2-2.0.0-1.x86_64.rpm
```

### Remove
To remove the RPM package run as root user:
```bash
apt-get remove qt6-omodscan2
```

## <img width="20" height="20" src="docs/icons/logo_suse.png" /> SUSE • <img src="docs/icons/logo_opensuse.svg" width="24" height="24" /> OpenSUSE Linux
### Install
Import qt6-omodscan2.rpm.pubkey to rpm repository:
```bash
sudo rpm --import qt6-omodscan2.rpm.pubkey
```
Install the RPM package using Zypper:
```bash
sudo zypper install ./qt6-omodscan2-2.0.0-1.x86_64.rpm
```

### Remove
To remove the RPM package run:
```bash
sudo zypper remove qt6-omodscan2
```

## AppImage (Linux x86_64)
Make the downloaded AppImage executable and run it:
```bash
chmod +x OpenModScan-2.0.0-x86_64.AppImage
./OpenModScan-2.0.0-x86_64.AppImage
```

## <img width="18" height="20" src="docs/icons/logo_flatpak.svg" /> Flatpak
### Install
Install flatpak package run the followning commands:
```bash
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```
```bash
flatpak install --user io.github.sanny32.omodscan.flatpak
```

If you want to use a serial port connection, you must add the user to the `dialout` group
```bash
sudo usermod -a -G dialout $USER
```
and then log in to the user again or reboot the computer.

### Remove
To remove the flatpak package run:
```bash
flatpak uninstall --user io.github.sanny32.omodscan
```
# Code Signing Sponsor
Windows binaries for this project are signed thanks to **SignPath Foundation**.
*   🔐 **Free code signing service:** [SignPath.io](https://signpath.io)
*   📜 **Certificate provider:** [SignPath Foundation](https://signpath.org)
  
# MIT License
Copyright 2023-2026 Alexandr Ananev [mail@ananev.org]

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.



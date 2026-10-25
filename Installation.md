# Installation

The builds are on the [Releases](https://github.com/janvanik123456789-del/kalketa/releases) page.

## Windows 10 and 11 (64-bit)

- **Installer** `Kalketa.Setup.<version>.exe`: installs the program for the current user, adds it to the Start menu and opens `.kalk` files.
- **Portable** `Kalketa-<version>-portable.exe`: one file, no installation, runs from anywhere (a USB stick too). Settings are kept in the user profile.

The builds are not signed with a publisher certificate yet, so Windows SmartScreen may show "Windows protected your PC" on the first start: click **More info** and **Run anyway**.

## Linux (x64)

- **AppImage** `Kalketa-<version>-x86_64.AppImage`: no installation. Make it executable and run it:
  ```bash
  chmod +x Kalketa-*-x86_64.AppImage
  ./Kalketa-*-x86_64.AppImage
  ```
  Some distributions need FUSE 2 (`sudo apt install libfuse2` on Ubuntu 22.04 and newer).
- **.deb package** for Debian and Ubuntu:
  ```bash
  sudo apt install ./kalketa_<version>_amd64.deb
  ```

## Language

The program speaks Czech and English; switch it in **Tools → Settings**. The language of a printed calculation is set per calculation (**File → Properties**).

## From source

Node.js 24 or newer:

```bash
git clone https://github.com/janvanik123456789-del/kalketa.git
cd kalketa
npm install
npm run desktop
```

More commands (tests, packaged builds) are in the [README](https://github.com/janvanik123456789-del/kalketa#build-from-source).

[Česká verze](Instalace)

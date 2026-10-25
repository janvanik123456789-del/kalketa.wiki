# Instalace

Programy ke stažení jsou na stránce [Releases](https://github.com/janvanik123456789-del/kalketa/releases).

## Windows 10 a 11 (64bit)

- **Instalátor** `Kalketa.Setup.<verze>.exe`: nainstaluje program do uživatelského profilu, přidá ho do nabídky Start a přiřadí mu soubory `.kalk`.
- **Přenosná verze** `Kalketa-<verze>-portable.exe`: jeden soubor bez instalace, spustí se odkudkoli (třeba z flash disku). Nastavení si program ukládá do profilu uživatele.

Program zatím není podepsaný certifikátem vydavatele. Windows SmartScreen proto při prvním spuštění může ukázat „Systém Windows ochránil váš počítač“: klikněte na **Další informace** a **Přesto spustit**.

## Linux (x64)

- **AppImage** `Kalketa-<verze>-x86_64.AppImage`: bez instalace. Povolte spuštění a spusťte:
  ```bash
  chmod +x Kalketa-*-x86_64.AppImage
  ./Kalketa-*-x86_64.AppImage
  ```
  Některé distribuce potřebují knihovnu FUSE 2 (`sudo apt install libfuse2` na Ubuntu 22.04 a novějších).
- **Balíček .deb** pro Debian a Ubuntu:
  ```bash
  sudo apt install ./kalketa_<verze>_amd64.deb
  ```

## Jazyk programu

Program mluví česky a anglicky; přepíná se v **Nástroje → Nastavení**. Jazyk tisku výpočtu se nastavuje zvlášť u každého výpočtu (**Soubor → Vlastnosti výpočtu**).

## Ze zdrojového kódu

Potřebujete Node.js 24 nebo novější:

```bash
git clone https://github.com/janvanik123456789-del/kalketa.git
cd kalketa
npm install
npm run desktop
```

Další příkazy (testy, sestavení instalaček) jsou v [README](https://github.com/janvanik123456789-del/kalketa#build-from-source).

[English version](Installation)

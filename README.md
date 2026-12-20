<p align="center">
  <img src="screenshot/banner-readme.png" alt="Clock24, a PineLoader mod" width="960">
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/Clock24">GitHub</a>
  &nbsp;·&nbsp;
  <a href="#clock">Clock</a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="#author">Author</a>
</p>

<p align="center">
  A PineLoader mod for Pionero Capital.<br>
  The game clock uses 24-hour time instead of 12-hour AM/PM.<br>
  Game speed, day and night, and sleep stay as the game set them.
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/Clock24"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-EuroCent82%2FClock24-245C48?style=flat-square"></a>
  <a href="LICENSE"><img alt="Apache License 2.0" src="https://img.shields.io/badge/license-Apache%202.0-D5B41A?style=flat-square"></a>
  <a href="https://github.com/EuroCent82/PineLoader/releases/latest"><img alt="PineLoader 1.1.0-alpha" src="https://img.shields.io/badge/PineLoader-1.1.0a-04221a?style=flat-square"></a>
  <img alt="Version 1.0.0" src="https://img.shields.io/badge/version-1.0.0-245C48?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/Clock24/releases/latest"><img alt="Download 1.0.0" src="https://img.shields.io/badge/download-1.0.0-D5B41A?style=flat-square"></a>
</p>

The loader is [PineLoader 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest). The same guide is on [PineLoader.dev](https://pineloader.dev). This repository holds the Clock24 release.

## Clock

Clock24 changes the displayed time on the HUD, the phone, the company computer, and the wall monitors. `Enabled=false` or `Running=false` in `Config\Clock24.ini` leaves the original 12-hour display. When the game exits, the original texts are restored.

```ini
[Mod]
Title=Clock24
Description=Zeigt die Spieluhr im 24-Stunden-Format statt 12 Stunden mit AM/PM.

[Settings]
Enabled=true
Running=true
Allow=Log
```

## Install

Install PineLoader first, then Clock24. The same steps are in [instructions.txt](instructions.txt).

### PineLoader

1. Download [PineLoader 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest). The file is `PineLoader-1.1.0-alpha-win-x64.zip`.
2. Unpack it into a folder named `PineLoader` next to the game, so the program is `Pionero Capital\PineLoader\PineLoader.exe`.
3. Close the game and start `PineLoader.exe` once. The loader saves the official file as `PioneroCapital-Win64-Game.exe` and points `PioneroCapital-Win64-Shipping.exe` at itself.
4. Leave the Steam launch options empty. **Play** in Steam starts PineLoader first.

### Clock24

1. Download [Clock24 1.0.0](https://github.com/EuroCent82/Clock24/releases/latest). The file is `Clock24-1.0.0.zip`.
2. Copy the `Clock24` folder from that zip into `PineLoader\Mods`. The file is `Clock24.dll`.
3. Start the game through PineLoader. The loader writes `Config\Clock24.ini` when that file is missing.

## Author

EuroCent82. The site is [PineLoader.dev](https://pineloader.dev). PineLoader is [release 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest).

## License

Apache License 2.0. The full text is in [LICENSE](LICENSE).

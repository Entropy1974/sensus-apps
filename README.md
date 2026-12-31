# sensus-apps

A Homebrew app list for the Volvo Sensus screen. In Homebrew, add the repository `Entropy1974/sensus-apps`.

It lists Lysview 2.1.0, built from the same source as [Zephyre195/lysviewv2.0](https://github.com/Zephyre195/lysviewv2.0) at 2.1.0. The shared Android Auto key that upstream ships is not in this build. The finished package is attached to the [v2.1.0 release](https://github.com/Entropy1974/sensus-apps/releases/tag/v2.1.0).

It also lists [Sound](https://github.com/Enzo-Amorim/sensus-apps/tree/main/sound) 0.1.2-beta, an equalizer by Enzo (MIT license). Homebrew downloads the unmodified package from the author's repository.

## Credit

Lysview is by Zephyre195. Android Auto in it is Android Auto+ by aaayd and contributors. The head-unit support is OpenIHU by aaayd. This list does not change their work beyond leaving out that shared key.

## Licenses

- Lysview: GNU General Public License version 2. See `licenses/GPL-2.0.txt` and `licenses/NOTICE.txt`.
- Android Auto (`Auto.exe`): GNU General Public License version 3. See `licenses/GPL-3.0.txt` and `licenses/Auto-THIRD-PARTY.md`.
- Head-unit support under `ihu/`: PolyForm Noncommercial 1.0.0. See `licenses/ihu-LICENSE.md`.
- OpenIHU: MIT. See `licenses/openihu-LICENSE.txt`.
- BearSSL: MIT. See `licenses/bearssl-LICENSE.txt`.
- FFmpeg H.264 decoder: GNU Lesser General Public License 2.1 or later. See `licenses/ffmpeg-COPYING.LGPLv2.1` and `licenses/ffmpeg-LICENSE.md`.
- Other notices: `licenses/carplay-NOTICE.txt` and `licenses/ihu30-NOTICE.txt`.

The same license texts are also inside the package, under `licenses/`.

<img src="icon.png" width="128" alt="Pato and Milo">

# Pato & Milo: The Lost Core · Demo

Kronox stole the Core from the lighthouse. Pato and Milo are going to get it back. A 3D action, platforming, and puzzle adventure for one or two players on the same computer, in Spanish and English. The demo includes two stages: the lighthouse valley and the Bioluminescent Forest.

## Download and play

### Windows

**With the installer (recommended).** Download and open [thelostcore-demo-setup.exe](https://github.com/rykerzone/thelostcore-demo/releases/latest/download/thelostcore-demo-setup.exe). It needs no administrator rights, and you can uninstall it from Windows Settings.

**Without installing.** Download [thelostcore-demo-windows.zip](https://github.com/rykerzone/thelostcore-demo/releases/latest/download/thelostcore-demo-windows.zip), right-click the file, choose **Extract All**, and open `thelostcore.exe` inside the folder.

Windows may show "Windows protected your PC" because the game is not digitally signed yet. Click **More info**, then **Run anyway**.

### Linux

```bash
curl -LO https://github.com/rykerzone/thelostcore-demo/releases/latest/download/thelostcore-demo-linux.tar.gz
curl -LO https://github.com/rykerzone/thelostcore-demo/releases/latest/download/SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xzf thelostcore-demo-linux.tar.gz
cd thelostcore-demo-linux
./jugar.sh
```

`jugar.sh` starts the game. No `sudo` needed. To get the game and its icon in your menu and on your desktop, also run `./instalar.sh`; to remove it, run `~/.local/share/thelostcore/desinstalar.sh`.

## Language

The first time you play, the game uses Spanish if your system is in Spanish, and English otherwise. You can change it in **Settings > Game > Language**.

## Requirements

- 64-bit Windows 10 or 11 with DirectX 11 or 12, or 64-bit Linux (Ubuntu 22.04, Linux Mint 21, Debian 12, Fedora 35, or later; glibc 2.34 minimum) with OpenGL 4.5 or Vulkan.
- Xbox-style controller, or keyboard and mouse.

| | Minimum (estimated) | Recommended |
|---|---|---|
| Target | 30 FPS, Low quality, 1280 × 720 | 60 FPS, High quality, 1920 × 1080 |
| Processor | 4 cores at 3 GHz, such as Intel Core i5-4460 or AMD Ryzen 3 1200 | Intel Core i7-9700F |
| Memory | 8 GB | 16 GB |
| Graphics | NVIDIA GTX 1050 Ti or AMD RX 560 | NVIDIA RTX 2060, 6 GB |
| Storage | 1 GB | 1 GB |

We measured the game on Linux with the recommended processor and graphics card. The minimum specs are calculated from those measurements and have not been tested on such a computer yet. If the game runs slowly, lower the quality in Settings.

## License and privacy

Free for personal use. You may record, stream, and monetize videos of the game. You may not sell, re-upload, or modify it. It asks for no accounts or personal data. Full terms are in [LICENSE.txt](LICENSE.txt) and credits in [CREDITS.txt](CREDITS.txt).

[rykerzone.cl](https://www.rykerzone.cl) · [YouTube](https://www.youtube.com/@rykerzone)

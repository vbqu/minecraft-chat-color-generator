# Minecraft Chat Color Generator · ChatPrism

**Generate colored Minecraft text for MiniMessage or legacy RGB plugins.**

[Download ZIP](https://github.com/vbqu/minecraft-chat-color-generator/archive/refs/heads/main.zip) · by [vbqu](https://github.com/vbqu) · [MIT](LICENSE)

![ChatPrism with the built-in example](preview.png)

## Start here

Extract the entire ZIP and open **index.html** in a recent Chromium browser. The example is editable. Reset restores the demo and discards current edits.

Pick the formatting syntax supported by your chat plugin. The browser preview uses a local monospace font.

Colors are interpolated in RGB across grapheme clusters, including spaces. Return mode mirrors the gradient. Legacy output repeats bold after each color. MiniMessage output uses paired color tags. Long encoded strings can exceed plugin limits. The page generates text only. It has not been tested with a live server.

Use **Download** to save `gradient.txt`. The example and your edits stay on your device.

## Optional Windows setup

Run **Install.cmd** after extracting. This copies the app into `%LOCALAPPDATA%\Programs\ChatPrism` and adds **ChatPrism.cmd** to the Start menu. Remove that folder and the launcher under `%APPDATA%\Microsoft\Windows\Start Menu\Programs` to uninstall. The installer has not been tested on Windows.

## Development

Edit **index.html** directly. No build step, network requests or accounts. Project code is [MIT](LICENSE).

Run the offline Chromium checks with Python 3.10+.

```sh
python -m pip install playwright pillow
python -m playwright install chromium
python test.py
```

Set `SCREENSHOT=1` to regenerate the README preview or `CHROMIUM` to select an installed executable.

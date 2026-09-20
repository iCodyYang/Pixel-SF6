# Pixel SF6 · 像素街霸6

[中文](README.md) · **English**

An offline, browser-based **pixel-art take on Street Fighter 6**, built with Codex. Moves and frame data reference [CAPCOM’s official frame data](https://www.streetfighter.com/6/en-us/character/ryu/frame), with an art style inspired by *Street Fighter III: 3rd Strike*.

**Character**: Ryu

**Modes**: Training · Local two-player versus · AI versus (levels 1–8)

**Devices**: Keyboard, gamepad, and leverless controllers (Hitbox), with additional Mac support for the Razer Kitsune

**[Play online](https://icodyyang.github.io/Pixel-SF6/) · [Download](#download)**

![Pixel SF6: the Zheteng FM gaming lounge](images/main.png)

## Why I built Pixel SF6

All my computers at home are Macs. I usually play Street Fighter on PS5, using a Razer Kitsune because there aren’t many PS5-compatible leverless controllers.

When I travel, streaming from my PS5 can work if the connection is good. But most hotel networks struggle with a game as timing-sensitive as Street Fighter, even when they’re fine for other games. I wanted something I could run locally, offline.

I tried a Steam Deck. It worked, but it was too bulky for me—I took it on one trip and never wanted to pack it again. Playing SF6 on my Mac seemed like the best option. With lower graphics settings, CrossOver could give me a steady 60 FPS, but getting from launch to actually playing took too long.

I wanted something I could open and start playing immediately, even just to press a few buttons or practice a simple combo.

That’s how Pixel SF6 came about.

## Download

Download **[Pixel-SF6.html](https://github.com/iCodyYang/Pixel-SF6/releases/latest/download/Pixel-SF6.html)**.

Double-click the file to open it in a desktop browser. Wait for the assets to load, then click the arena or press a key to start practicing.

**You only need this one HTML file. All game assets are embedded—no dependencies to install and no server to start.** You do not need the automatically generated “Source code” archives on the Releases page.

### Default controls

| Action | Player 1 | Player 2 (local versus) |
| --- | --- | --- |
| Left / Crouch / Right / Jump | A / S / D / Space | ← / ↓ / → / ↑ |
| Light / Medium / Heavy Punch | U / I / O | R / T / Y |
| Light / Medium / Heavy Kick | J / K / L | F / G / H |
| Throw | U + J | R + F |
| Drive Impact / Drive Parry | P / Semicolon `;` | V / B |

| Action | Default shortcut |
| --- | --- |
| Pause / Resume | Backtick / Tilde key (`~`) or `Esc` |
| Mute / Unmute | `=` |
| Reset position | `1` |
| Reset to the left / right corner | Hold P1 Left (`A`) / Right (`D`), then press `1` |
| Reset to a corner and swap sides | Hold P1 Down-Left (`A` + `S`) / Down-Right (`D` + `S`), then press `1` |
| Reset to the center | Hold P1 Down (`S`), then press `1` |
| Reset to the center and swap sides | Hold P1 Jump (`Space`), then press `1` |

Directional resets use Player 1’s movement bindings, with left and right relative to the screen. A directional reset saves the new reset position. Pressing `1` alone will keep using it until you choose another shortcut or change the setting in the menu. All remappable keys are in **Key Settings (按键设置)**; `Esc` is reserved for pause.

The move list includes commands and demonstrations. In numpad notation, `6 / 2 / 3 / 4` mean forward / down / down-forward / back; directions mirror when you switch sides. OD moves use the corresponding motion plus two punches or two kicks. Double-tap forward during Drive Parry for a Drive Rush, or after a cancellable normal connects to perform a Drive Rush Cancel. Critical Art requires three Super Art bars and 2,500 HP or less.

### Training and display settings

- **Set up your practice**: Adjust both characters’ colors, health, Drive Gauge, and Super Art Gauge, including infinite resources and automatic recovery. Configure the opponent’s guard, recovery type, and actions after wake-up, blocking, or taking a hit.
- **Check your combos**: “Guard After First Hit” (首击后防御) lets the first attack land and continues taking hits while the combo is true. The opponent blocks once there is a gap. You can start another attempt after both characters return to neutral for roughly a second, or reset manually.
- **See feedback**: Toggle input history, the frame meter, and damage statistics separately. Frame-meter and damage-display opacity are adjustable. Slow motion and hitbox display are also available.
- **Choose a stage and audio settings**: Pick the Zheteng FM gaming lounge, pixel training room, or Suzaku Castle. Stage animation, BGM volume, and move sound-effect volume have separate controls.
- **Live FPS**: Available under **Training Settings → Display (训练设置 → 画面显示)**. This measures the browser’s **rendering frame rate**, so it may show 120 FPS. At normal speed, combat still advances at 60 simulation frames per second; moves do not speed up.

Settings are saved locally in your current browser and restored when you refresh or reopen the game. Clearing site data resets them.

### Device support

Supports **keyboards, leverless controllers (Hitbox), and gamepads**. Use **Key Settings (按键设置)** to customize controls and mappings for two controllers, and **Input Test (输入测试)** to check directions and buttons. Additional Mac support is included for the **Razer Kitsune**.

To connect a Razer Kitsune to a Mac:

1. Set the Kitsune’s mode switch to **PS mode**. Use a **USB-A to USB-C cable that supports data transfer**, with USB-C connected to the Kitsune and USB-A to the Mac. If your Mac has no USB-A port, use a hub with one.
2. After opening the game, press a physical controller button, then open **Input Test (输入测试)** at the top of the page to check the directional and button mappings.
3. If it is not detected automatically, click **Connect Kitsune (连接妖狐)** in the browser, select **Razer Kitsune**, and grant access. Then return to the arena.

The Razer Kitsune is primarily designed for PS5 and Windows PC, so connecting it to a Mac does not necessarily make it available as a standard gamepad. This project adds dedicated browser input mappings and a **direct WebHID connection** for training and versus play. This support applies within this webpage; it does not change compatibility with other Mac games. Direct [WebHID](https://developer.chrome.com/docs/capabilities/hid) access requires a supported browser; desktop Chrome or Edge is recommended.

![Input Test: Razer Kitsune detection and button layout](images/input-test.png)

Two-player mode is **local play on the same computer**, and keyboards and controllers can be mixed. Compatibility depends on the device, operating system, and browser. The custom AI, collision logic, spacing, and pixel animations still differ from the original game. Use the original game as the reference for precise training.

## Credits and copyright

Created and maintained by **折腾FM (Zheteng FM)**.

[Zheteng FM](https://space.bilibili.com/210202907) is an interview podcast about people who love to tinker and explore. To tinker is to take play seriously—and taking play seriously is its own kind of romance.

**This project is for personal learning and use only, has no profit-making purpose, and must not be used commercially in any form.**

Rights to the *Street Fighter* series, Ryu, and related game artwork, music, sound effects, and trademarks belong to CAPCOM and their respective rights holders. This is an unofficial fan-made practice tool and is not affiliated with, sponsored by, or authorized by CAPCOM.

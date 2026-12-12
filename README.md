
<div align="center">

<img src="assets/banner.svg" alt="vantai" width="100%" />

<br/>

<img src="https://img.shields.io/badge/C%2B%2B-0A0A0C?style=flat-square&logo=cplusplus&logoColor=B23A48&labelColor=0A0A0C&color=1F1F26" />
<img src="https://img.shields.io/badge/Windows-0A0A0C?style=flat-square&logo=windows&logoColor=B23A48&labelColor=0A0A0C&color=1F1F26" />
<img src="https://img.shields.io/badge/Visual_Studio-0A0A0C?style=flat-square&logo=visualstudio&logoColor=B23A48&labelColor=0A0A0C&color=1F1F26" />
<img src="https://img.shields.io/badge/License-MIT-0A0A0C?style=flat-square&labelColor=0A0A0C&color=8B1E2D" />

</div>

<br/>

## Overview

vantai is a small Windows program written in C++ that reads a single pixel from the screen and, when that pixel matches a chosen color, sends a left mouse click. It only acts while Aim Lab is the foreground window.

It is a personal learning project about screen sampling, input simulation and building a minimal in-game style menu.

> [!WARNING]
> Using this against leaderboards, ranked content or any online play can break a game's terms of service and may get an account banned. Use it for learning, offline experiments and your own testing only.

<br/>

## How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#14090D','primaryTextColor':'#D8D8DC','primaryBorderColor':'#8B1E2D','lineColor':'#6B7B8C','background':'#0A0A0C','fontFamily':'monospace'}}}%%
flowchart LR
    A["Aim Lab<br/>in foreground?"] -->|yes| B["Read pixel<br/>at sampleX, sampleY"]
    B --> C{"Within tolerance<br/>of target color?"}
    C -->|match| D["Send left click"]
    D --> E["Wait clickDelayMs"]
    E --> A
    C -->|no match| A
    A -->|no| A
```

The loop polls about once per millisecond while the program is running. Every setting below is saved to `config.ini` and restored on the next launch.

<br/>

## Configuration

| Key | Default | Description |
| --- | --- | --- |
| `triggerEnabled` | `0` | Turns the trigger on or off |
| `tolerance` | `30` | Allowed difference per RGB channel |
| `clickDelayMs` | `10` | Pause after each click, in milliseconds |
| `sampleX` | `960` | X coordinate of the sampled pixel |
| `sampleY` | `540` | Y coordinate of the sampled pixel |
| `targetR` | `0` | Red value of the target color |
| `targetG` | `0` | Green value of the target color |
| `targetB` | `0` | Blue value of the target color |
| `windowX` | `200` | X position of the menu window |
| `windowY` | `200` | Y position of the menu window |
| `activeTab` | `0` | Last selected menu tab |

The default sample point is the center of a 1920x1080 screen.

<br/>

## Project layout

| File | Role |
| --- | --- |
| `main.cpp` | Entry point |
| `Trigger.h` | Foreground check, pixel comparison and click logic |
| `Config.h` | Settings, `config.ini` load and save, logging |
| `InGameMenu.h` | Menu window |
| `discord_game_sdk.dll` | Discord Game SDK library |
| `vantaai.slnx` | Visual Studio solution |

Runtime messages are appended to `akubot.log`.

<br/>

## Build

1. Install Visual Studio with the **Desktop development with C++** workload.
2. Open `vantaai.slnx`.
3. Select the **x64** platform and the **Release** configuration.
4. Build the solution with `Ctrl + Shift + B`.

Keep `discord_game_sdk.dll` and `config.ini` next to the compiled executable.

<br/>

## License

Released under the [MIT License](LICENSE).

<div align="center">

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B1E2D,55:2B0A10,100:0A0A0C&height=100&section=footer" width="100%" />

</div>

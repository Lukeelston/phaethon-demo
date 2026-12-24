# Phaethon · Free Windows demo

Two engines, two air brakes, one very fast way to miss a turn.

Fly the Talon through the giant sequoias at Titan Grove. Finish a lap, check your time and place, then race your best clean run as a ghost. Play offline as often as you like. No account or time limit.

## Choose a download

Open [the 0.14.0 r1 release](https://github.com/Lukeelston/phaethon-demo/releases/tag/v0.14.0-demo.1) and pick **one** ZIP under **Assets**. GitHub’s automatic source archives contain the repository files and won’t run the game.

| Play on | Download | Open after extracting |
| --- | --- | --- |
| Windows desktop with a keyboard | `Phaethon-Demo-0.14.0-r1-Windows.zip` | `PhaethonDemo.exe` |
| Seated PC VR with motion controllers | `Phaethon-Demo-0.14.0-r1-Windows-PCVR.zip` | `PhaethonDemoVR.exe` |

Both editions need 64-bit Windows 10 or 11 and a Vulkan-capable graphics driver. The executables are unsigned. To check a download, run `Get-FileHash .\filename.zip -Algorithm SHA256` in PowerShell using the actual filename and compare the result with the matching `.zip.sha256` file.

Use **Extract All** and keep the folder together. The executable needs its `.pck` and, for PC VR, its `.engine` file.

**PC VR players, put the headset on before starting the game.** Connect to the PC and start your OpenXR runtime first. On Quest, enter Link or Air Link before opening `PhaethonDemoVR.exe`. There is no standalone Quest install.

## Your first lap

Choose **Tutorial** for a guided flight or **Fly Titan Grove** for one practice lap in the Talon. You’ll get a time even if you touch a wall or rewind. Choose **Plan Flight** for continuous laps.

When a replay is saved, **Race my ghost** lets you chase your fastest lap without wall contact or rewinds. The recorder stops after three times the bronze target for your difficulty.

**Desktop.** Tap **E** to raise both throttles. They stay where you leave them. **D** lowers both and **X** cuts thrust. Feather **A** to turn left or **Right Arrow** to turn right. Hold both to brake. **Esc** opens the pause menu.

**PC VR.** Sit down and click the left stick to recenter.

- With **Twin triggers + grips**, each trigger powers its own engine.
- With **Single trigger + grips**, the right trigger powers both engines.
- With either layout, squeeze the grip on the inside of a turn. Squeeze both to brake. The left Menu button pauses the flight.

PC VR starts with **2× MSAA** on a fresh profile. Change it under **Settings → View → Smooth edges (MSAA)**. The game remembers your choice.

## What you can fly

Start with **Phaethon Talon**, **Orrery IX**, **Kiln Six** or **Vesper**. Use **Link to avatar** to visit the garage, switch craft or repaint one.

Free Play has five destinations. **Quick Fly** defaults to the **100-Mile Sprint**. You can also fly **Eridanus**, **Heliades Circuit**, **Titan Grove** and the **Northwest Sector of the Network**, including Eridanus and Dunes. Full Release signs mark the sector limits.

Career, Raids, Chase, Emergency Run and the rest of the Network are reserved for the full game. Your local demo records stay separate from the full game and from the other demo edition.

## Testing and feedback

Luke flew the December 22 PC VR build, the one immediately before this release, on one PC (GeForce RTX 5080, Ryzen 9 9950X) with one Quest 3 headset over Link. The PC VR ZIP here passed automated checks with VR switched off. The desktop edition has had automated checks only. **Other headsets and other PCs are untested.** Minimum hardware and frame rates on other systems are unknown. Desktop gamepad support is experimental.

For help, email [luke@elston.works](mailto:luke@elston.works) with the edition, version, PC specs, headset and runtime if applicable, and steps to reproduce the issue. Settings and records live under `%APPDATA%\ElstonWorks\Phaethon-Demo` or `%APPDATA%\ElstonWorks\Phaethon-Demo-VR`. PC VR startup logs are in the latter folder under `boot`.

Free for personal play. See the included `README.txt`, third-party notices and licenses for full controls, credits and terms.

# AVRcade 0.5.9 for Windows

This build keeps all 11 games in the catalogue. Check the version on the [Windows release page](https://github.com/Axleonex/AVRcade/releases/latest) before downloading. Close AVRcade before updating. For a portable install, extract the full ZIP to an empty folder.

## Cyberpunk 2077

AVRcade 0.5.9 targets **PC version 2.51** with [CyberpunkVR Port 0.3.3 by dariulone](https://github.com/dariulone/cyberpunk-vr-port/releases/tag/0.3.3). Version 2.5 remains outside this port's supported range.

1. Back up your saves and graphics settings. Start the unmodified game once, reach the main menu and quit.
2. Disable any separately managed copy of the VR port in your mod manager. A different XInput wrapper in `bin\x64\XINPUT9_1_0.dll` conflicts with the port. Preserve your files and resolve any reported conflicts before continuing.
3. Choose **VR only** in AVRcade and install the port. AVRcade verifies the official archive and its 1,278 runtime files. The standalone port needs no separate framework downloads or More Occluders authorization.
4. Start your OpenXR runtime. Launch in VR, choose your headset and resolution in the port's window, then press **Start**. The port changes some graphics settings on first launch. See the [author's settings guide](https://github.com/dariulone/cyberpunk-vr-port/blob/0.3.3/README.md#game-settings-that-must-be-off-in-vr).
5. Quit the game before switching modes. Choose **Vanilla** for monitor play. Check your graphics settings if you previously used a different monitor configuration.

## Other updates

- PEAK moves from PeakVR 1.5.0 to 2.1.0. Big Walk VR moves from 1.0.18 to 1.2.8. Use **Update mods** on existing installations.
- Escape the Backrooms and RV There Yet? use UEVR nightly 01143, up from 01135. Finish pending Steam updates before setup. RV There Yet? remains experimental.
- The YAPYAP controller check now verifies the shared device tab template and selection bindings. The game still requires its separate VR package and SteamVR.

## Validation

All five Unity package sets passed download verification and catalogue checks. A temporary Cyberpunk installation passed archive validation, VR file activation and return to monitor mode. A separate dry run rejected a conflicting XInput loader. These checks do not establish headset compatibility.

Before marking new builds headset-tested, check startup, stereo rendering, tracking, controller input, exit and a second launch. Confirm that monitor play still works after switching back. Test Content Warning and Titanfall 2 with installed copies and complete the EA app handoff for Titanfall 2.

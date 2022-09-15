Some games may require additional steps before they can be used with cnc-ddraw, on this page you'll find everything you need to know to set up problematic games.

&nbsp;

| Title             | Support | Notes                                                                                       |
|-------------------|---------|---------------------------------------------------------------------------------------------|
| American Conquest | Partial | Steam: delete `mdraw.dll` and rename `ddraw.dll` from the archive to `mdraw.dll` when installing. Desyncs online, the menu animations are lacking, game speed doesn't seem to be capped. |
| Total Annihilation | Full | To make cnc-ddraw working with the Unofficial Beta Patch v3.9.02 (and mods) you must rename ddraw.dll to pdraw.dll |
| Settlers 3 | Full | You must rename ddraw.dll to dinput.dll |
| Outlive | Full | You must rename ddraw.dll to dinput.dll |
| Chaos Gate | Full | Download https://github.com/CnCNet/cnc-ddraw/releases/latest/download/proxy-dlls.zip and follow instructions |
| Diablo II | Full | Read Instructions below |

&nbsp;

## **How to use cnc-ddraw with Diablo II 1.14b:**

**Download and install the game (Do NOT upgrade to 1.14d, do NOT connect to battle.net)**

Diablo II Classic: https://www.blizzard.com/en-us/download?platform=windows

&nbsp;

**Download cnc-ddraw.zip and extract it into your game folder**

cnc-ddraw: https://github.com/CnCNet/cnc-ddraw/releases/latest/download/cnc-ddraw.zip

&nbsp;

**Rename SmackW32.dll to SmackW32x.dll, download the proxy-dll.zip and extract the SmackW32.dll from the Diablo II folder into your game folder**

proxy-dlls: https://github.com/CnCNet/cnc-ddraw/releases/latest/download/proxy-dlls.zip


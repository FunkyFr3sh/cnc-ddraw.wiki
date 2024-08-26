## DDIsWindowed

`BOOL DDIsWindowed()`

Returns TRUE if the application is currently running in windowed mode

Note: Borderless counts as fullscreen

&nbsp;

Currently used in [EV Nova CE](https://github.com/andrews05/EV-Nova-CE/blob/master/src/windowed-toggle.c) and [Icewind Dale 2 EE](https://github.com/RedChimera/IWD2EE/commit/060dfce92207264c7455203cc2ed6d98ce62ebcd)

&nbsp;

## DDGetProcAddress

`FARPROC WINAPI DDGetProcAddress(HMODULE hModule, LPCSTR lpProcName)`

Same as GetProcAddress @ Kernel32.dll but allows to bypass all cnc-ddraw hooks to obtain the pointer to the real function

&nbsp;

Currently used in [Warcraft II HardwareCursor plugin](https://github.com/FunkyFr3sh/Warcraft-II-Plugins/blob/main/HardwareCursor/w2p.c) and Dune2000 1.06p patch

&nbsp;

## DDEnableZoom

`void DDEnableZoom()`

Change application resolution without altering the window size. 

Note: DDEnableZoom must be called before each SetDisplayMode call.

&nbsp;

Currently used in [Age of Empires II Widescreen patch](https://www.moddb.com/games/age-of-empires-2-the-conquerors/downloads/aoe2-patch-wide-screen-1010c2020a20b-20c)

&nbsp;

## GameHandlesClose

`BOOL GameHandlesClose`

If enabled, cnc-ddraw will not `_exit(0)` on `SC_CLOSE` (Same as `game_handles_close=` in ddraw.ini)

&nbsp;

## pvBmpBits

`void* pvBmpBits`

Pointer to DIB bit values of the fake primary surface 

&nbsp;

Currently used for Warcraft II screen recorder "WarVideo"

&nbsp;

## Toggle Fullscreen

`#define WM_TOGGLE_FULLSCREEN WM_APP+117`

`#define CNC_DDRAW_SET_FULLSCREEN 1`

`#define CNC_DDRAW_SET_WINDOWED 2`

&nbsp;

`PostMessageA(hwnd, WM_TOGGLE_FULLSCREEN, CNC_DDRAW_SET_WINDOWED, 0);`

Switch between windowed and fullscreen modes (Similar to Alt+Enter)

&nbsp;

Currently used in [EV Nova CE](https://github.com/andrews05/EV-Nova-CE/blob/master/src/windowed-toggle.c) and [Icewind Dale 2 EE](https://github.com/RedChimera/IWD2EE/commit/060dfce92207264c7455203cc2ed6d98ce62ebcd)

&nbsp;

## Toggle Maximize

`#define WM_TOGGLE_MAXIMIZE WM_APP+118`

&nbsp;

`PostMessageA(hwnd, WM_TOGGLE_MAXIMIZE , 0, 0);`

Maximize window (Same as Alt+PageDown)
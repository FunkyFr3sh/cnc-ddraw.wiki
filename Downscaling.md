**Experimental downscaling support (Run games at high resolutions such as 4k even if the monitor doesn't support 4k)**

To use the new downscaling feature cnc-ddraw must be set to either Fullscreen, Fullscreen Upscaled or Borderless. Just start the game using a high resolution (the limit is 16k currently) and cnc-ddraw will automatically enable downscaling support.

If the game doesn't have a way to force a custom resolution then use the "inject_resolution" .ini setting to inject any resolution you want into the game's resolution list and then just select it in-game.

Example:

inject_resolution=3840x2160

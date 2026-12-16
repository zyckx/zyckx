![zygalaxy — an apple rendered as pixels and a serial waveform](./assets/zygalaxy.png)

I build tools for agricultural imaging and embedded systems. My projects range from counting apples in field photos to visualizing data from a serial port.

## Merged pull requests

- **[cockpit-tools #3004](https://github.com/jlcodes99/cockpit-tools/pull/3004)** · Fixed repeated sign-in prompts on Windows by locating the user data directory used by Claude Desktop 4.x.
- **[unibest #256](https://github.com/skiyee/unibest/pull/256)** · Updated the HTTP interceptor to read the current access token from the shared token store.
- **[J-Blog #23](https://github.com/AidenLsz/J-Blog/pull/23) and [#60](https://github.com/AidenLsz/J-Blog/pull/60)** · Added scroll-based article loading and fixed navigation colors when switching themes.

## Serial tools & embedded systems

**[SkyPort · my UI branch](https://github.com/zyckx/SkyPort/compare/master...ui)**<br>
I added DTR/RTS controls, repeatable command sequences, and a live chart to this Flutter serial debugger. The branch also includes a macOS build workflow and updated integration tests.

**[GD32F450 with CLion](https://github.com/zyckx/Clion-GD32)**<br>
A board bring-up example that pairs an LED with a serial log. The LED toggles once a second, and the UART reports each change at 115200 baud.

## Agricultural imaging

In these two early prototypes, the mobile client handles the photo and displays the result. Inference runs on a separate server.

- [Apple counting](https://github.com/zyckx/apples-wrap) · Capture a photo or select one from the gallery to see how many apples the model detects.
- [Shiitake cultivation](https://github.com/zyckx/Mushroom-app) · Match a grow bag photo to a contamination category and look up disease information.

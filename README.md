![zygalaxy — an apple rendered as pixels and a serial waveform](./assets/zygalaxy.png)

I build tools for agricultural imaging and embedded systems. My projects range from counting apples in field photos to visualizing data from a serial port.

## Merged pull requests

- **[cockpit-tools #3004](https://github.com/jlcodes99/cockpit-tools/pull/3004)** · Fixed repeated sign-in prompts on Windows by locating the user data directory used by Claude Desktop 4.x.
- **[unibest #256](https://github.com/skiyee/unibest/pull/256)** · Updated the HTTP interceptor to read the current access token from the shared token store.
- **[J-Blog #23](https://github.com/AidenLsz/J-Blog/pull/23) and [#60](https://github.com/AidenLsz/J-Blog/pull/60)** · Added scroll-based article loading and fixed navigation colors when switching themes.

<p align="center">
  <img src="https://github-readme-stats-one-bice.vercel.app/api?username=zyckx&amp;count_private=true&amp;bg_color=0c302d&amp;title_color=fff3d8&amp;text_color=d3eedc&amp;icon_color=ff9464&amp;ring_color=cced86&amp;hide_border=true&amp;border_radius=10&amp;show_icons=true&amp;include_all_commits=true&amp;role=OWNER,ORGANIZATION_MEMBER,COLLABORATOR&amp;card_width=440&amp;custom_title=GitHub%20activity" width="420" alt="GitHub activity for zyckx, including stars, commits, pull requests, issues and contributions" />
  &nbsp;
  <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=zyckx&amp;layout=compact&amp;langs_count=8&amp;bg_color=0c302d&amp;title_color=fff3d8&amp;text_color=d3eedc&amp;icon_color=ff9464&amp;ring_color=cced86&amp;hide_border=true&amp;border_radius=10&amp;role=OWNER,ORGANIZATION_MEMBER&amp;card_width=364&amp;custom_title=Top%20languages" width="406" alt="Top eight programming languages by repository code size" />
</p>

## Serial tools & embedded systems

**[SkyPort · my UI branch](https://github.com/zyckx/SkyPort/compare/master...ui)**<br>
I added DTR/RTS controls, repeatable command sequences, and a live chart to this Flutter serial debugger. The branch also includes a macOS build workflow and updated integration tests.

**[GD32F450 with CLion](https://github.com/zyckx/Clion-GD32)**<br>
A board bring-up example that pairs an LED with a serial log. The LED toggles once a second, and the UART reports each change at 115200 baud.

## Agricultural imaging

In these two early prototypes, the mobile client handles the photo and displays the result. Inference runs on a separate server.

- [Apple counting](https://github.com/zyckx/apples-wrap) · Capture a photo or select one from the gallery to see how many apples the model detects.
- [Shiitake cultivation](https://github.com/zyckx/Mushroom-app) · Match a grow bag photo to a contamination category and look up disease information.

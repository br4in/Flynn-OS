# Flynn OS

A dark Obsidian theme modelled on Flynn's workstation in *TRON: Legacy*. The panels are navy, the light is cyan, and only what you are using lights up.

![Flynn OS on desktop](./images/desktop.png)

## Features

- A line of light runs around the active tab and its pane.
- When you move to another pane, the light runs down its edges once. When you switch to another app, the glow dims.
- Tasks are rings: open while there is work to do, closed and lit when done. `[/]` marks a task in progress, `[-]` a cancelled one.
- Code blocks look like terminal windows, with the language in the title bar.
- Glowing nodes and links in the graph view, on desktop.
- Oxanium for headings and interface, a plain typeface for the text of your notes.
- Optional [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) panel for glow, light color and effects.
- Dedicated layouts for iPhone and iPad.
- Callouts, highlights and code colors drawn from the same palette.
- Fonts chosen in Obsidian's settings are respected.

## iPhone and iPad

![Flynn OS on iPhone](./images/iphone.png)

![Flynn OS on iPad](./images/ipad.png)

On iPhone, Obsidian 1.16 and later can draw its bars, menus and sheets with the system interface. Those elements take their colors from the theme but not its glow. To see the full web interface, turn off **Settings → Interface → Native interface**.

## Settings

With the **Style Settings** community plugin installed, open its **Flynn OS** section to change:

- glow intensity, from off to 1.5 times the default;
- light color: cyan, white or amber;
- dimming in the background, power-on effect and graph glow, each of which can be turned off;
- the heading and interface font, Oxanium or a system font.

The plugin is optional. To change only the glow, create a CSS snippet in **Settings → Appearance → CSS snippets**:

```css
.theme-dark {
  --flynn-glow: 0.5; /* 0 = off, 1 = default, 1.5 = intense */
}
```

## Installation

### From Obsidian

Once listed in the community directory, open **Settings → Appearance → Themes → Manage**, search for **Flynn OS**, and install it.

### Manual installation

1. In Obsidian, open **Settings → Appearance**.
2. Under **Themes**, open the themes folder.
3. Create a folder named `Flynn OS` inside `.obsidian/themes/`.
4. Place `theme.css` and `manifest.json` in that folder.
5. Return to Obsidian and select **Flynn OS** in the Themes list.

## Compatibility

- Minimum Obsidian version declared in the manifest: **1.5.0**.
- Tested on Obsidian **1.16.2** and **1.8.10** for macOS, and in Obsidian's phone and tablet emulation.
- Theme mode: **Dark**. In light mode Obsidian keeps its default look.
- The power-on and checkbox animations respect the system's **Reduce motion** setting.
- Current release: **1.0.0**. See the [changelog](./CHANGELOG.md).

## Network use

None. The theme is a single CSS file with the font embedded in it.

## License

Released under the **MIT License**. See [LICENSE](./LICENSE).

The theme embeds a subset of [Oxanium](https://github.com/sevmeyer/oxanium), copyright 2019 The Oxanium Project Authors, under the **SIL Open Font License 1.1**. See [OFL-Oxanium.txt](./OFL-Oxanium.txt).

## Credits

Designed and directed by **br4in**, built with [Claude Code](https://claude.com/claude-code).

Flynn OS is an unofficial fan project inspired by *TRON: Legacy*. It is not affiliated with or endorsed by Disney.

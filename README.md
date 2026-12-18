# Gruber Darker for Waybar

A [Gruber Darker](https://github.com/blazkowolf/gruber-darker.nvim) palette for [Waybar](https://github.com/Alexays/Waybar). It is a set of GTK named colours that you import from your own `style.css`, so it works with any bar layout.

## Install

```sh
mkdir -p ~/.config/waybar/themes
curl -fsSL https://raw.githubusercontent.com/jaborvs/gruber-darker-waybar/main/gruber-darker.css \
  -o ~/.config/waybar/themes/gruber-darker.css
```

Then import it at the top of `~/.config/waybar/style.css` and use the colours by name:

```css
@import "themes/gruber-darker.css";

window#waybar {
    background-color: @bg;
    border-bottom: 1px solid @bg-alt;
}

#workspaces button.focused {
    color: @accent;
}
```

Restart Waybar to see it.

## Colours

| Name | Hex |
|---|---|
| `@bg` | `#181818` |
| `@bg-alt` | `#282828` |
| `@border` | `#453d41` |
| `@fg` | `#e4e4e4` |
| `@muted` | `#565f73` |
| `@accent` | `#ffdd33` |
| `@red` | `#f43841` |
| `@green` | `#73d936` |
| `@brown` | `#cc8c3c` |
| `@niagara` | `#96a6c8` |
| `@wisteria` | `#9e95c7` |
| `@quartz` | `#95a99f` |

Named colours do not reach Pango markup in the module `format` strings. Write the hex there, for example `<span color='#ffdd33'>`.

## Related

- [gruber-darker-foot](https://github.com/jaborvs/gruber-darker-foot): the terminal.
- [gruber-darker-sway](https://github.com/jaborvs/gruber-darker-sway): window borders and the swaybar.
- [gruber-darker-omp](https://github.com/jaborvs/gruber-darker-omp): the omp coding agent.
- [gruber-minimal-obsidian](https://github.com/jaborvs/gruber-minimal-obsidian): a minimal Obsidian theme.
- [gruber-darker-mako](https://github.com/jaborvs/gruber-darker-mako): the same palette for mako notifications.
- [gruber-darker-rofi](https://github.com/jaborvs/gruber-darker-rofi): the same palette for the rofi launcher.
- [gruber-darker-swaylock](https://github.com/jaborvs/gruber-darker-swaylock): the same palette for the swaylock-effects lock screen.
- [gruber-darker-minimal](https://github.com/jaborvs/gruber-darker-minimal): the same palette for the minimal zsh prompt.

## Credits

The palette comes from [blazkowolf/gruber-darker.nvim](https://github.com/blazkowolf/gruber-darker.nvim), based on the Emacs theme by Jason Blevins and its update by rexim. MIT licence.

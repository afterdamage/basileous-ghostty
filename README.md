# Basileous for Ghostty

Dark and light [Basileous](https://basileous.com) colour themes for the [Ghostty](https://ghostty.org) terminal.

## Install

Copy both files from `themes/` into Ghostty's themes folder:

```sh
git clone https://github.com/afterdamage/basileous-ghostty
mkdir -p ~/.config/ghostty/themes
cp basileous-ghostty/themes/* ~/.config/ghostty/themes/
```

Then pick a theme in `~/.config/ghostty/config`:

```
theme = Basileous Dark
```

Or follow the system appearance automatically:

```
theme = light:Basileous Light,dark:Basileous Dark
```

Reload the config (`ctrl+shift+,` on Linux, `cmd+shift+,` on macOS) or restart Ghostty.

## Palette

| Name      | Dark      | Light     |
|-----------|-----------|-----------|
| Stain (background) | `#150c0d` | `#f8f3f3` |
| Foreground | `#eee6e8` | `#1c1415` |
| Oxblood (selection) | `#3f1820` | `#f2d0d6` |
| Blood     | `#ff4d6d` | `#d6234a` |
| Absinthe  | `#a6f26b` | `#3f7d08` |
| Gold      | `#ffd166` | `#946500` |
| Sapphire  | `#6cb6ff` | `#1c66cc` |
| Rose      | `#ff6ac1` | `#c2288a` |
| Glacier   | `#4de8e0` | `#087a75` |
| Amethyst  | `#b48cff` | `#7c4ddb` |

## License

[MIT](LICENSE)

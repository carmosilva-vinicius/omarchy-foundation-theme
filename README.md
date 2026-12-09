# Omarchy Foundation Theme

Dark Omarchy theme inspired by Isaac Asimov's Foundation (books & Apple TV+)

![Preview](preview.png)

## Installation

Install directly using Omarchy CLI:

```bash
omarchy theme install https://github.com/carmosilva-vinicius/omarchy-foundation-theme
```

Then apply it:

```bash
omarchy theme set "Foundation"
```

## Color Palette

| Role | Value |
| :--- | :--- |
| Mode | `dark` |
| Background | `#0b0e14` |
| Foreground | `#e8e4d9` |
| Accent | `#e6a83a` |
| Selection | `#1c2638` |
| Red | `#e05d5d` |
| Yellow | `#e6b84d` |
| Orange | `#df8640` |
| Green | `#6bbf8e` |
| Cyan | `#4fc1c9` |
| Blue | `#5ea4e8` |
| Magenta | `#b584d6` |

## Wallpapers

- **Count:** 24 wallpapers in `backgrounds/`
- **Resolutions:** 3440x1440, 3840x1600, 3840x1820, 3840x1885, 3840x1967, 3840x2160, 3840x2234, 3840x2841, 6480x2160, 5376x3024 (4K / 21:9 ultrawide ready)

## Fastfetch Logo

This repository includes a custom `fastfetch-logo.txt` (`yellow` accent via `fastfetch-logo.color`) designed for use with an Omarchy `theme-set.d` hook that swaps `~/.config/fastfetch/config.jsonc` when switching themes.

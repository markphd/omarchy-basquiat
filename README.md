# Basquiat

A dark Omarchy theme built from the crowned Pez dinosaur in the reference art:
near-black sticker-sheet ground, paper-white chalk lines, crown gold, teeth red
and tail indigo.

![Basquiat palette shown in an Omarchy terminal](palette.png)

![Basquiat wallpaper: a crowned dinosaur surrounded by crowns, alien heads, a ghost, an eye and a lightning bolt on a black sticker-sheet ground](basquiat/backgrounds/1-to-repel-ghosts.webp)

## Install

Clone this repository, then run from its root:

```sh
mkdir -p ~/.config/omarchy/themes/basquiat
cp -a basquiat/. ~/.config/omarchy/themes/basquiat/
omarchy theme set basquiat
```

Written by hand, so Omarchy treats it as your own theme and applies every file
as-is. `colors.toml` is the only palette file — the terminal, btop, Chromium,
Hyprland, the shell, Neovim, Helix, VS Code and the rest are generated from it
on activation.

## What's inside

| File | Purpose |
| --- | --- |
| `basquiat/colors.toml` | Full Omarchy 4.x palette, dark mode |
| `basquiat/backgrounds/1-to-repel-ghosts.webp` | 3840×2160 wallpaper in the sticker-sheet style |
| `basquiat/preview.png` | 1920×1080 preview illustration for the theme switcher |
| `palette.png` | Terminal mockup showing every palette color, its hex and the ANSI 0–15 strip |
| `src/` | Editable SVG artwork sources, palette source and a 1080p wallpaper JPEG |

## Palette

| Key | Hex | Where it comes from |
| --- | --- | --- |
| background | `#0E0D10` | the dinosaur's black body |
| foreground | `#F2EDE3` | the chalk-white sticker outlines |
| accent | `#ECB923` | the crown |
| red | `#E0453A` | the mouth and back spikes |
| blue | `#7B77EA` | the indigo tail |
| yellow | `#F0C43A` | gold highlights |
| green | `#9BB05A` | olive accents |
| cyan | `#58A8A8` | teal accents |
| magenta | `#C777A8` | dusty rose accents |
| orange | `#E8823C` | warm accents |
| brown | `#A87653` | cardboard brown |
| muted | `#847D8D` | de-emphasized text, ANSI color 8 |

Body text (`foreground` on `background`) sits at about 16.6:1; `muted`, `blue`,
`red` and `brown` stay above 4.5:1, and every other named color is brighter.

## About the wallpaper

`1-to-repel-ghosts.webp` is an original vector homage drawn for this theme: a
black sticker-sheet ground with chalk-white crowns, alien heads, a ghost, an
eye, a lightning bolt, hand-lettered "TO REPEL GHOSTS" / "RECORDED IN NEW YORK"
/ "NON-TOXIC", and an original crowned dinosaur in the reference palette. It
does not reproduce any specific Basquiat canvas. The reference images used for
the homage remain the property of their rights holders and are not
redistributed in this theme.

The editable SVG and source preview assets live in the repository's `src/`
directory if you want to recolor or recompose the background or palette.

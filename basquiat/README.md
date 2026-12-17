# Basquiat

A dark Omarchy theme built from the crowned Pez dinosaur in the reference art:
near-black sticker-sheet ground, paper-white chalk lines, crown gold, teeth red
and tail indigo.

## Install

Clone this repository, then run from its root:

```sh
mkdir -p ~/.config/omarchy/themes/basquiat
cp -a basquiat/. ~/.config/omarchy/themes/basquiat/
omarchy theme set basquiat
```

Written by hand in `~/.config/omarchy/themes`, so Omarchy treats it as your own
theme and applies every file as-is. `colors.toml` is the only palette file — the
terminal, btop, Chromium, Hyprland, the shell, Neovim, Helix, VS Code and the
rest are generated from it on activation.

## What's inside

| File | Purpose |
| --- | --- |
| `colors.toml` | Full Omarchy 4.x palette, dark mode |
| `backgrounds/1-to-repel-ghosts.webp` | 3840×2160 wallpaper in the sticker-sheet style |
| `preview.png` | 1920×1080 preview illustration for the theme switcher |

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
does not reproduce any specific Basquiat canvas. The reference images supplied
with the request (`Sheet_JMB_BW.avif`, `Single_JMB_PezDispenser.avif`) remain
the property of their rights holders and are not redistributed in this theme.

The editable SVG and source preview assets live in the repository's `src/`
directory if you want to recolor or recompose the artwork.

<div align="center">

<a href="https://ratlabs.tech"><img src="https://raw.githubusercontent.com/labrat-0/omarchy-dot-matrice-theme/main/.github/ratlabs-banner.svg?v=202612050800" alt="RatLabs · Dot Matrice" width="100%"></a>

![omarchy](https://img.shields.io/badge/omarchy-theme-24283b?style=for-the-badge&labelColor=1a1b26&color=24283b)
![backgrounds](https://img.shields.io/badge/backgrounds-11-24283b?style=for-the-badge&labelColor=1a1b26&color=24283b)
![license](https://img.shields.io/badge/license-MIT-24283b?style=for-the-badge&labelColor=1a1b26&color=24283b)
[![ratlabs](https://img.shields.io/badge/ratlabs-lab-24283b?style=for-the-badge&labelColor=1a1b26&color=24283b)](https://ratlabs.tech)

</div>

# Dot Matrice

A monochrome Omarchy theme: near-black, soft grays and a field of dots. The interface is pure
grayscale; terminal colors are desaturated just enough to stay readable.

![Dot Matrice](preview.png)

## Install

```bash
omarchy theme install https://github.com/labrat-0/omarchy-dot-matrice-theme
omarchy theme set "Dot Matrice"
```

Or use _Install > Style > Theme_ in the Omarchy menu with the URL above.

## Make the dots move

The theme ships eighteen still backgrounds, one grid per dot color: white, ice blue, sage, amber,
soft violet, purple, rose, teal, mint, coral, steel, red, sand, dusk blue, butter, cobalt, orchid
and ash. Cycle them with `Super + Ctrl + W`.

For a live grid that glows and parts around your cursor, add the companion plugin, OmaDots:

```bash
omarchy plugin add https://github.com/labrat-0/omarchy-dot-matrice.git --enable
```

![Live dots](https://raw.githubusercontent.com/labrat-0/omarchy-dot-matrice/main/in-action.webp)

It shows only while this theme is active and follows whichever background color you pick.
Its panel of dot tiles sets the color, spacing, grid pattern, a dot pointer and window borders. See
[OmaDots](https://github.com/labrat-0/omarchy-dot-matrice) for details.

## Better together

Dot Matrice is at its best with its two companions:

- [**OmaDots**](https://github.com/labrat-0/omarchy-dot-matrice): the live wallpaper, the grid comes alive under your cursor.
- [**OmaFade**](https://github.com/labrat-0/omarchy-omafade): make windows see-through from the bar so the dots show behind your work. Videos always stay solid, and its popup picks up your dot color.

```bash
omarchy plugin add https://github.com/labrat-0/omarchy-dot-matrice.git --enable
omarchy plugin add https://github.com/labrat-0/omarchy-omafade.git --enable
```

## Redrawing the backgrounds

The eighteen backgrounds are rendered, not photographs. To change the colors or brightness, edit
`PALETTE` in `tools/render_backgrounds.py` and run:

```bash
python3 -I tools/render_backgrounds.py --alpha 0.32
```

It needs ImageMagick. Then reapply the theme (`omarchy theme set "Dot Matrice"`) to pick them up.

## Palette

| Role | Color |
| --- | --- |
| background | `#0a0a0b` |
| foreground | `#f4f4f5` |
| accent | `#e4e4e7` |
| muted | `#7a7a80` |
| lines | `#1c1c1f`, `#2a2a2e` |

## Remove

```bash
omarchy theme remove dot-matrice
```

## License

MIT. The backgrounds are original renders made for this theme.

---

<div align="center">

<a href="https://github.com/labrat-0"><img src="https://raw.githubusercontent.com/labrat-0/omarchy-dot-matrice-theme/main/.github/ratlabs-footer.svg?v=202612050800" alt="Very little is needed to make a happy life. Marcus Aurelius" width="100%"></a>

<sub>Built by <a href="https://github.com/labrat-0">Mick Donahue</a> at <a href="https://ratlabs.tech">RatLabs</a> · <a href="https://mickdonahue.io">write-ups</a></sub>

</div>

# Nous

A dark [Omarchy](https://omarchy.org) theme taken from the colours of the
[Nous Research](https://nousresearch.com) website: ink-navy panels, a bright
Hermes-blue accent, and backgrounds dithered down to four colours like the
image tiles on that site.

![Nous theme](screenshot.png)

## Install

```bash
omarchy theme install https://github.com/viniemm/omarchy-nous-theme
```

Or open the Omarchy menu (<kbd>Super</kbd> + <kbd>Alt</kbd> + <kbd>Space</kbd>),
choose **Install › Style › Theme** and paste the URL.

## Palette

![Palette](palette.png)

| Role | Hex | Taken from |
|---|---|---|
| Background | `#0D0D24` | Page background |
| Lighter background | `#25253A` | Card fill |
| Accent / active border | `#3333F5` | Card border |
| Selection | `#000091` | Image tile base |
| Foreground | `#F2F2F2` | Body text |
| Light / dim foreground | `#B6B6F1` / `#9999D2` | Hermes wing logo |
| Muted | `#616191` | `--hermes-color-neutral` |

The terminal colours (red `#F24C4C`, orange `#F27900`, yellow `#F2F200`,
green `#00F279`, cyan `#00F2F2`, blue `#8080F8`, magenta `#F200F2`) come from
the site's `--hermes-color-*` stylesheet variables. Red and blue are lightened
slightly so they stay readable on the navy.

The theme ships only `colors.toml`. Omarchy generates the config for each app
(terminals, btop, Neovim, Hyprland, the shell and so on) from it.

## Backgrounds

Three original backgrounds, each dithered with an 8×8 ordered dither down to
four colours (`#0D0D24`, `#000091`, `#3333F5`, `#B6B6F1`) over a faint
`#17172D` dot grid:

| Orb | Rings | Mist |
|---|---|---|
| ![Orb](backgrounds/nous-1-orb.webp) | ![Rings](backgrounds/nous-2-rings.webp) | ![Mist](backgrounds/nous-3-mist.webp) |

To dither your own wallpaper in the same style with ImageMagick:

```bash
magick -size 1x1 xc:'#0D0D24' xc:'#000091' xc:'#3333F5' xc:'#B6B6F1' +append clut.png
magick input.jpg -colorspace gray -resize 1280x720^ -gravity center -extent 1280x720 \
  -ordered-dither o8x8,4 clut.png -clut -filter point -resize 200% output.webp
```

Put the results in `~/.config/omarchy/backgrounds/nous/` and cycle through
them with `omarchy theme bg next`.

## Credits

This is an unofficial fan theme. It is not affiliated with or endorsed by Nous
Research. The colours are sampled from their public website.

## License

[MIT](LICENSE)

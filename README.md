# Xujie Yuan — Academic Homepage

Source for [xujieyuan.github.io](https://xujieyuan.github.io).

Run locally with:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

## Layout

| Path | Contents |
| --- | --- |
| `index.html` | The whole page: About, News, Publications, Experience, Service and Teaching |
| `stylesheet.css` | Styles |
| `images/avatar.jpg` | Profile photo |
| `images/paper/` | Publication thumbnails |
| `images/logo/` | Institution logos |
| `images/experience/` | Footer background |
| `images/icon/` | Custom cursors |
| `resource/` | CV and research statement |

## Notes

- The Projects and Awards sections are commented out in `index.html`, each with its
  content preserved inside the comment so it can be restored by uncommenting.
  Restoring Awards also means re-adding its link to `.section-drip-nav` at the top.
- Publication tags live in the `data-tags` attribute of each `<tr>` in the publications
  table; the filter buttons and their counts are derived from those values automatically.
- Below 680px the About header and the publication rows stack into a single column
  (`stylesheet.css`). Those cells carry inline `width` attributes, so the stacking rules
  need `!important` to override them.
- The footer background is served as four files: `background.jpeg` plus
  `background-960.webp`, `background-1440.webp`, and `background-1920.webp`, all 16:9.
  The footer text is white, so `.mountain-stage::after` lays a dark scrim over the lower
  half and `object-position: center 85%` favours the darker rock. To swap the photo,
  replace the four files and keep the 16:9 ratio.

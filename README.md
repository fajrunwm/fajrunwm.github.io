# fajrunwm.github.io

Personal website of Fajrun Wahidil Muharram, served by GitHub Pages at <https://fajrunwm.github.io>.

It is a single static page with a fixed left sidebar (resume style). There is no build step.

| What | File |
| --- | --- |
| All text and sections | `index.html` |
| Colours, fonts, layout | `assets/css/style.css` (sidebar colour is `--brand` at the top) |
| Mobile menu, active-section highlight, image zoom | `assets/js/main.js` |
| Images | `assets/img/` (`projects/`, `maps/`, `prof_pic.jpg`) |
| CV PDF | `assets/pdf/CV_Fajrun_Wahidil_Muharram.pdf` |

When adding an image, give the `<img>` its `width` and `height` so the page does not jump while images load. Add `data-zoom` to make it open in the lightbox.

The source for CV text is the private `fajrunwm/cv` repo.

## Preview locally

```
py -3.13 -m http.server 4100 --directory .
```

Then open <http://127.0.0.1:4100>.

## Deploy

Push to `main`. In the repo settings, set **Pages → Source** to "Deploy from a branch", `main`, `/ (root)`.

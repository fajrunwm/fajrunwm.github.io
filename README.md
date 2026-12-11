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

## Changing the CSS or JS

GitHub Pages tells browsers to keep `style.css` and `main.js` for 10 minutes. A visitor can then get the new `index.html` with the old CSS, and the page looks broken. To stop that, `index.html` loads both files with a version number:

```html
<link rel="stylesheet" href="assets/css/style.css?v=20261211">
<script src="assets/js/main.js?v=20261211"></script>
```

Whenever you change `style.css` or `main.js`, set `v=` in both lines to the date of the change (`YYYYMMDD`; add `b`, `c`… for a second change on the same day) and push the three files together. The `index.html` page itself can still be cached for up to 10 minutes, so wait that long or reload before judging a change on a phone.

To update the CV PDF, build the web copy in the `fajrunwm/cv` repo (`py -3.13 scripts/build_academic.py --web`, then save it as PDF) and copy it over `assets/pdf/CV_Fajrun_Wahidil_Muharram.pdf`.

## Preview locally

```
py -3.13 -m http.server 4100 --directory .
```

Then open <http://127.0.0.1:4100>.

## Deploy

Push to `main`. In the repo settings, set **Pages → Source** to "Deploy from a branch", `main`, `/ (root)`.

# Portfolio

Manzo's portfolio site, plus web designs, each in its own folder and served by GitHub Pages.

Live: https://mmbalbuenajr-hue.github.io/Portfolio/

The root `index.html` is the portfolio itself (retro CRT terminal theme). Its images, videos, 3D model and sprites live in `assets/`. Script libraries (GSAP, Lenis, three.js) load from jsDelivr.

| Project | Live |
| --- | --- |
| Aequitas Law | https://mmbalbuenajr-hue.github.io/Portfolio/Aequitas/ |
| Ottoline Booksellers | https://mmbalbuenajr-hue.github.io/Portfolio/Ottoline/ |
| Ashline Freight | https://mmbalbuenajr-hue.github.io/Portfolio/Ashline/ |
| AERIS ONE | https://mmbalbuenajr-hue.github.io/Portfolio/Aeris/ |
| THAIKO · Thai street kitchen | https://mmbalbuenajr-hue.github.io/Portfolio/Thaiko/ |
| Blendy · Real fruit smoothies | https://mmbalbuenajr-hue.github.io/Portfolio/Blendy/ |
| Lumen Model Management | https://mmbalbuenajr-hue.github.io/Portfolio/Lumen/ |
| Oriel Ward · Lumen House | https://mmbalbuenajr-hue.github.io/Portfolio/OrielWard/ |
| Ember & Fir · Deepwood Forest House | https://mmbalbuenajr-hue.github.io/Portfolio/Ember&Fir/ |

## Adding a project

1. Put the site in a new top-level folder, e.g. `NewProject/`, with `index.html` at its top and relative asset paths.
2. Add a 16:10 `cover.jpg` (about 800×500) to that folder.
3. In the root `index.html`, copy an `<a class="project">` block and change the folder, title, year and description.

The site appears at `https://mmbalbuenajr-hue.github.io/Portfolio/NewProject/`. Folder names are case-sensitive in the URL.

`.nojekyll` makes Pages serve every file as it is.

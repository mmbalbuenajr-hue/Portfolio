# Lumen Model Management

A one-page concept site for a fashion editorial and model management agency.

- **Hero:** a scroll-driven 3D card spin over a red studio backdrop.
- **Numbers:** stat cards that break out of a rotating prism into a 2 × 2 grid.
- **Agency:** copy beside an auto-playing, story-style photo viewer.
- **Recent campaigns:** a 3D poster fly-through that hands off to a sideways-scrolling row of 12 campaigns, with outlined text drifting the other way.
- **Four ways we work:** a scroll-scrubbed model walking in place while the four services slide past, changing outfit for each one.
- **Booking:** a call to action with a 3D tilt-on-hover photo.
- **Footer:** newsletter sign-up, links and a horizontal Instagram strip.

A fine animated film grain sits over the whole page.

## Running it

Plain HTML, CSS and JavaScript with no build step. Open `index.html` through any static server. Asset paths are relative, so the folder works from any sub-path.

External: Google Fonts (Anton, Outfit, Syncopate) and Lenis smooth scroll from jsDelivr. The page still works without Lenis.

## Newsletter form

On Netlify the sign-up goes to Netlify Forms (form name `newsletter`). Everywhere else, including GitHub Pages, it shows a short message pointing to the bookings email instead.

## Assets

- `assets/walk/`: 150 cut-out frames for the walking sequence.
- `assets/stories/`, `assets/row/`, `assets/ig/`, `assets/covers/`: photos.
- `assets/*.svg`, `assets/glitch.*`: hero graphics and texture video.

Design: internetdesign.sg 2026

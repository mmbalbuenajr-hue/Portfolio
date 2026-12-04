# Ember & Fir · Deepwood Forest House

A one-page concept site for Deepwood, a cedar, concrete and glass house in a fir forest, let by Ember & Fir. The whole page is one film of the house that plays as you scroll: from the drive, in through the glass to the lounge, then the kitchen, the bedroom and the balcony at sunset.

- **Hero:** the house from the drive, the name set huge in Inter Tight, glass nav pills for each room and a "book a stay" button.
- **The tour:** each room pauses with a frosted-glass card. Pulsing dots sit on its standout features (the faucet, the stone island, the glass wall and so on); click one to open a card with a close-up photo.
- **Keep going:** a round button that glides to the next room, and back to the top from the balcony. The nav pills jump straight to a room.
- **Footer:** the balcony loops faintly on a dark background behind the closing line, the room links, the stay details and the Ember & Fir wordmark.
- **Finish:** a fine animated film grain over the whole page and a light dark veil over the film.

## What's in the folder

```
index.html              the whole page: markup, styles and the script (scroll film, room cards, pointers, booking form)
cover.jpg               portfolio thumbnail (800×500)
assets/
  images/
    plate.jpg           the first frame, shown while the film loads
    thumb-*.jpg         thumbnails for the two pointers on the outside of the house
    f-*.jpg             close-ups for the room pointers, made with OpenArt
    foot-poster.jpg     still for the footer loop
  video/
    house-hd.mp4        the house film for desktops (1920×1080, 48 fps)
    house-sd.mp4        the house film for phones (1280×720, 48 fps)
    foot-loop.mp4       the seamless balcony loop behind the footer
```

## Running it

Plain HTML, CSS and JavaScript with no build step. Serve the folder with any static server (for example `python3 -m http.server`) and open `index.html`. All asset paths are relative, so the folder works from any sub-path, including GitHub Pages and Netlify Drop.

External: GSAP 3.12.5 with ScrollTrigger and ScrollToPlugin from jsDelivr, and Inter Tight from Google Fonts.

## Motion

The film is a normal video moved to the right moment by the scroll, so the browser's own decoder does the work. Each film has a keyframe every 8 frames to keep those jumps quick. The footer loop only downloads as you near it and only plays while it is on screen. Visitors who ask for reduced motion get a still page: no film, no grain movement and no pulsing dots.

## Booking form

On Netlify the form posts to Netlify Forms (form name `booking`, with a honeypot field). Everywhere else, including GitHub Pages, it prepares the request as an email to open in your mail app or copy, with a short note explaining why.

## Before launch

Ember & Fir, the logo, the email address, the location, the guest count and the room sizes are placeholders.

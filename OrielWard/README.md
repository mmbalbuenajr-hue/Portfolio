# Oriel Ward · Lumen House

A one-page concept site for Oriel Ward, an architecture studio, presenting Lumen House: a two-storey villa with white render, charcoal bands and deep, lit eaves. The whole house is a live 3D model that the camera walks around as you scroll.

- **Hero:** the villa under a blue sky, with the headline set on the sky above it.
- **Section:** the house cut open to show both floors and the eaves.
- **Material:** render, charcoal fascia with lit soffits, and teak louvres.
- **Evening:** a switch that turns the sky to dusk and lights the soffits, wall lights, steps and pool.
- **Inside:** a walk up the front steps; the pivot door swings open and the camera tours four rooms, with paintings and textiles made in OpenArt.
- **Plan:** a top-down view of both floors.
- **Commission:** an enquiry form beside the pool and fire lounge.

## Running it

Plain HTML, CSS and JavaScript with no build step. Serve the folder with any static server (for example `python3 -m http.server`) and open `index.html`. All asset paths are relative, so the folder works from any sub-path.

External: three.js 0.170 (with its GLTFLoader, meshopt decoder and post-processing passes) from jsDelivr, and Inter from Google Fonts.

## Enquiry form

On Netlify the form posts to Netlify Forms (form name `enquiry`). Everywhere else, including GitHub Pages, it prepares the enquiry as an email for you to open in your mail app or copy, with a short note explaining why.

## Assets

- `assets/models/people/`: six people, made with Meshy.
- `assets/models/props/car.glb`: the car in the carport, made with Meshy.
- `assets/models/plants/`: tree, shrub, flowering shrub, spiky plant and boulder for the planting beds, made with Meshy.
- `assets/images/`: the living-room and bedroom paintings, plus the rug and knit textures, made with OpenArt.

The house, hedges, lawn, palms and pool are built in code.

Design: internetdesign.sg 2026

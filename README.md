# David John - Engineering Portfolio

A responsive personal engineering portfolio built with semantic HTML, CSS, and a tiny JavaScript file. No build step or framework required.

## Run locally

Open `index.html` in a browser. For a local server, run:

```sh
python -m http.server 8000
```

Then visit http://localhost:8000.

## Structure

- `index.html`: page content and semantic structure
- `styles.css`: layout, colors, typography, responsive behavior, and CSS illustrations
- `drawings.html`: component drawing library
- `script.js`: accessible mobile navigation and current footer year
- `assets/images/`: optimized project photos, CAD/simulation images, and schematic views
- `assets/videos/`: short MP4 demonstrations for the drone, robot simulation, and Ni Lab instruments

The Ni Lab, AERO Liquid Propulsion, Duke EV electronics and early-stage autonomy, wheel-legged robot, drone hangar, and Maglev cards open project pages. Potato Head is a linked design study with a dedicated mechanism case study. AERO's deluge process documentation is included in the Liquid Propulsion case study; hardware implementation is being carried forward by another engineer. Project pages distinguish design, fabricated prototypes, bench observations, and work still in progress. Relevant pages and the Spinosaurus study card link to nine Onshape CAD documents; access depends on each document's sharing settings.

## Adding video

Static hosting can serve video files directly; no backend is needed. For a short local clip, put a compressed MP4 in `assets/videos/` and embed it with the HTML `<video controls playsinline preload="metadata">` element. Add a poster image and captions when useful. Large clips can slow down the repository and page; an unlisted YouTube or Vimeo embed is an alternative.

## Live website

The portfolio is published at https://reallybigshoe.github.io/engineering-portfolio/ using GitHub Pages from the `main` branch root. No compilation step is needed.

## Résumé versions

Every page links two current one-page résumés:

- Mechanical design: `assets/David_John_Resume_Mechanical_Design_Dec2026.pdf`
- Electronics design: `assets/David_John_Resume_Electronic_Design_Dec2026.pdf`

The earlier `David_John_Resume_Nov2026.pdf` and `David_John_Resume_Dec2026.pdf` stay in `assets/` so existing external links keep working.

## Source repositories

- [Needle actuator code](https://github.com/ReallyBigShoe/ni-lab-needle-actuator)
- [Torsion controller code](https://github.com/ReallyBigShoe/ni-lab-torsion-actuator)
- [Magnetometer code](https://github.com/ReallyBigShoe/ni-lab-magnetometer)
- [Maglev development code](https://github.com/ReallyBigShoe/maglev-controller)
- [DEV telemetry code](https://github.com/ReallyBigShoe/Duke-Electric-Vehicles-Telemetry)
- [Wheel-legged robot simulation code](https://github.com/ReallyBigShoe/General-Robotics-Lab-Getting-started-project-)

## Component drawing library

`drawings.html` contains nine enlarged sheet previews, PDF downloads, and native Onshape drawing links. Each drawing covers one representative part with selected nominal dimensions. The Potato Head prototype was printed in PLA, with injection moulding considered in the design.

The drone mount, bench power-supply enclosure, and torsion bracket sheets are Revision B interface studies. They carry associative, model-derived dimensions for selected bores, centre pitches, and offsets, in millimetres.

All nine sheets are prototype studies, not fully defined manufacturing releases. General PLA/FDM tolerances are proposed targets that require first-print fit verification. Hole diameters apply only to the measured features shown; repeated-hole, threaded-fit, bearing-fit, and press-fit requirements are not specified.

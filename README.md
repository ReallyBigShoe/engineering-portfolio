# David John — Engineering Portfolio

A responsive personal engineering portfolio built with semantic HTML, CSS, and a tiny JavaScript file. No build step or framework required.

## Run locally

Open `index.html` in a browser. For a local server, run:

```sh
python -m http.server 8000
```

Then visit http://localhost:8000.

## Before publishing

1. Confirm project descriptions, dates, and ownership with teammates and mentors before publication.
2. Add future test footage as it becomes available; current short clips and project photos are included.

## Structure

- `index.html`: page content and semantic structure
- `styles.css`: layout, colors, typography, responsive behavior, and CSS illustrations
- `script.js`: accessible mobile navigation and current footer year
- `assets/images/`: optimized project photos, CAD/simulation images, and schematic views
- `assets/videos/`: short MP4 demonstrations for the drone, robot simulation, and Ni Lab instruments

The Ni Lab, AERO Liquid Propulsion, Duke EV electronics and early-stage autonomy, wheel-legged robot, drone hangar, and Maglev cards open project pages. Potato Head is a linked design study with a dedicated mechanism case study. AERO's deluge process documentation is included in the Liquid Propulsion case study; hardware implementation is being carried forward by another engineer. Project pages distinguish design, fabricated prototypes, bench observations, and work still in progress.

## Adding video

Static hosting can serve video files directly; no backend is needed. For a short local clip, put a compressed MP4 in `assets/videos/` and embed it with the HTML `<video controls playsinline preload="metadata">` element. Add a poster image and captions when useful. Large clips can make the repository and page slower, so an unlisted YouTube or Vimeo embed is another option when you are comfortable using an external host.

## Live website

The portfolio is published at https://reallybigshoe.github.io/engineering-portfolio/ using GitHub Pages from the `main` branch root. No compilation step is needed.


## Portfolio improvements

- The homepage links three result highlights to the supporting case studies.
- Ni Lab and AERO include numbered, keyboard-accessible section navigation.
- Main descriptions use 16px text; supporting captions use 14px text.
- Ni Lab section numbering runs from 01 through 06.
- Nine supplied Onshape CAD links are included in the relevant project sections and the Spinosaurus study card. The shearing experiment corresponds to the Ni Lab torsion machine.
- Source links are included for the needle actuator, torsion controller, magnetometer, and Maglev development snapshot, plus the existing DEV telemetry and wheel-legged robot repositories.
- Onshape public viewing permissions have not been verified; the links retain the exact supplied document, workspace, and element IDs.

## Source repositories

- [needle actuator code](https://github.com/ReallyBigShoe/ni-lab-needle-actuator)
- [torsion controller code](https://github.com/ReallyBigShoe/ni-lab-torsion-actuator)
- [magnetometer code](https://github.com/ReallyBigShoe/ni-lab-magnetometer)
- [development code](https://github.com/ReallyBigShoe/maglev-controller)
- [DEV telemetry code](https://github.com/ReallyBigShoe/Duke-Electric-Vehicles-Telemetry)
- [robot simulation code](https://github.com/ReallyBigShoe/General-Robotics-Lab-Getting-started-project-)

## Engineering application pass

Specific project titles and the Ni Lab / DEV engineering summaries emphasize requirements, personal contributions, design decisions, demonstrated results, and remaining validation. Maglev is consistently identified as prototype hardware and a planned full feedback loop. New measurements or manufacturing drawings have not been invented.

## Component drawing library

`drawings.html` contains nine enlarged sheet previews, public PDF downloads, and native Onshape drawing links. PLA/FDM notes include proposed general tolerances and first-print fit verification. The Potato Head case study now records the owner's confirmation that the prototype was printed in PLA and considered injection moulding. Each drawing covers one representative part with selected nominal dimensions.

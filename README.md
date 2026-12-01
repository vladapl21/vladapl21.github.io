# vladapl21.github.io

My personal site: experience and projects laid out on a chessboard that stands on a coffee table in a living room. Half the pieces, white and black, open a section; the gold boxes around them are a detection-style overlay computed from the 3D scene. Left alone, the page cycles pop-up labels through the sections, and the camera drifts back home a few seconds after you stop dragging it.

Live at https://vladplyushchenko.netlify.app/ (also still served by GitHub Pages at https://vladapl21.github.io/)

## Editing

All of the text lives in `js/content.js`. Each entry sits on one piece, named by colour and starting square (`side: 'black', from: 'd8'` is the black queen). Change its `title`, `bullets`, `links` and so on there, and the board, the side panel and the plain page all update. To move a section to a different piece, change `side` and `from`.

| File | What it does |
| --- | --- |
| `js/content.js` | Every word on the site, plus which piece each section sits on |
| `js/main.js` | Index, side panel, plain page, address-bar routing |
| `js/board.js` | 3D scene, camera, clicking pieces, detection boxes, idle pop-ups |
| `js/room.js` | The living room: table, sofa, window, shelves, lamp, and the easter eggs |
| `js/chess.js` | The starting position |
| `js/pieces.js` | Chess piece shapes, generated in code |
| `css/site.css` | All styling |
| `vendor/three.js` | three.js, bundled so the site needs no CDN |

## Running it locally

There is no build step. Serve the folder and open it:

```
python -m http.server 8000
```

Then go to http://localhost:8000. Opening `index.html` straight from disk will not work, because browsers block JavaScript modules on `file://`.

## Deploying

There is nothing to build. GitHub Pages serves the `main` branch as it is, and `netlify.toml` tells Netlify to do the same (publish the repo root, no build command). Once the repo is linked to a Netlify site, every push to `main` updates both.

## The loading screen

While the 3D scene is built, the detector looks round the room: one at a time it picks out the things on the table (coffee, a shuttlecock, the ace of spades, a dartboard, the race car, eggs Benedict) as line drawings with a gold box and a label. When the scene is ready it finds the chessboard, holds for a beat and moves in. The round starts on a different object each visit, at least three objects are shown, and the screen removes itself if the main script ever fails. Its markup and drawings are at the top of `index.html`; the timing is `SLOT` in `js/main.js` and the 1.05s in `css/site.css`.

## The opening callout

When the page first loads, the featured piece (mychessprep.com, on the black queen) gets a detection-style callout: its gold tag, a dark panel of text and a gold line back to its box, which pulses. It goes away for good as soon as any section is opened, or after 30 seconds, and the idle pop-ups take over. The words are the `showcase` entry in `js/content.js`; move that entry to another piece to feature something else.

## Speed

The site is tuned to start quickly and stay smooth on phones:

- The room's several hundred objects are fused into a few dozen, and each chess piece is one object.
- Shadows are redrawn only on frames where a piece moves.
- Phones and tablets get a lighter version: lower resolution, smaller textures and shadow map, simpler materials.
- If a device still can't keep up, the resolution steps down automatically.
- The scene is uploaded to the graphics card before the intro starts, then fades in.
- Drawing stops while a dialog covers the scene.

## Screenshots

Project screenshots live in `img/projects/` and are listed under `media` in `js/content.js`. They load only when their section is opened.

## Easter eggs

The room is dark on purpose, with one lamp on the board. Drag around to find: a UCLA banner over the back of the sofa, eggs Benedict, an ace-king of spades with poker chips, a dartboard, skis in the corner, a badminton racket and shuttlecock, a model racing car, a bowl of golf balls, a chess clock, and the moon in the window. They are all built in `js/room.js`.

## Notes

- `#plain` in the address bar shows everything as an ordinary page. Browsers without WebGL get that page automatically.
- Colours are UCLA blue (`#2774AE`) and gold (`#FFD100`). The banner spells the name in a plain varsity face; the site does not use UCLA's logos.
- Fonts are Sofia Sans, Sofia Sans Extra Condensed and Graduate (all SIL Open Font License), served from `fonts/`. Graduate is only used for the lettering on the banner.

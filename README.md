# Ijulu UAV Builder

A parametric design tool for a small fixed-wing UAV. Drag sliders and watch the fuselage blueprint, rib sections, wings, tail, clamp pods, belly camera and 3D wireframe update live.

Pure HTML, CSS and JavaScript. No framework, no bundler, no dependencies.

## Quick start

You need a browser. That's it.

**Option 1: just open it**

```
git clone https://github.com/<you>/ijulu-uav-builder.git
cd ijulu-uav-builder
open index.html        # macOS. On Linux use xdg-open, on Windows use start
```

**Option 2: serve it locally** (any static server works)

```
python3 -m http.server 8000     # then open http://localhost:8000
# or, with Node:
npm start                       # runs "npx serve ."
```

**Run the checks** (Node 18+, nothing to install):

```
npm run check    # syntax-checks every JS file
npm test         # smoke test of the geometry maths
```

## What's in it

| Tab | What you can do |
|---|---|
| **Fuselage** | Adjust overall height and width, plus the height at every 50 mm along the body. Blueprint with round and flat-bottom variants, top view, a 3D check, an editable rib list (up to 20) and rib sections. |
| **Wings** | Span, chords, position, thickness, wing height on the body, trailing-edge taper and controllable ailerons (chord, span range, roll command). |
| **Tail** | Horizontal stabiliser and fin sizes. |
| **Clamp pods** | Two mirrored side bulges for a launcher clamp. Position, size, stick-out and curve shape. |
| **Camera** | A belly camera recessed in a rounded pocket. Tilt-down angle, lens size, position, setback and corner roundness. |
| **Ribs (PVC)** | Rib design for corrugated PVC sheet: thickness, flute direction, cross-laminating, lightening holes, camera notch and a cut list. |
| **All together** | One 3D assembly. Toggle wings, tail, pods and camera on or off. |

Every control, range and default is listed in [docs/FEATURES.md](docs/FEATURES.md).

## Project layout

```
ijulu-uav-builder/
├── index.html            Page structure and script loading order
├── css/style.css         Light and dark theme variables
├── js/
│   ├── config.js         Colours, base fuselage profile, default state S
│   ├── geometry.js       Pure maths: heights, rings, pods, camera pocket, rib shapes, airfoils
│   ├── helpers.js        SVG snippets (text, lines, dimensions) and UI builders
│   ├── draw-fuselage.js  Blueprint and rib sections grid
│   ├── draw-wing-tail.js Wing plan, root airfoil, ailerons, tail
│   ├── draw-pods-camera.js  Pod and camera tab drawings
│   ├── draw-ribs.js      PVC rib drawing and cut list
│   ├── draw-3d.js        Wireframe 3D renderer
│   ├── ui.js             Builds all sliders, buttons and tabs
│   └── main.js           redraw() and startup
├── tests/smoke.js        Node smoke test for config.js + geometry.js
├── docs/
│   ├── FEATURES.md       Every control with range and default
│   ├── GEOMETRY.md       How the shapes are calculated
│   └── ROADMAP.md        Known limits and ideas
├── package.json
├── LICENSE
└── .gitignore
```

## How it works (60 seconds)

1. All editable values live in one object, `S`, defined in `js/config.js`.
2. A slider changes a value in `S` and calls `redraw()` (in `js/main.js`).
3. `redraw()` runs `prep()` (recomputes the height curve) and then every `draw*()` function, which rebuilds its SVG from `S`.
4. The 3D view is a small wireframe renderer in `js/draw-3d.js`. It projects 3D points to 2D with a yaw and pitch, no libraries.

The scripts are plain `<script>` tags, so files share globals. The load order in `index.html` matters: each file can use anything defined above it.

## Tinker with it

**Change a default.** Edit `init()` in `js/config.js`. For example, move the clamp pods forward by changing `p:{... d:290 ...}`. Reload the page.

**Add a slider.** Add it in `js/ui.js`:

```js
sl(cF, 'My slider', 0, 100, 1, () => S.myValue, v => S.myValue = v, ' mm');
```

Add `myValue` to `init()` in `config.js`, then use `S.myValue` wherever you draw. The slider redraws everything for you, and "Reset all" restores it automatically.

**Add a new tab.**
1. Add a `<div id="pX">` panel in `index.html` with a control div and an `<svg>`.
2. Add `X:'My tab'` to the `TN` object in `js/ui.js`.
3. Write a `drawX()` function and call it from `redraw()` in `js/main.js`.

**Change the fuselage shape.** The base curve is `prof(d)` in `js/config.js`. The sliders edit height points on top of it. See [docs/GEOMETRY.md](docs/GEOMETRY.md).

## Good to know

- Sizes are **starting estimates** taken from a reference drawing (600 mm long, 90 mm tall, 80 mm wide at the midsection). Check every number against your real parts before cutting material.
- The wing span (1000 mm), stabiliser, aileron size and camera settings are placeholders. Set your own.
- The 3D view is a **wireframe**. It does not hide back lines, and it is a design aid, not an aerodynamic or structural simulation.
- Camera pocket depth can get tight in thin noses. The Camera tab warns you.

## Contributing

Fork, make a branch, change something, run `npm run check && npm test`, open a pull request. Keep it dependency-free so anyone can open `index.html` and go.

## License

MIT. See [LICENSE](LICENSE). Add your own name in the copyright line.

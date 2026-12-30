# Forwardsols: landing page recreation

A recreation of a SaaS and agency landing page in plain HTML, CSS and JavaScript. There are no frameworks, no build step and no dependencies. The particle network, starfield, scroll reveals and carousels are all drawn with the Canvas API or plain JavaScript.

I built it to practise rebuilding a real site's layout and motion from scratch, using my own code and assets.

**Live:** https://forwardsols.vercel.app

## Features

- **Hero background:** a canvas particle network. Nodes drift, link to their neighbours and move away from the cursor.
- **About section:** the heading splits open as you scroll, and the paragraph shows through the gap.
- **Preloader:** a starfield loading screen with the wordmark and a progress bar.
- **Client logos:** a bracket and glow animation fades into a starfield section in place, with no extra scroll stop.
- **Navigation:** mega menus that work with the keyboard, a slide-in drawer on mobile, a skip link and visible focus states.
- **Components:** a tabbed tech-stack grid, a testimonial carousel, and a stats carousel with SVG dashboard mockups.
- **Contact form:** every field is labelled for screen readers. Submitting is handled in the browser only.
- **Reduced motion:** every animation checks `prefers-reduced-motion`.
- **Performance:** canvases pause when they scroll out of view or the tab is hidden. Particle links use a spatial grid, so the lookup stays fast with many nodes, and canvas resolution follows `devicePixelRatio` (capped at 2).

## Tech stack

- HTML5 with ARIA where it is needed
- CSS3: custom properties, Grid, Flexbox, `clip-path`, `clamp()`
- JavaScript: Canvas API, IntersectionObserver, no libraries

## Files

```
.
├── index.html    # Page shell
├── render.js     # Builds the page body
├── script.js     # Interactivity and canvas animations
├── styles.css    # All styling
└── README.md
```

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/ahmedabbas52233-a11y/Forwardsols.git
cd Forwardsols
python3 -m http.server 8000
```

Then visit http://localhost:8000. Keep all the files in the same folder, because `index.html` loads the others by relative path.

## Browser support

Built for current Chrome, Firefox, Safari and Edge. `-webkit-` prefixes cover `backdrop-filter`, `background-clip: text` and `user-select` in Safari.

## Notes

This is an independent recreation made for learning. All code, assets and copy are my own. It is not affiliated with any real company and does not reuse anyone else's code or assets.

## License

MIT

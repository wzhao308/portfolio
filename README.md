# Wesley Zhao | Portfolio

**Live site: [wesley-zhao.netlify.app](https://wesley-zhao.netlify.app)**

My personal portfolio: an animated pixel-art racetrack that runs live behind the page. Each project and job has its own car, day turns to night as you scroll, and clicking around is encouraged.

## Run it locally

There is no build step. Serve the folder and open it in a browser:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## How it works

- `index.html` holds the page, styles, and scene code.
- The scene is 3D, built with [three.js](https://threejs.org), with every car and character modeled in code.
- A shader pass then inks the outlines and snaps each pixel to a limited palette, which gives the pixel-art look.
- Resolution steps down automatically on slower devices, and the animation starts paused for visitors who prefer reduced motion.

## Deploy

It is a static site, so any static host works. `netlify.toml` is included for Netlify.

## Credits

three.js (MIT License). Jersey 10 and Nunito fonts (SIL Open Font License).

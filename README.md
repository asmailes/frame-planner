# Plumb

A single-page web app for planning picture frames on a wall. Works on desktop and phone browsers.

- Set the wall by size, or upload a straight-on photo of it
- Keep an inventory of frames, either empty or with art
- Drag frames by hand (with snapping), lock them, turn them, or type exact positions
- Auto-arrange as a gallery mix, grid or row, with shuffle, frame count and spacing
- Get recommendations for the space, plus a hanging list with measurements

## Run it

There's no build step. Open `index.html` in a browser.

The live version is hosted on Vercel and served at [axlepm.com/plumb](https://axlepm.com/plumb). The `axlepm.com` project forwards `/plumb` to this one, so a separate script or stylesheet with a relative link would be looked up in the wrong project. Keep the whole app in `index.html`.

Layouts are saved in the browser's local storage on each device, and uploaded images in IndexedDB. Neither is sent to a server.

## The old address

The tool used to live at `frameplanner.axlepm.com`. The redirects in `vercel.json` send visitors to the new address, and `move.html` hands over work saved in their browser at the old one. It can be removed after 30 June 2027: the `TODO` in `index.html` lists what to delete.

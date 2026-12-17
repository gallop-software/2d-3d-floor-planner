# 2D/3D Floor Planner

[![2D/3D Floor Planner](public/screenshot.jpg)](https://2d-3d-floor-planner.gallop.software)

Describe a room and see it drawn to the inch, as a 2D plan and a 3D model side by side. A second workspace turns a cabinet into a 3D drawing and the files a CNC router cuts from.

**Demo:** [2d-3d-floor-planner.gallop.software](https://2d-3d-floor-planner.gallop.software)  
**Repository:** [github.com/gallop-software/2d-3d-floor-planner](https://github.com/gallop-software/2d-3d-floor-planner)  
**Category:** 2D/3D Floor Planner  
**Type:** App  
**Stack:** React, Three.js  
**Style:** Minimal, Light  
**Industry:** Construction, Home Services  
**License:** MIT

## Pages

- [Cabinet CAD](https://2d-3d-floor-planner.gallop.software/cad/)

## Why this planner

Most room planners make you drag boxes around until they look about right. Here you give the measurements in plain words, and the AI writes them down exactly: a 36 inch sink base, a window 43 and a half inches off the floor, a 24 inch dishwasher beside it.

Both views are drawn from that one description, so the plan and the model always agree. Move a wall, and it moves in both.

> Say the measurements. See the room.

## Features

- **Two views, one room**: the 2D plan and the 3D model are drawn from the same file and never disagree
- **True to the inch**: feet and inches or plain inches, with a switch between them
- **Click to measure**: pick any wall, window, room or cabinet in either view to see its size
- **Side by side**: show the plan, the model, or both at once
- **Cabinet CAD**: one cabinet becomes a 3D drawing you can pull apart, with every cut size
- **Cut files**: cut sheets (DXF) and router programs (G-code), with a preview of the tool's path
- **Mistakes caught early**: a layout that makes no sense gives a clear message and not a broken picture
- **Made for AI**: a whole home is one readable file, with rules that tell Gallop how to edit it
- **Nothing to run**: no server, no database and no accounts

## What people make with it

- **A kitchen remodel**: try the island in three places before anyone lifts a hammer
- **A client proposal**: send a link to the room, not a drawing they cannot read
- **A cabinet shop**: go from a customer's sizes to cut sheets
- **A planner of your own**: put your products in it and add it to your business's website

## Make it yours with AI

Open the project in [Gallop](https://gallop.software) and say what you want. Start here:

```prompt
Replace the sample kitchen with my living room. It is 14 feet by 18 feet with an
8 foot ceiling, a 6 foot window centered on the north wall and a 36 inch door on
the east wall. Ask me for anything else you need to know.
```

```prompt
Add an island in the middle of the kitchen, 36 by 72 inches, with at least 42
inches to walk on every side. Tell me if it does not fit.
```

```prompt
Add a new cabinet to Cabinet CAD: a 24 inch wide base cabinet with two shelves and
one door, in three-quarter inch plywood.
```

```prompt
Put my company's name and colors on this, and add a button that lets a visitor
email me the plan they are looking at.
```

Gallop does well here because the project tells it how: where a home is described, how the measurements run, and what to leave alone.

## Get started

1. [Download Gallop](https://gallop.software/download), free for Mac and Windows
2. Open **Actions**, choose **2D/3D Floor Planner** and use the template
3. Start it, then describe your room to Gallop

When you are ready, ask Gallop to put it online. It is a set of plain files with no keys to set up, so Cloudflare or Vercel can host it. [The deployment guide](docs/deploy.md) covers every step.

**Before you cut anything:** the router programs are written for a Shapeoko Pro 5 and are examples to work from. Check every file in your own software, for your own machine, bit and material, and make a test cut first.

## Technologies

### Frontend (Runtime)

A current, widely used stack, so any developer or AI can pick it up.

- **React** `18.3` - the interface
- **Three.js** `0.169` with React Three Fiber - the 3D views
- **SVG** - the 2D plan, sharp at any size
- **Zustand** `5.0` - what is selected and shown
- **Zod** `3.25` - checks each layout
- **Tailwind CSS** `3.4` - the styling
- **TypeScript** `5.9` - safer changes
- **Vite** `5.4` - the build

### Hosting

- **Cloudflare Workers** static assets, or Vercel

## License

MIT. Use it for your own project or for a client. See [LICENSE](LICENSE).

Made by [Gallop](https://gallop.software) and [Chris Baldelomar](https://github.com/webplantmedia).

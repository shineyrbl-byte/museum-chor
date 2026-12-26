# Museum Chor

A heist on tiles. You move once, then every guard, camera and laser moves once.

**Play it: https://shineyrbl-byte.github.io/museum-chor/**

![Museum Chor](screenshot.png)

## How to play

Swipe, use the arrow keys, or tap a tile next to you. Take the treasure and walk back to the exit. Yellow tiles are being watched now, and dashed tiles will be watched next. Space waits, and B hides you under a box for one turn. Eight jobs, plus as many new museums as you like.

## How it works

Guards, cameras and lasers all repeat after twelve moves, so the computer can try every possible way through a museum. That is how it knows each one can be done, and what the fewest moves are. “Show me how” plays that perfect answer.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.

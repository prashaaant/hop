# hop

A keyword-only thinking toy for deciding what to watch next on YouTube. The whole topic tree floats in 3D space as glowing star characters. Pick a star and you fly to it, and its keywords open up ahead of you as a new constellation.

**Try it:** https://prashaaant.github.io/hop/

- Tap a star to fly there. Tap a name in the path at the top to fly back.
- Drag to look around. Tap the empty sky to warp to a random topic.
- On a TV or laptop: arrow keys pick, Enter flies, Esc goes back, R warps.
- Every spot has its own link, for example https://prashaaant.github.io/hop/#Space/Voyager

One HTML file, no build step, uses three.js from a CDN. The keyword tree lives at the top of the script in `index.html`, one space per level.

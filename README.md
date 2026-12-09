# hop

A keyword-only thinking toy for deciding what to watch next on YouTube. Every topic is a glowing star character in one connected 3D web. Pick any star, near or far, and you fly straight to it through the sky. Its neighbours light up around you, including dashed ~ links that bridge to other worlds (Whale songs to Sperm whales, Antikythera mechanism to Antikythera wreck).

**Try it:** https://prashaaant.github.io/hop/

- Tap any star to fly there, even a faint one far away. Arrows on the screen edge point to neighbours out of view.
- Tap a name in your trail at the top, or press Esc, to fly back the way you came.
- Drag to look around. Tap the empty sky to warp to a random topic.
- On a TV or laptop: arrow keys pick, Enter flies, Esc goes back, R warps.
- Every spot has its own link, for example https://prashaaant.github.io/hop/#Space/Voyager

One HTML file, no build step, uses three.js from a CDN. The keyword tree lives at the top of the script in `index.html`, one space per level, and `LINKS` below it lists the bridges between worlds.

# hop

A question a day for deciding what to search on YouTube. No links, no reading: just a short path from a curious question to a good search phrase.

**Try it:** https://prashaaant.github.io/hop/

All the questions live in one galaxy you can wander. Each question is a bright star on a map that wraps around, with roads to its neighbours up, down, left and right. Its four smaller questions sit on the diagonals, and each of those has four search phrases fanned out around it.

1. Each day you start on one question, for example "Why do octopuses have nine brains?". Everyone starts on the same one that day.
2. The lit lines from your star are the ways out. Ways out that are off screen wait at the edge with an arrow. Tap any star to fly there, even the faint ones.
3. Violet lines are wormholes: they jump to a smaller question in another corner of the galaxy that shares an idea (Chenab bridge, Kesarbai Kerkar, do animals dream, ...).
4. Stars you have not visited yet are asleep. Stars you have visited stay awake, and they all watch the star you are on.
5. The swap button at the top right (or R) flies you to a random question.

- Drag to slide across the map. Pinch or scroll to zoom.
- On a TV or laptop: arrow keys move the highlight to the way out in that direction, Enter flies there, Esc or Backspace goes back up.
- Every spot has its own link, for example https://prashaaant.github.io/hop/#Why%20do%20octopuses%20have%20nine%20brains%3F

One HTML file, no build step, uses three.js from a CDN. The questions live at the top of the script in `index.html` (`SRC`), one space per level: question, smaller question, search phrase. They are hand-written on purpose; add one by adding lines there. Wormholes are the `WORMS` list just below the map code.

# hop

A question a day for deciding what to search on YouTube. No links, no reading: just a short path from a curious question to a good search phrase.

**Try it:** https://prashaaant.github.io/hop/

All the questions live in one galaxy you can wander. Each question is a bright star on a map that wraps around, with roads to its neighbours up, down, left and right. Its four smaller questions sit on the diagonals, and each of those has four search phrases fanned out around it.

1. Each day you start on one question, for example "Why do octopuses have nine brains?". Everyone starts on the same one that day.
2. The soft trails from your star are the ways out, tinted with the colour of where they lead. Point at one (hover or arrow keys) and it lights up while the others step back. Ways out that are off screen wait at the edge with a coloured arrow. Only the way back and the nearest few ways out show their names; point at any other star to see its name. Tap any star to fly there, even the faint ones. Past your next step the galaxy fades into fog, so the view stays calm, and it opens up as you travel or zoom out. Lines stop short of every star instead of running across it.
3. Neighbouring clusters are bridged: the outer phrases of one question reach the nearest phrases of the next, so you can keep walking in any direction.
4. Violet lines are wormholes and echoes: they jump to a star in another corner of the galaxy that shares something (Chenab bridge, Kesarbai Kerkar, octopus and crow intelligence, T rex arms, ...).
5. Stars you have not visited yet are asleep. Stars you have visited stay awake, and they all watch the star you are on.
6. Roads you have walked stay lit in their cluster's colour, and a cluster you have fully explored glows.
7. Where you are is shown in a banner at the bottom, so the map only carries the stars around you. On a search phrase the banner shows a ▶: tap it (or press Enter) to open that search on YouTube.
8. The counter at the top left shows how many stars you have found. On a first visit, a short tip shows how to travel and how to watch, and goes away once you have done it.
9. The swap button at the top right (or R) takes you on a short ride to a random search phrase. Tap anywhere to stop the ride.

- Drag to slide across the map. Pinch, scroll, or press + and - to zoom; zoom far out to see the whole galaxy.
- On a TV or laptop: arrow keys move the highlight to the way out in that direction, Enter flies there, Esc or Backspace goes back up.
- Every spot has its own link, for example https://prashaaant.github.io/hop/#Why%20do%20octopuses%20have%20nine%20brains%3F

One HTML file, no build step, uses three.js from a CDN. The questions live at the top of the script in `index.html` (`SRC`), one space per level: question, smaller question, search phrase. They are hand-written on purpose; add one by adding lines there. Wormholes (`WORMS`) and echoes (`ECHOES`) are hand-picked lists just below the map code.

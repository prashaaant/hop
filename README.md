# hop

A question a day for deciding what to search on YouTube. No links, no reading: just a short path from a curious question to a good search phrase.

**Try it:** https://prashaaant.github.io/hop/

1. Each day opens on one question as a glowing star, for example "Why do octopuses have nine brains?". Everyone sees the same one that day.
2. Not feeling it? Tap the small swap button at the top right (or press R) and you fly to another question.
3. Tap one of the smaller questions around it, then a search phrase.
4. The phrase you picked lights up, with its neighbours still around it. Tap a neighbour to switch, or the star in the middle to step back.

- Drag anywhere to slide across the sky and find the other stars of the question. Pinch or scroll to zoom. Every star is tappable, even the faint ones.

- On a TV or laptop: arrow keys pick, Enter goes in, Esc or Backspace goes back, R swaps the question.
- Every spot has its own link, for example https://prashaaant.github.io/hop/#Why%20do%20octopuses%20have%20nine%20brains%3F

One HTML file, no build step, uses three.js from a CDN. The questions live at the top of the script in `index.html` (`SRC`), one space per level: question, smaller question, search phrase. They are hand-written on purpose; add one by adding lines there.

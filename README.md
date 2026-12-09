# hop

A keyword picker for deciding what to search on YouTube tonight. No links, no reading: just a short path from a random topic to a good search phrase.

**Try it:** https://prashaaant.github.io/hop/

1. You get four random topics as glowing stars (Philosophy, Medicine, Sports, Underwear...).
2. Not feeling them? Tap "new topics", swipe up, scroll, or press R, and you fly to a fresh set.
3. Tap a topic to open its little tree, then a branch.
4. Tap a keyword and you arrive: it shows big as tonight's search, with its siblings as "or try" options.

- On a TV or laptop: arrow keys pick, Enter goes in, Esc or Backspace goes back, R gives new topics.
- Every spot has its own link, for example https://prashaaant.github.io/hop/#Oceans/Octopus/Cuttlefish%20camouflage

One HTML file, no build step, uses three.js from a CDN. The topic trees live at the top of the script in `index.html` (`SRC`), one space per level: topic, branch, keyword. Add a topic by adding lines there.

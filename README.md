# Math club lab

Interactive proofs, demos and games for a middle-school MathCounts club.

Live site: https://proofs-without-words.phfhung.workers.dev/

## How it works

- Everything the site serves is in `public/`. Each page is one self-contained HTML file with no build step.
- `public/index.html` is the directory. Add a card there when you add a page.
- Pushing to `main` deploys to Cloudflare automatically (`wrangler.jsonc` tells Cloudflare to serve `public/`).

## Pages

| File | What it is |
|---|---|
| `pythagoras.html` | Five visual proofs of the Pythagorean theorem |
| `heron.html` | Heron's formula in pictures |
| `euclid.html` | Euclid's algorithm for the GCF |
| `bezout.html` | Bézout's identity: frog jumps and a clock |
| `diagonal.html` | The diagonal and the GCF: a grid's diagonal passes through across + up − GCF squares, by walking it, by counting lines crossed, and by GCF blocks |
| `cfrac.html` | Closing in on π: the continued fraction stopped early gives 3, 22/7, 333/106, 355/113 and two more (stack, matching digits, which side of π); how the numbers 3, 7, 15, 1, 292 are found (keep the whole part, flip the rest, with the squares picture); and the best fraction for every denominator; also √2 and φ |
| `vieta.html` | Vieta's formula, step by step |
| `parabola.html` | Folding a parabola from paper |
| `jugs.html` | The Die Hard jug puzzle |
| `vernier.html` | Reading a vernier caliper, why it works, and a bonus tab on when clock hands meet |
| `newton.html` | Square roots by guess and average (Heron and Newton) |
| `catalan.html` | Catalan numbers: five pictures of one count, the reflection proof, and the recurrence |
| `brackets.html` | Signs and brackets between numbers to hit a target; every bracketing drawn as a tree |
| `pie.html` | Inclusion and exclusion: multiples of 2, 3 and 5 among 1 to 30 as dots in circles, and why every item ends up counted once |
| `derangements.html` | Secret Santa: derangements from three circles, then blocks for more friends, the recurrence with arrows, and 1/e |
| `stopping.html` | Look, then leap: optimal stopping as a card game, all six orders of three cards, why the chance is a teal area, and the 37% rule |
| `facts.html` | Facts and formulas to know by heart, starting with units (length, volume, weight, time, metric, dozen); the facts are one list at the top of the script |
| `coins.html` | Flip until HTH: expected flips until a coin pattern shows up, by simulation, stepping stones (states), the doubling game, and the overlap rule |
| `change.html` | Counting change: every way to pay 30 cents drawn as rows of coins and split by setting one coin aside; the SICP count-change recursion as a tree of questions that unfolds level by level and adds back up, with the code and its table (292 for a dollar with five coins); the generating function as a multiplication grid; then partitions with the Hardy-Ramanujan formula |
| `necklaces.html` | Fermat's little theorem by sorting bead strings into necklaces; which numbers pass the test; the test as hops round a clock |
| `squares.html` | Factoring by a difference of two squares: cut and slide, then grow the square until the corner piece is a perfect square |
| `iss.html` | Spot the space station: visible ISS passes for your location, a sky map of each pass, and a compass/tilt pointer. Needs https for location and motion sensors; orbit data is fetched from CelesTrak |
| `home.html` | Home Finder: save up to four places on the phone; from anywhere it gives the distance, bearing and tilt to one of them, turns a dial to your direction of travel or compass, checks the terrain in between for a hill or the Earth's curve in the way, and points the phone at it. Dark standalone page like `iss.html`, and it carries the same bundled magnetic-declination model. Installs to a phone home screen as its own app: `home.webmanifest` plus the `home-icon*` and `home-apple-touch-icon.png` images (drawn by a small script from the SVG; the maskable ones keep the art inside the round safe zone). If `home.html` is rebuilt from source, keep the manifest and icon links in its head |
| `nim.html` | Nim (take 1, 2 or 3): play the computer, see why rows of four win, and the game in 14 lines of Python |
| `prime-sprint.html` | Prime-tapping speed game |

## Trying a change locally

Open any file in `public/` in a browser. No server is needed.

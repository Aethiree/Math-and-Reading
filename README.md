# Learning Adventure 🧮📖

A free, offline-friendly learning app for young kids (roughly ages 4–8): 45 games across math,
reading, puzzles and "big ideas" (AI, feelings). It's one `index.html` file with no build step
and no dependencies. It installs as a PWA and keeps working offline after the first visit.

## Run it

Open `index.html` in a browser, or serve the folder so the service worker can work offline:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

On a phone or tablet, use **Add to Home Screen** to install it.

## What's inside

| World | Games |
|---|---|
| 🔢 **Number Land** | Fact Garden, Number Line Hop, Math (+ − × ÷), Times Tables, Multiply Lab, Share It, Make Ten, Hungry Croc, Order Up, Clock Time, Coin Counter, Pizza Parts, Math Stories, Shape Detective, Balance Scale |
| 📖 **Word Woods** | First Sounds, Reading (sound-out words & sentences), Word Builder, Rhyme Time, Word Bubbles (sight words), Word Match, Story Order, Storybooks |
| 🧮 **Montessori Shelf** | Movable Alphabet, Sandpaper Letters (tracing), Bank Game, Teens & Tens, Hundred Board, Read & Find |
| 🧩 **Puzzle Peaks** | Robot Coder, Sudoku Jr, Pixel Puzzles, Tower Move, Slide 'n' Solve, Patterns, Memory, Odd One Out, Shadow Match, Picture Jigsaw, Spot It, Mouse Maze |
| 💡 **Big Ideas** | AI Academy, Fix the Robot, Next-Word Robot, Feelings Friends |

Most games have levels. A child moves up a level after a good round and steps back after a hard one.
A **daily adventure path** picks one game from each world, and stars unlock stickers and explorer levels.

### How the learning works

- **Fact Garden** uses spaced repetition (Leitner boxes) to build math-fact fluency. The child *types* answers, so they have to recall them instead of picking from choices. A fact that's answered quickly and correctly grows from 🌱 to 🌻 and comes back less often. A missed fact goes back to a seedling, comes back later in the same round, and is shown with ten-frames or a dot array. The garden grid shows parents exactly which facts are known and which are still tricky.
- **Number Line Hop** teaches addition as moving forward and subtraction as moving back: counting on, then counting back, then bridging through 10, then splitting 2-digit numbers into jumps of 10 and hops of 1.
- **First Sounds** trains phonemic awareness, the step before reading: first sounds, then last sounds, then middle vowels in CVC words.
- **Math** gives a strategy hint and a second try after a first mistake ("add the ones first…", "break open a ten"). It doesn't just reveal the answer, and missed problems come back a few questions later.
- **Reading → Sound out** blends real phonics chunks (`sh`, `ee`, `ck`, magic-e, `-y` = "ee") instead of single letter names. Every word in the lists can be sounded out.

## Progress & privacy

Everything is stored in the browser's `localStorage` (`keshav_progress`, `player_name`). There are no
accounts, no tracking and no network calls apart from the Google Fonts stylesheet. Clearing the site's data resets progress.

## Updating

When you change `index.html`, bump `CACHE_NAME` in `sw.js`. Installed copies then fetch the new version and
show a "New version ready" banner.

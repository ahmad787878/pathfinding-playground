# Pathfinding Playground 🧭

A little web app where you draw walls and mud on a grid and watch BFS, Dijkstra and A* try to find a way from the green dot to the red one. You can race them against each other, run away from A* in Chase mode, or try to beat the bot yourself in PathQuest.

I made it because I do competitive programming and I wanted to actually *see* what these algorithms are doing instead of just trusting that they work.

**Try it here:** https://pathfinding-playground-pi.vercel.app/


---

## What you can do

**Draw and run**
- Draw walls, mud (costs 5 to walk through instead of 1) or erase
- Drag the green and red dots to move the start and end
- Pick BFS, Dijkstra or A* and hit Run
- Change the speed (Slow / Normal / Fast)
- The stats panel shows how many cells were explored, how many steps the path took, and the total cost

**Maze**
- Generates a random maze with a few extra loops and some mud, so there's more than one way through

**Race**
- All three algorithms run on the same grid one after another, then a scoreboard ranks them by cost and by how many cells they had to check

**Chase **
- You're the red dot and A* is hunting you
- Move with arrow keys or WASD, and click to drop up to 8 walls
- Survive 30 seconds to win. A* gets faster the longer you last

**Priority queue visualizer**
- While Dijkstra or A* runs, you can watch the heap update live underneath the grid
- Yellow is the next cell it's going to pick, grey ones are old entries it'll skip
- For BFS it shows the queue instead

**PathQuest (Human vs Bot)**
- You get a puzzle and a timer, and you have to find the cheapest route yourself
- 4 levels: Easy, Medium, Hard, Nightmare
- When you finish it shows the bot's best route and tells you your first expensive mistake
- Has hints, undo (or Backspace), retry and a win streak

---

## How it's built

Plain JavaScript and no libraries and no frameworks.

- The whole app is one Web Component (`<pathfinding-grid>`) with its own Shadow DOM
- Everything you see is SVG, built with `createElementNS`. Buttons, panels, the scoreboard, all of it
- `index.html` has an empty `<body>`. The page is created entirely from `app.js`
- I wrote my own binary heap for Dijkstra and A* instead of using a sorted array
- The background is an SVG grid with little coloured trails that move around like searches running in the background

---

## Try it

Just open **https://pathfinding-playground-pi.vercel.app/**. Nothing to install just run in your browser.

---

## AI use

I only used AI for the hardest bit, which was getting Dijkstra and A* to actually work with my own heap (and debugging it when it didn't 😅). The rest, like the grid, the SVG stuff, Race, Chase, PathQuest and the maze, I did myself. So it's under the 30% AI rule.

---

Made for Hack Club's **Help Grandma Out** 🍪

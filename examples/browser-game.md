> Output of `/master-prompt just built me browser client game`, unedited.

## 1. What you want

You want a small game that runs in a web browser and that you can play right away, with no install. Your words could mean three things:

- **A game that runs fully in the browser, with no server.** This is the one I picked.
- **A browser client for a multiplayer game server.** I skipped this because nothing mentions a server or other players.
- **Any web game at all.**

You didn't name a genre, so I chose a **small, original, single-player 2D arcade game**: a top-down "dodge and collect" game. It has one core loop and one screen, and uses keyboard controls. If you meant another genre, change one line of the prompt (see the hand-over at the end).

## 2. Who builds it, and with what

- **Who runs the prompt:** a coding agent such as Claude Code, on Windows, in an empty folder with no git.
- **What it's built with:** HTML, JavaScript and **Canvas 2D**, set up with **Vite**.
- **Why Vite:** modern JavaScript is split into **ES modules** (separate files that import each other). Module scripts can't be loaded by double-clicking `index.html`. MDN says to serve the files from a local server, and Vite gives you that server plus a production build.

## 3. Dictionary

| You said | Expert term | Plain meaning | What it changes in the result | Source |
|---|---|---|---|---|
| "game" | **Fixed timestep game loop** (accumulator) | The game logic always steps forward by the same small amount of time. Drawing happens as often as the screen allows. | The game runs at the same speed on 60 Hz and 144 Hz screens. Without it, fast monitors make the game faster. | [Gaffer: Fix Your Timestep](https://gafferongames.com/post/fix_your_timestep/), [MDN Anatomy](https://developer.mozilla.org/en-US/docs/Games/Anatomy) |
| "game" | **requestAnimationFrame + DOMHighResTimeStamp** | Ask the browser for the next frame and use its precise timestamp, not `Date` or `setInterval`. | Smooth motion that stays in sync with the screen. | [MDN Anatomy](https://developer.mozilla.org/en-US/docs/Games/Anatomy) |
| (not mentioned) | **Frame-time clamp / spiral of death** | Cap how much time one frame may "catch up" on. Gaffer caps it at 0.25 s. | The game doesn't freeze or jump after a lag spike. | [Gaffer](https://gafferongames.com/post/fix_your_timestep/) |
| (not mentioned) | **Page Visibility API** | Detect when the tab is hidden and pause the game. | Coming back to the tab doesn't kill the player instantly. Browsers stop rAF in background tabs. | [MDN Page Visibility](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API) |
| "browser" | **HiDPI canvas (devicePixelRatio)** | Make the canvas's real pixel size = CSS size × `devicePixelRatio`, then `ctx.scale()`. | Sharp edges on laptops and phones instead of blurry ones. | [MDN devicePixelRatio](https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio) |
| (not mentioned) | **KeyboardEvent.code + preventDefault** | Read the physical key, not the letter, and stop the browser's default action. | WASD works on AZERTY keyboards, and arrow keys don't scroll the page. | [MDN KeyboardEvent.code](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code) |
| (not mentioned) | **Autoplay policy / AudioContext resume** | Sound can only start after the player clicks or presses a key. | Without this, the sound never plays. | [Chrome autoplay](https://developer.chrome.com/blog/autoplay) |
| (not mentioned) — code split | **ES modules + scene state machine** | One file per job (loop, input, render, each scene). Scenes are Title, Play, Paused and GameOver, and only one is active at a time. | You add new screens or enemies by adding files, not by rewriting old ones. | [MDN Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) |
| (not mentioned) — hosting | **Static hosting** (GitHub Pages / Netlify / Cloudflare Pages) | Upload the `dist` folder. No server code needed. | Free, simple hosting with a public link. | [Vite static deploy](https://vite.dev/guide/static-deploy) |
| (not mentioned) — cache | **Hashed asset filenames + `Cache-Control: no-cache` on index.html** | Every build gives JS/CSS new names, and the HTML file is always re-checked. | Players get the new version after an update instead of a broken mix of old and new files. | [Vite build](https://vite.dev/guide/build) |
| (not mentioned) — state | **In-memory state + localStorage** | Game state lives in plain JS objects. Only the high score and the mute setting are saved in `localStorage`. | The high score survives a page reload, with no backend. | (common practice — unverified) |

## 4. Master prompt

```
GOAL
Build a small, ORIGINAL single-player 2D browser game: a top-down "dodge and collect"
arcade game. The player moves a shape with WASD/arrow keys, collects pickups for points,
and avoids hazards that spawn faster over time. One hit = game over. Show score and
saved high score. Do not copy or name any existing game, its characters, art or music.
Use simple geometric shapes drawn on canvas (no external art needed).

CONTEXT
- Executor: coding agent, Windows, PowerShell. Working folder is empty, no git.
- Medium: HTML + vanilla JavaScript (ES modules) + Canvas 2D, built with Vite
  (vanilla template). No framework, no game engine, no backend.
- Target: latest desktop Chrome, Edge, Firefox. Keyboard controls.
- Assumption: Node.js 20.19+ or 22.12+ is installed (Vite requirement). Check with
  `node -v` first; stop and tell me if it is older.

REFERENCES (read before coding)
- Fixed timestep loop: https://gafferongames.com/post/fix_your_timestep/
- Browser game loop: https://developer.mozilla.org/en-US/docs/Games/Anatomy
- HiDPI canvas: https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio
- Keyboard input: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code
- Tab hidden: https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API
- Audio unlock: https://developer.chrome.com/blog/autoplay
- Vite build/deploy: https://vite.dev/guide/build , https://vite.dev/guide/static-deploy

APPROACH
- Game loop: requestAnimationFrame drives rendering. Simulation runs in a FIXED timestep
  with an accumulator (Gaffer's "Free the physics" loop). Clamp frame time to 0.25 s
  (Gaffer's value). Render with interpolation alpha = accumulator / dt between previous
  and current positions. Use the rAF timestamp, never Date or setInterval.
- Keep the simulation pure: `update(state, input, dt)` must not touch the DOM or canvas,
  so it can be tested without a browser.
- Scenes as a simple state machine: Title -> Play <-> Paused -> GameOver -> Play.
  Each scene is its own module with enter/update/render/exit.
- Input: track held keys by `event.code` in a Set. Call preventDefault for game keys
  (not Tab). Clear all held keys on window `blur` and when the tab is hidden.
- Canvas: fixed logical size, scaled to fit the window while keeping the aspect ratio.
  Backing store = CSS size × devicePixelRatio, then ctx.setTransform/scale so all
  game code uses logical units. Recompute on resize.
- Visibility: on `visibilitychange` to hidden, auto-pause. On return, stay paused
  until the player presses a key, and reset the loop's last timestamp so there is no
  time jump.
- Audio: tiny WebAudio beeps (oscillator) for pickup and hit. Create/resume the
  AudioContext only on the first keydown/click. M key toggles mute.
- State: all game state in plain JS objects. Only `highScore` and `muted` go to
  localStorage (wrap in try/catch; the game must still work if storage is blocked).

SPECS (numbers marked "tune" are starting values, not sourced)
- Logical resolution 960x540 (16:9) — tune.
- Simulation dt = 1/60 s — tune (Gaffer uses 0.01 s; either is fine if the loop is fixed).
- Max frame time 0.25 s (sourced: Gaffer).
- Player speed 300 logical px/s, radius 14 — tune.
- Hazards: start 1 spawn/1.5 s, spawn interval shrinks 5% every 10 s, min 0.3 s — tune.
- Collision: circle vs circle (distance < r1 + r2).
- Frame budget: under 16.7 ms per frame at 60 Hz with 100 hazards on screen.
- File layout:
  index.html, src/main.js, src/loop.js, src/input.js, src/canvas.js,
  src/audio.js, src/storage.js, src/sim.js (pure update + collision),
  src/scenes/{title,play,paused,gameover}.js, src/style.css,
  test/sim.test.js (run with `node --test`).
- Build output: `dist/` with hashed JS/CSS file names (Vite default).
  Set Vite `base: './'` so the build works from any sub-path (e.g. GitHub Pages repo).

STEPS
1. `node -v` -> verify: version is 20.19+ or 22.12+.
2. In the empty folder run `npm create vite@latest . -- --template vanilla`, then
   `npm install` -> verify: `npm run dev` serves the template page.
3. Delete the template demo code (counter.js, demo markup/CSS, vite.svg/javascript.svg
   imports) and create the file layout above -> verify: `npm run dev` shows a blank
   full-window canvas and the console has no errors.
4. Write canvas.js (HiDPI + letterbox scaling) -> verify: draw a 1-px grid. At browser
   zoom 100% and 200% lines stay crisp and the canvas keeps 16:9.
5. Write loop.js (fixed timestep, clamp, interpolation) and sim.js -> verify:
   test/sim.test.js runs the same 10 seconds of simulated input fed as 30 fps frames
   and as 144 fps frames. Final player position differs by < 1 logical px.
   Run `node --test`; it must pass. Also add a test that a single 5 s frame only
   advances the sim by 0.25 s.
6. Write input.js -> verify: on a page made taller than the window, holding arrows/space
   does not scroll. Hold D, alt-tab away, release, come back: player is not moving.
7. Write the scenes, hazards, pickups, score, game over -> verify: play 3 rounds,
   difficulty visibly rises, game over appears on hit, restart works with Enter/Space.
8. Write storage.js -> verify: get a high score, reload the page, it is still shown.
   In a private window with storage blocked, the game still runs.
9. Write audio.js -> verify: no console autoplay warning on load. First key press
   enables sound. M toggles mute and survives reload.
10. Visibility: switch tabs for 10 s during play -> verify: game is paused on return,
    player was not hit while away, no jump in hazard positions.
11. Performance: add a debug overlay toggled by F3 (fps, frame ms, entity count).
    Spawn 100 hazards and record 5 s in DevTools Performance panel -> verify: frames
    stay under 16.7 ms. Report the measured numbers.
12. Edit vite.config.js with `base: './'`, run `npm run build` then `npm run preview`
    and open http://localhost:4173 -> verify: game works from the build. Files in
    dist/assets have hashed names.
13. Write README.md: how to run (dev/build/preview), controls, how to deploy dist/ to
    GitHub Pages or Netlify, and that index.html must be served with
    `Cache-Control: no-cache` while dist/assets can be cached long.

DONE WHEN
- `node --test` passes (frame-rate independence + clamp tests).
- `npm run build` succeeds with no warnings, and `npm run preview` runs the game.
- Game is playable start -> game over -> restart with keyboard only.
- Measured frame time with 100 hazards is under 16.7 ms (numbers reported).
- Canvas is crisp at 200% zoom. Arrow keys never scroll the page.
- High score and mute persist across reload.
- Console shows zero errors and zero warnings during a full round.

AVOID
- Moving things by fixed pixels per frame (speed tied to monitor Hz).
- Using setInterval or Date for timing.
- Blurry canvas from ignoring devicePixelRatio, or stretching the canvas with CSS
  to a different aspect ratio.
- Using event.key or keyCode for movement (breaks AZERTY, keyCode is deprecated).
- Keys "stuck" after the window loses focus.
- Creating the AudioContext on page load.
- Huge time jump / instant death after returning to the tab.
- Game logic mixed into draw code or DOM handlers (untestable).
- Leaving Vite template demo files in the build.
- Copying any existing game's name, look, characters or sounds.

OUT OF SCOPE (with the sign that would make it worth adding)
- Entity Component System (ECS): add when you have 10+ entity types sharing behaviours.
- Scene stack (pushdown automaton) for nested menus: add when menus open over menus.
- Sprite sheets / texture atlas: add when you have real art assets.
- Service worker / PWA offline play: add when players want it installable/offline.
- CDN + custom domain: add when traffic or branding matters.
- Touch / gamepad controls: add when mobile or controller players are a target.
- Backend, accounts, online leaderboard, multiplayer: add when scores must be shared.
- TypeScript, frameworks, game engines (Phaser etc.): add when code grows past
  a few thousand lines or a team joins.
```

## 5. Hand-over

**Assumptions most likely to be wrong:**

1. **The genre.** If you want a different game, rewrite the first lines of GOAL, for example "a one-screen platformer" or "a Breakout-style brick game, original art". Then update the speed and spawn numbers in SPECS.
2. **No server.** If "client" means the front-end for a multiplayer server, the prompt needs a different APPROACH: WebSocket, client-side prediction and a server tick rate. Tell me and I'll rewrite it.
3. **Node.js is installed.** If you can't install Node, drop Vite. Put the plain module files in the folder and serve them with any local static server. Step 12 then just copies the files instead of building.

**What I couldn't verify:**

- That localStorage is the usual place for a high score is common practice, but I didn't find a source page for it.
- The difficulty numbers (speed, spawn rates, 960×540) are starting values to tune, not sourced.
- The vanilla template file names in step 3 (counter.js, etc.) are from memory. I didn't check them against the current template. The agent should look at the generated files before deleting anything.
- MDN's fixed-step loop example is itself marked "in need of technical review". That's why the prompt follows Gaffer's loop instead.

Do you want me to run this prompt now and build the game in this folder?

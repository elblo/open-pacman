# AGENTS.md

Pac-Man clone in vanilla HTML/CSS/JS. UI text and code comments are in Spanish; match that.

## No build, no tests

- There is no package.json, bundler, test runner, linter, or formatter. Don't invent commands.
- Run the game by opening `src/index.html` in a browser (or serving `src/` statically).
- To verify changes, load the page and check it actually renders and plays; the `browser-automation` skill fits this.

## Script architecture (load order matters)

- Plain `<script>` tags, no modules. Order in `src/index.html` is fixed: `maze.js` → `game.js` → `render.js` → `main.js`.
- Files share state through top-level `const`/`function` globals. Don't add `import`/`export`.
- `maze.js` defines `MAZE`, `TUNNEL_ROW`, `PACMAN_START`, `GHOST_STARTS`. `game.js` depends on them at load time.
- `game.js` exports `createGame`, `update`, `DIRS` to `window`. `render.js` exports `draw`. `main.js` is the loop and input handling and calls those globals; it has no exports.
- `main.js` runs `loop()` on load and uses `requestAnimationFrame`.

## Maze encoding

- `src/js/maze.js` holds `MAZE_STR`: 31 rows × 28 columns. Coordinates are `(x, y)` with origin top-left, `x` in [0,27], `y` in [0,30].
- Parsed tile values: `1` wall (`#`), `2` dot (`.`), `3` ghost-house door (`-`), `0` empty (space).
- Pac-Man is blocked by walls and doors. Ghosts are blocked only by walls.
- Row `TUNNEL_ROW` (14) wraps horizontally. Edge tiles are open there.
- `createGame()` copies `MAZE` into `game.grid`, so the pristine maze is never mutated. Keep it that way when changing rules.

## Game state

- `game.state` is `start` | `playing` | `won` | `lost`. `main.js` only calls `update` while `playing`.
- Collision resets positions and costs a life, unless lives reach 0. Win is when `dotsRemaining` hits 0.

## Spec-driven workflow (the repo's purpose)

- The README says the project exists to learn spec-driven development. Feature work goes through specs.
- Local skills live in `.agents/skills/`: `spec` (design a spec, writes only a `.md`, no code) and `spec-impl` (implements an approved spec). Both are `disable-model-invocation`, so they run only when the user invokes them.
- Specs live in `specs/NN-slug.md`. `specs/` does not exist yet; it is created by `/spec`.
- Spec state is `Draft` → `Approved` (set by a human) → `Implemented`. `/spec-impl` refuses anything that isn't Approved.
- `specs/.spec-config.yml` controls `AutoCreateBranch` (default true) and `AutoCommitSteps` (default false). Don't overwrite it if it exists.
- `spec-impl` creates branch `spec-NN-slug`. It never commits unless `AutoCommitSteps: true`, never pushes, and never uses `--no-verify`.
- Spec template: `.agents/skills/spec/template.md`.
- `skills-lock.json` pins `spec` and `spec-impl` to the upstream repo `Klerith/fernando-skills`.

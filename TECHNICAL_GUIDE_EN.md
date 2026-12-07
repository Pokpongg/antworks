# ANTWORKS — Technical Guide

[ภาษาไทย](TECHNICAL_GUIDE_TH.md) · [Play ANTWORKS](https://pokpongg.github.io/antworks/) · [Game source](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html)

**Version studied:** V5.3 — Audio Recovery  
**Source baseline:** commit d235eacbd47db42d9f6a39e9baded03ebb478393  
**Scope:** game architecture, mathematical models, algorithms, numerical simulation, rendering, audio synthesis, persistence, testing and future improvements. This is a learning document, not a claim that every proposed feature is implemented. Display equations are included as local SVG images for mobile compatibility. Their original LaTeX is available in [the equation reference](docs/equations/FORMULAS.md).

## Contents

1. [Architecture and execution model](#1-architecture-and-execution-model)
2. [Voxel representation and indexing](#2-voxel-representation-and-indexing)
3. [State transitions and conservation](#3-state-transitions-and-conservation)
4. [Procedural level generation](#4-procedural-level-generation)
5. [Visibility and grid ray traversal](#5-visibility-and-grid-ray-traversal)
6. [Gravity and array compaction](#6-gravity-and-array-compaction)
7. [Puzzle generation and solvability](#7-puzzle-generation-and-solvability)
8. [Player input, scheduling and termination](#8-player-input-scheduling-and-termination)
9. [Game loop and numerical time](#9-game-loop-and-numerical-time)
10. [Projection and rendering](#10-projection-and-rendering)
11. [Animation and interpolation](#11-animation-and-interpolation)
12. [Audio synthesis and mobile recovery](#12-audio-synthesis-and-mobile-recovery)
13. [UI, persistence and undo](#13-ui-persistence-and-undo)
14. [Complexity and performance](#14-complexity-and-performance)
15. [Verification and debugging](#15-verification-and-debugging)
16. [Research extensions and refactoring](#16-research-extensions-and-refactoring)
17. [Reading map and exercises](#17-reading-map-and-exercises)

## 1. Architecture and execution model

ANTWORKS is a client-side browser puzzle written in vanilla JavaScript, HTML and CSS. It uses Canvas 2D for graphics, Web Audio for sound and localStorage for progress. It needs no game server, database, external 3D engine or downloadable music asset. GitHub Pages hosts the static file. The source is physically a single index.html, but its functions can be understood as logical subsystems.

| Subsystem | Principal functions | Responsibility |
|---|---|---|
| World model | idx, get, unpack, makeModel | Represent and initialize the voxel grid |
| Visibility | candidates, clearFront, sortCandidates | Determine legal targets |
| Puzzle design | makeQueue, init | Generate a reference removal sequence and distribute crates |
| Simulation | choose, step, applyGravity | Change the authoritative game state |
| Time | frame | Schedule simulation attempts and visual updates |
| Graphics | project, face, draw, antMotion | Project and draw the world and animation |
| Audio | initMusic, musicFrame, musicNote, tone | Synthesize sound and recover the audio context |
| UI and persistence | renderUI, snapshot, undo, saveProgress, readProgress | Controls, history and unlocks |

~~~mermaid
flowchart TD
  Start[Load saved progress] --> Init[Generate world and reserve queues]
  Init --> State[Authoritative game state]
  Input[Tap or swipe] --> State
  Loop[Animation frame] --> Rules[Visibility and collection rules]
  State --> Rules
  Rules --> Gravity[Remove voxel and compact columns]
  Gravity --> State
  State --> Draw[Canvas rendering and DOM UI]
  Loop --> Audio[Audio scheduler]
  Rules --> End[Win or deadlock]
  End --> Save[Persist unlocks on victory]
~~~

A central design distinction is **simulation versus presentation**. A cube is removed logically before the corresponding ant finishes walking. Visual animation illustrates a completed logical action; it is not the authority deciding whether an action is legal.

This separation makes the puzzle logic amenable to headless tests and independent of screen resolution. It also explains why an animation may visually lag behind the progress bar.

Source: [initial state and grid helpers](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L7-L15), [game loop](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L261-L262).

## 2. Voxel representation and indexing

Let a voxel grid be

![Equation 1: voxel-tensor](docs/equations/01-voxel-tensor.svg)

Coordinates are zero-based: x and y are horizontal; z is vertical. Ground level is z = 0. The integer codes are -1 = empty, 0 = black, 1 = red, 2 = orange, 3 = blue, 4 = white, 5 = yellow, 6 = green.

A dense three-dimensional grid is flattened into a one-dimensional signed 8-bit typed array.

~~~js
const a = new Int8Array(N * N * H);
const idx = (x, y, z) => (z * N + y) * N + x;
~~~

The row-major index and inverse are

![Equation 2: flatten-index](docs/equations/02-flatten-index.svg)

![Equation 3: inverse-index](docs/equations/03-inverse-index.svg)

Example: for N = 5, coordinate (2, 3, 1) maps to index 42. In Python, an equivalent array shape would be (H, N, N), indexed as grid[z, y, x].

The underlying typed-array payload requires exactly N²H bytes: 125 bytes at Level 1, 2,535 bytes at Level 5 and 5,491 bytes at the maximum grid size. This excludes array-object overhead, queues, history and rendering data. Int8Array initializes entries to zero, not -1: makeModel explicitly writes every voxel. A future sparse world generator must initialize absent cells to -1.

The get helper returns -1 outside the grid, making boundary tests straightforward. Direct indexing must still respect bounds. Indexing and inverse indexing are O(1).

Source: [grid representation](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L8-L15), [model generation](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L46-L60).

## 3. State transitions and conservation

A useful reduced description of the logical state is

![Equation 4: game-state](docs/equations/04-game-state.svg)

where Q is the five reserve lanes, A the five active slots, θ the viewing angle, L the number of remaining voxels and m the game mode (play, pause, win, lose). An exact replay would additionally need tick, fractional time budget, timing and input events; the reduced representation is not a complete Markov state for the implementation.

A crate is a small object, for example:

~~~js
{ c: 3, n: 12, id: 7 }
~~~

This means a blue crate containing capacity to collect 12 cubes, with reference-sequence ID 7. There are no individual ant objects for the entire reserve; only active visual ants are created when a collection occurs.

Define B_c(V) as the number of surviving voxels of color c. Let R_c(Q) and A_c(A) count the unused collection capacity of that color in reserve and active slots. The generator establishes, and every legal move preserves,

![Equation 5: color-conservation](docs/equations/05-color-conservation.svg)

Hence

![Equation 6: total-conservation](docs/equations/06-total-conservation.svg)

Moving a crate changes its location, not capacity; collecting one cube subtracts one from both sides of the same color equation; gravity changes position but not counts. Undo restores an earlier matched set of values. These identities are powerful regression-test invariants. They are necessary, not sufficient, for solvability.

Source: [queue creation](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L62-L76), [choose and undo](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L107-L110), [step](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L244).

## 4. Procedural level generation

Rather than storing 100 manually authored levels, makeModel uses a deterministic pseudorandom number generator. It is a small 32-bit integer mixer in the Mulberry32 style.

~~~js
rng = seeded(6143 + level * 173);
~~~

The seed for level ℓ is s(ℓ) = 6143 + 173ℓ. For a fixed source version, restarting the same level regenerates the same voxel colors and queue; it does not reproduce exact human input or cosmetic Math.random animation.

| Levels | N × N × H | Voxels | Colors | Random recoloring probability |
|---|---:|---:|---:|---:|
| 1 | 5 × 5 × 5 | 125 | 3 | 0% |
| 2 | 6 × 6 × 6 | 216 | 4 | 0% |
| 3 | 8 × 8 × 8 | 512 | 5 | 9% |
| 4 | 10 × 10 × 10 | 1,000 | 6 | 9% |
| 5–7 | 13 × 13 × 15 | 2,535 | 7 | 18% |
| 8–10 | 15 × 15 × 17 | 3,825 | 7 | 18% |
| 11–100 | 17 × 17 × 19 | 5,491 | 7 | 18% |

The base color pattern is a spatially correlated field, not independent random noise. Let p be patch width (2 in Levels 1–2, otherwise 3), K the palette size and U a seeded integer offset in [0,K-1]. The palette index is

![Equation 7: color-field](docs/equations/07-color-field.svg)

The actual color is palette[j]. With probability r, the algorithm replaces j with a uniformly sampled palette index (which may be the same as the old index). Consequently the probability of an actual change conditional on the base color is r(1-1/K), not r.

This acts like a data-generating process: structured signal plus noise. Larger spatial patches increase local correlation and make consecutive matching colors easier to collect. Increasing palette size and noise tends to create more fragmented collection opportunities, but difficulty is not mathematically monotonic.

Source: [seeded PRNG](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L10), [makeModel](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L46-L60).

## 5. Visibility and grid ray traversal

The collection rule is stricter than “any exposed block”: a target must lie at z = 0, match an active crate, and be on an unobstructed front-facing side relative to the camera.

### 5.1 Face orientation

The direction toward the viewer in the horizontal plane is

![Equation 8: camera-direction](docs/equations/08-camera-direction.svg)

The possible face normals are (1,0), (-1,0), (0,1), (0,-1). A side is eligible if

![Equation 9: dot-product](docs/equations/09-dot-product.svg)

At θ = 45°, the +x and +y sides face the viewer. At 180°, only the -y side passes the numerical tolerance. The algorithm scans each row or column from the eligible outer edge and takes the first occupied ground cell.

### 5.2 Occlusion: Digital Differential Analyzer (DDA)

Being first along a cardinal row is not enough at an oblique camera angle. clearFront tests rays from three points at 20%, 50% and 80% along the candidate face. A small epsilon moves each origin just outside the block. For each origin, DDA traverses the two-dimensional grid in direction d.

Let t_x and t_y be the parameter distances to the next x and y grid boundaries. The increments after crossing a boundary are

![Equation 10: dda-increments](docs/equations/10-dda-increments.svg)

A near-zero component is treated as infinity. At each iteration the smaller of t_x and t_y determines which cell boundary is crossed; ties advance both axes. If an occupied ground cell is encountered, that ray is blocked. The face is accepted if at least one sampled ray exits the board without meeting an occupied cell.

~~~text
for each front-facing cardinal side:
    for each scan line:
        find its first occupied cell at z = 0
        if a sampled ray can reach the viewer:
            add cell to its color bucket, once only
~~~

The candidate set is partitioned into seven color buckets. A Set prevents duplicate cells at corners. sortCandidates prioritizes cells with smaller distance to the grid boundary, breaking ties by flattened index. Because every target is at z = 0, the z-priority comparator has no practical effect today.

Important distinction: candidates(a, null) ignores camera orientation and ray traversal, scanning all four cardinal sides. It is used for queue generation and global deadlock checks. candidates(a, angle) applies actual front-facing rules. These are different transition environments.

Limits: DDA is a ground-plane occlusion test, not a full 3D visibility or collision system. Three sample rays approximate face visibility, and ties skip cells that are merely touched at a corner. The renderer uses a different approximate depth test. A pixel visible on screen is therefore not always equivalent to a legally collectible voxel.

Source: [clearFront and candidates](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L16-L44).

## 6. Gravity and array compaction

Once the engine sets a collected cube to -1, applyGravity compacts each vertical column. It scans from z = 0 upwards with a read pointer and places nonempty values at the next write position. Relative ordering is preserved.

~~~text
z = 3          green                 empty
z = 2          yellow                green
z = 1          blue        -->       yellow
z = 0          empty                 blue
~~~

A readable equivalent for one column:

~~~js
function compact(column) {
  let write = 0;
  for (let read = 0; read < column.length; read++) {
    if (column[read] >= 0) column[write++] = column[read];
  }
  column.fill(-1, write);
}
~~~

This is stable two-pointer compaction. It preserves the multiset of colors and eliminates vertical gaps. The source also records moved cubes as objects containing x, y, from, to, color, elapsed time and visual duration.

This is **discrete gravity**, not Newtonian rigid-body physics. There are no forces, mass, acceleration, lateral collapse or physical collisions. Logical gravity is instantaneous; the falling animation is separate.

Current cost is O(N²H) per collection because every column is scanned. As only the selected column is modified before gravity, the authoritative update could be reduced to O(H) by compacting that column alone. This is a proposed optimization, not current behavior.

Source: [applyGravity](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L45).

## 7. Puzzle generation and solvability

### 7.1 Constructing a reference solution

Independent random sampling of crate colors/counts could produce a puzzle that is impossible by construction. makeQueue instead clones the initial voxel state and repeatedly removes legal targets in the all-sides environment.

For each color, let C_c(V) be its accessible-cell set. The main greedy choice is

![Equation 11: greedy-choice](docs/equations/11-greedy-choice.svg)

Ties favor the smaller color code. On Levels 3–4 there is a 15% chance of choosing the second-ranked color when available; Levels 5+ use 30%. A crate's capacity is the number actually removed before reaching the cap or running out of accessible cubes of that color. Caps are 18, 24, 36, 48 and 60 for Levels 1, 2, 3, 4 and 5+ respectively. These are maxima, not mandatory counts.

~~~text
copy = clone(world)
while some cubes remain:
    rank currently accessible colors
    choose highest-ranked color (sometimes second)
    count = 0
    while count < cap and that color is accessible:
        remove its first sorted candidate
        apply gravity
        count += 1
    append {color, count, sequence_id}
assert total crate capacity == initial cube count
assert reference world is empty
~~~

The generated sequence is distributed round-robin across five FIFO lanes: packet j goes to lane j mod 5 for zero-based j. Only each lane's head may be selected. The earliest remaining ID is consequently available at some lane head.

### 7.2 What the generator actually guarantees

The two final assertions certify a complete reference removal sequence **under all-sides rules and that particular candidate ordering**. They do not prove that a player can reproduce it under the continuously rotating camera or that arbitrary interleaving of colonies will win. A different removal order changes the subsequent colors exposed by gravity. Even the reference crate order may require multiple active slots when played under camera restrictions.

Previous V5 headless logic simulations found an ordered-policy win on Levels 1–5 (not real-time device play). The V5.3 generator and collection rules are unchanged from that design. Levels 6–100 have not been exhaustively certified.

A stronger future solution is to generate and verify levels in the same camera-dependent transition environment used at runtime, or use a search algorithm over state/action pairs.

### 7.3 The hint is not a complete solver

hint first asks whether any active crate can collect from some side. If yes, it recommends waiting or rotating; otherwise it highlights the available crate with lowest sequence ID. This is a reference-order heuristic, not an online optimizer that guarantees recovery from an arbitrary state.

Source: [queue generator and initialization](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L62-L76), [hint](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L137-L144).

## 8. Player input, scheduling and termination

choose(i) accepts the head of lane i only in play mode, and only if there is a free active slot. Before the move, it stores a snapshot. Five active slots are a resource constraint: a crate with no matching exposed cube occupies a slot until another collection exposes its color or the player undoes the move.

step() obtains camera-dependent candidates, filters active colonies to those with a nonempty matching bucket and selects one with tick modulo the current eligible count. This is a round-robin-like policy over a changing eligible list, not a strict long-term fairness guarantee.

~~~js
let o = active[tick++ % active.length];
let p = o.p, i = b[p.c][0];
vox[i] = -1;
left--;
p.n--;
applyGravity(vox, drops);
if (p.n === 0) slots[o.i] = null;
~~~

The win condition is L = 0. On victory, unlockNext persists the next unlocked stage immediately, with a maximum level of 100. Game over is a global deadlock test, not a time limit:

- all five active slots are occupied **or** all reserve lanes are empty;
- and no active crate has a matching target accessible from any cardinal side.

A color that is invisible at the current angle is not, by itself, a loss. Automatic rotation may expose it. If auto-rotation is paused, the player can manually rotate or resume. Undo is an escape from a bad choice, not an extra cube-generating mechanic.

Source: [choose](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L110), [step and modal handling](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L244-L245).

## 9. Game loop and numerical time

requestAnimationFrame invokes frame(now) before a browser repaint. Frame rate is not fixed at 60 FPS. The implementation computes

![Equation 12: delta-time](docs/equations/12-delta-time.svg)

in seconds, using zero for the first normal frame. The cap limits catch-up work after a stall or app switch, at the cost of discarding excess elapsed real time. This is not a wall-clock simulation.

With automatic rotation enabled and no drag:

![Equation 13: rotation](docs/equations/13-rotation.svg)

where ω = 0.55 rad/s for Levels 1–2 and 0.42 rad/s thereafter. Nominal rotation periods are about 11.4 and 15.0 seconds. Manual dragging pauses collection; after a substantial swipe, automatic rotation resumes after 1.8 seconds. The speed control does not multiply ω.

A fractional accumulator schedules collection attempts:

![Equation 14: time-budget](docs/equations/14-time-budget.svg)

![Equation 15: step-count](docs/equations/15-step-count.svg)

s is the 1×, 2× or 4× speed setting. The engine calls step k times, but a step need not collect a cube. These are attempt rates, not guaranteed throughput. At Level 1, the nominal rate is 32 attempts/s at 1×; at Level 6 and above it is 42. Multiple steps share the current frame's angle.

The frame also advances visual timers by Δt·s, prunes expired animation objects, refreshes dirty UI at intervals above 90 ms, schedules audio and draws. Audio uses its own clock, as discussed later. A cleaner future engine would explicitly reset accumulator state on restart, use a simulation clock separate from rendering and record time-stamped inputs for reproducibility.

Source: [frame and controls](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L261-L262).

## 10. Projection and rendering

### 10.1 Matrix formulation

Canvas is two-dimensional. ANTWORKS simulates 3D appearance using an orthographic-style axonometric projection with no perspective division.

For a centered horizontal coordinate (x-N/2, y-N/2) and vertical z, the rotation matrix is

![Equation 16: rotation-matrix](docs/equations/16-rotation-matrix.svg)

The screen position is

![Equation 17: projection-matrix](docs/equations/17-projection-matrix.svg)

Here s scales the world to fit the stage. Canvas y increases downward, so a positive z moves the cube upward on screen. The 0.43 and 0.88 factors are tuned visual proportions, not a physically calibrated camera. This is not a fixed-angle isometric engine.

### 10.2 Face generation, culling and painter's algorithm

For each occupied voxel, the renderer checks the neighboring cell in the camera-facing x and y directions and above. An exposed face becomes a quadrilateral by projecting its four vertices. Faces are sorted by an approximate depth key:

![Equation 18: depth-key](docs/equations/18-depth-key.svg)

Small face-dependent offsets break up layer ordering. Drawing from smaller to larger key imitates occlusion (Painter's Algorithm). This is not a per-pixel depth buffer; pathological overlap can occur.

The three faces use RGB multipliers 0.68, 0.84 and 1.08 with channel values clamped at 255. There is no dynamic lighting model. The canvas resolution uses devicePixelRatio capped at 1.7 to limit rendering cost.

Source: [resize, project and face](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L246-L249), [draw](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L255-L260).

## 11. Animation and interpolation

The ant's visual progress is u = min(1,t/d), where d is randomly selected between 1.18 and 1.50 simulation seconds (upper endpoint excluded). The animation is piecewise:

| Interval | Visual action |
|---|---|
| 0 ≤ u < 0.48 | Interpolate from nest to target |
| 0.48 ≤ u < 0.64 | Pickup animation |
| 0.64 ≤ u ≤ 1 | Interpolate back to nest, carrying cube |

Linear interpolation is

![Equation 19: lerp](docs/equations/19-lerp.svg)

The outward phase uses q = u/0.48 and the return phase uses q = (u-0.64)/0.36. A sinusoidal bob makes motion less mechanical. The ant's facing direction comes from atan2 of a small forward difference along the path. For leg index k, visual leg movement includes

![Equation 20: leg-motion](docs/equations/20-leg-motion.svg)

The target's screen position is recalculated as the world rotates. Falling blocks likewise interpolate between their recorded start and destination heights. At most 140 ant animation objects and 120 falling-block objects are retained by the collection code.

This is kinematic animation, not an autonomous-agent simulation. Ants do not plan routes, avoid each other, or physically cause a voxel removal at pickup time. The falling overlay can temporarily overlap the already-compacted logical world.

Source: [ant, lerp, drawDrop, antMotion](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L251-L254), [collection animation events](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L244).

## 12. Audio synthesis and mobile recovery

### 12.1 Generating original music

The music is a procedural playback of an authored 8-bar, 64-step note sequence, with chord, melody, arpeggio and bass layers. It is not a recording and does not require an external audio file.

A MIDI note n maps to equal-tempered frequency

![Equation 21: midi-frequency](docs/equations/21-midi-frequency.svg)

For example, n = 69 is A4 = 440 Hz and n = 72 is C5 ≈ 523.25 Hz. Each note is synthesized by a sine or triangle oscillator and shaped by a gain envelope. A simplified sine component is

![Equation 22: sound-wave](docs/equations/22-sound-wave.svg)

The actual envelope uses an 18 ms linear attack and exponential decay to a positive floor of 0.0001; exponential ramps cannot target zero. Notes connect to a shared music gain bus (nominal gain 0.13), then the destination. SFX connect separately to the destination and have independent controls.

Each music step is 0.32 seconds; the nominal loop is 64×0.32 = 20.48 seconds. The scheduler looks ahead 0.18 seconds using AudioContext.currentTime, not frame count. When it falls behind, it schedules forward from the current audio time rather than replaying a huge backlog.

### 12.2 Why audio disappeared on mobile

Browsers may suspend or interrupt Web Audio when the user switches apps, locks the screen or leaves a page. A context can even report running without reliably producing audible sound on a particular device. Recovery should not be coupled to whether the gameplay simulation still runs.

V5.3 implements the following recovery strategy:

1. On backgrounding, mark that a new gesture may be needed, reset the scheduling cursor and mute the music bus when the document is hidden.
2. On visibility, pageshow or focus, attempt to resume an existing context.
3. On the next trusted pointer/touch/key/click event, rebuild a context flagged as interrupted, faulty or closed.
4. Reset note timing, restore the intended music gain and leave the independent SFX preference intact.
5. Isolate audio exceptions so an audio fault does not kill the animation loop; preserve the user's preference even on a fault.

The code throttles non-gesture resume attempts to 1.2 seconds. It checks the context identity in asynchronous callbacks so an old context cannot overwrite current audio state. Settings are saved locally. The recovery was tested against mocked browser/audio APIs; actual iPhone behavior still requires a real-device test. Browser autoplay policies may require a user gesture, so automatic audible recovery is not guaranteed.

Source: [audio state and lifecycle](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L145-L216), [note scheduling and controls](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L217-L243).

## 13. UI, persistence and undo

### 13.1 DOM identity

V5.1 fixed a touch-interaction defect: replacing the entire reserve DOM approximately every 90 ms could remove a button between touch-down and touch-up. V5.3 maintains 15 reserve button nodes and updates their attributes/content only when the queue signature changes. Active-slot nodes can still be rebuilt because they are disabled display elements. This illustrates why preserving identity matters in event-driven UI, not just how fast the UI renders.

### 13.2 Local persistence

| Key | Meaning |
|---|---|
| antworks-v5-level | Currently selected level |
| antworks-v52-max | Highest unlocked level |
| antworks-v52-cleared | Highest completed level |
| antworks-music | Music on/off |
| antworks-sfx | Effects on/off |

readProgress migrates older saves using the current level as a lower bound for unlocks. Selecting or restarting an earlier level cannot lower the maximum. At victory, the new unlock is written before the modal appears.

localStorage is scoped to the browser's storage environment and origin (scheme, host, port), not the GitHub account, URL query string or repository path. Sites under the same origin should use distinct keys. Private browsing, clearing site data, browser restrictions or another device may cause progress to be absent. It is not cloud save or secure anti-cheat storage.

Only progression and sound preferences persist; the current grid, queue and active slot counts do not. Reloading regenerates the selected puzzle from its seed.

### 13.3 Undo

Before each crate selection, snapshot clones the typed array, lane packets and active packet objects, and saves remaining count and round. Up to 35 snapshots are retained. Undo pops one state and clears transient ant/fall animations. The camera angle, audio and time accumulator are not rewound; unlocks are intentionally not reduced. This is logical undo, not exact deterministic time travel.

Source: [storage, selection and snapshots](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L76-L110), [renderUI](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L113-L136), [audio preferences](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L146-L153).

## 14. Complexity and performance

Let M = N²H, F = number of generated visible faces, P = number of reserve plus active packets, and J = number of snapshots.

| Operation | Approximate time | Explanation |
|---|---:|---|
| Index / neighbor lookup | O(1) | Flattened array |
| makeModel | O(M) | Visit every voxel once |
| candidates (all sides) | O(N² + N log N) | Up to four N-line scans, each up to N cells; O(N) candidates |
| candidates (camera) | O(N² + N log N) | At most O(N) first-hit cells, each with O(N) ray traversal and constant samples |
| applyGravity | O(M) | Scan all columns |
| successful step | O(N² + N log N + M) | Candidate lookup and compaction |
| makeQueue | O(M(N² + N log N + M)) | Approximately M removals plus crate-level scans |
| draw | O(M + F log F) | Iterate dense grid, then sort faces |
| snapshot | O(M + P) | Clone current logical state |
| history payload | O(J(M + P)) | J ≤ 35; actual JS object overhead is additional |

These are simplified upper bounds for core data operations, not measured device latency. Since H≥1, O(M²) dominates the current generator's worst-case bound. At Level 11+, 5,491 cubes imply roughly 30 million grid positions scanned by full-world compaction during one reference generation, before other work and allocation overhead. There is no guarantee of smooth 60 FPS on all devices.

Priority improvements:

- Compact only the modified column: O(H) instead of O(M).
- Separate pure state transitions from animation events; avoid allocating visual records during generation.
- Maintain column heights and cache visibility at relevant changes; invalidate caches after gravity or rotation.
- Keep reserve node identities stable and profile canvas draw costs.
- Move expensive level generation to a Web Worker if main-thread stalls matter; measure before changing architecture.

## 15. Verification and debugging

Previous V5 ordered-policy simulations reported these outcomes using the front-facing rules and automatic rotation. Times are simulated game seconds at nominal 1×, not wall-clock timings or a benchmark of the current device.

| Level | Cubes | Crates selected | Simulated time | Outcome |
|---|---:|---:|---:|---|
| 1 | 125 | 10 | 34 s | Win |
| 2 | 216 | 11 | 39 s | Win |
| 3 | 512 | 32 | 143 s | Win |
| 4 | 1,000 | 51 | 293 s | Win |
| 5 | 2,535 | 151 | 996 s | Win |

These runs establish existence of a tested trajectory for those specific simulation conditions, not an exhaustive proof. V5.1 was tested with mocked DOM interactions, V5.2 with mocked progression/level selection and V5.3 with mocked audio recovery. JavaScript syntax checks passed during those changes. There is no committed automated test suite yet, and no claim of comprehensive real-device verification.

Suggested assertions (illustrative; not wired into the game):

~~~js
function checkCounts(vox, lanes, slots, left) {
  const blocks = Array(7).fill(0);
  const capacity = Array(7).fill(0);
  for (const c of vox) if (c >= 0) blocks[c]++;
  for (const p of [...lanes.flat(), ...slots.filter(Boolean)]) {
    if (p.n <= 0) throw Error("Invalid packet");
    capacity[p.c] += p.n;
  }
  if (blocks.reduce((a, b) => a + b, 0) !== left)
    throw Error("Incorrect remaining count");
  if (blocks.some((n, c) => n !== capacity[c]))
    throw Error("Color capacity mismatch");
}
~~~

A regression suite should cover:

| Scenario | Expected property |
|---|---|
| Same level generated twice | Identical voxel grid and reserve sequence |
| Index/unpack round trip | Every valid coordinate is recovered |
| Gravity | No holes below an occupied cell; color histogram unchanged |
| Candidate visibility | All returned targets are occupied at z = 0, unique and in correct buckets |
| Angle near cardinal boundaries | No invalid index; tolerance handled |
| Collection | Exactly one matched voxel/capacity removed per successful step |
| Full slots, color hidden only at current angle | No premature loss |
| Winning and replaying older stages | Maximum unlock never decreases |
| Undo | Prior logical counts and queue restored |
| Repeated tap during rotation | Same reserve DOM button survives |
| Background / foreground / interrupted audio | Game loop continues; audio preference preserved |
| Device test | Safari and other target browsers, rotation, long sessions, sound recovery |

## 16. Research extensions and refactoring

The game is a small deterministic-structure numerical simulation with stochastic generation, constrained actions and a terminal objective. Its connection to applied mathematics is broader than graphics.

### 16.1 State-space search and dynamic programming

Define an action as choosing a legal reserve lane or waiting/rotating. A cost could combine elapsed simulation time, selections, blocked slots and undo count. A finite-horizon Bellman equation is

![Equation 23: bellman](docs/equations/23-bellman.svg)

A full state including camera timing and scheduling is very large; exact dynamic programming is infeasible for large grids without abstraction. Beam search or Monte Carlo Tree Search with time-discretized actions, state hashing and a bounded rollout budget may provide better hints. A* requires a suitable state representation and admissible heuristic if optimality is claimed. The current hint implements none of these searches.

### 16.2 Difficulty calibration as an experiment

For a seeded level, define metrics such as packet count, accessible color diversity, fraction of blocked active slots, expected completion time and success rate under a standardized policy. Run a distribution of heuristic and random policies rather than relying on one trajectory. Compare common random seeds across designs to reduce Monte Carlo noise.

A logistic model could estimate the probability of success:

![Equation 24: logistic](docs/equations/24-logistic.svg)

Candidate features: cube count, colors, noise level, patch width and queue fragmentation. Such a fitted model requires actual simulated or user-consented play data, out-of-sample evaluation, and a definition of the player policy. No fitted model or telemetry is present today.

### 16.3 Modularization

Suggested future repository structure:

~~~text
index.html
style.css
src/
  state.js       # typed arrays, invariants, snapshots
  generator.js   # seeded model and reference queue
  visibility.js  # candidate sets, DDA
  physics.js     # pure column compaction
  rules.js       # actions and termination
  solver.js      # validation and hint search
  engine.js      # simulation clock
  renderer.js    # projection and drawing
  animation.js   # visual event processing
  audio.js       # scheduler and recovery
  storage.js     # persistence and migration
tests/
  rules.test.js
  generator.test.js
  visibility.test.js
~~~

Use pure functions and explicit state dependencies before introducing a framework. The current global-state single-file architecture is convenient for rapid prototyping; the suggested files do not exist as part of V5.3.

## 17. Reading map and exercises

Read the actual source in this order rather than starting with the long frame function.

| Topic | Pinned source |
|---|---|
| Representation | [Lines 7–15](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L7-L15) |
| Visibility | [Lines 16–44](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L16-L44) |
| Gravity and generation | [Lines 45–76](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L45-L76) |
| Progress and undo | [Lines 78–110](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L78-L110) |
| UI and hint | [Lines 111–144](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L111-L144) |
| Music and recovery | [Lines 145–243](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L145-L243) |
| Rules and game outcome | [Lines 244–245](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L244-L245) |
| Rendering and animation | [Lines 246–260](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L246-L260) |
| Game loop and input | [Lines 261–262](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L261-L262) |

Exercises for a reader familiar with Python, econometrics or numerical methods:

1. Implement idx and unpack using NumPy-compatible coordinates and verify round trips for N = 5.
2. Build a 3×3×3 grid; collect one bottom cell and verify the conservation equations.
3. Implement a 2D DDA traversal and compare its results against brute-force ray/rectangle intersection.
4. Replace full-world gravity with single-column compaction and compare outputs on randomized valid boards.
5. Simulate ordered, greedy-visible and random crate-selection policies over many seeds. Report success rates, confidence intervals and selection counts.
6. Add a state hash and beam-search hint with a capped expansion budget. Compare it to the current earliest-ID heuristic.
7. Profile the actual browser at Levels 1, 5 and 11. Record frame duration and generator latency before attempting optimization.
8. Test audio recovery on a physical iPhone while switching apps and locking/unlocking the screen.

The most important engineering principle is to keep **game state, transition rules, numerical time, and visualization distinguishable**. A correct simulation is testable without a picture; a compelling picture is not proof of a correct simulation.

---

[ภาษาไทย](TECHNICAL_GUIDE_TH.md) · [Source baseline](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html) · [Repository](https://github.com/Pokpongg/antworks)

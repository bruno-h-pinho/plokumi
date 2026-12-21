## 1. CORE CONCEPT

Plokumi is an original game inspired by the classic Tetris mechanics, but with added elements of combat, survival, and equipment discovery.

The visual universe is built around toys and colorful wooden blocks. Tetrominoes are no longer just geometric shapes — they now represent wooden boxes hiding equipment, weapons, and other surprises.

The player needs to arrange the tetrominoes, clear lines, and break open as many boxes as possible to uncover weapons, which will be used against an enemy positioned at the top of the board — a toy army.

At the same time, the player must preserve the wooden base itself, which has a limited amount of durability.

The core idea is to turn every completed line into a chance to discover resources, strengthen your arsenal, and survive the opponent.

---

## 2. THE ENEMY — A TOY ARMY

The enemy is no longer just an abstract entity that merely drops pieces: it is physically represented on screen by two simple units, designed to need no complex animation (a sprite plus a sound effect is enough):

### Planes
- Appear suddenly at the top of the board.
- Drop a tetromino (box or container) onto the stack.
- Disappear shortly after.
- No elaborate flight animation is needed: a static plane sprite plus an engine/whoosh sfx already sells the moment.

### Toy soldiers
- Appear at the top edge of the board.
- Fire at a specific column of the stack.
- If the column is clear of blocks all the way down, the shot strikes the wooden base directly, damaging its durability.
- If there is any block in the column, the block absorbs the impact (cracking/breaking visually) and the base takes no damage.

**Scope decision:** Soldiers and planes have no health of their own and cannot be individually destroyed. They act, attack, and leave, like a continuous wave. Giving each soldier its own health would turn the game into a Tower Defense, which goes against the design guideline (section 13) of keeping the puzzle as the core mechanic.

---

## 3. THE BASE — A VITAL, LEGIBLE TARGET

The wooden base needs to read to the player instantly as the thing keeping them alive — the phone screen should feel like a battlefield.

Visual guidelines:
- A durability bar always visible, with a wood texture that progressively cracks as damage increases.
- Immediate visual feedback on every hit (wood chip, particle, slight camera shake).
- The base occupies the bottom edge of the board, reinforcing that it is the "ground" that must be defended.

The stacked tetrominoes act as an extra layer of protection: each column with blocks stacked on it protects the base directly beneath it. This creates the game's central tension — stacking too much becomes a risk (section 4), stacking too little exposes the base.

---

## 4. STACK HEIGHT LIMIT

If the player could freely stack blocks up to near the top of the board, every column would be covered and the player would become practically invulnerable, killing the game's tension. To prevent this, two mechanics work together:

### 4.1 Soft ceiling
- A visible line (e.g. a red dashed line) marked at roughly 65–70% of the board's height.
- Crossing it is **not** a game over, but it triggers an "Alert" state: planes drop pieces faster, soldiers fire more often, and the soundtrack shifts layer (section 10).
- To prevent the state from flickering back and forth ("flapping"), use hysteresis: Alert activates when crossing ~70% height and only deactivates once the stack drops below ~55%.

### 4.2 Smart soldier targeting
- Instead of aiming at random columns, soldiers prioritize the column(s) with the tallest current stack.
- In case of a tie between equally tall columns, the choice between them is random, so it isn't 100% predictable.
- **Mandatory telegraph**: Before firing, show a reticle/laser on the target column for 0.5–1 second. This makes the attack fair and reactive (the player can defuse the risk by moving pieces) instead of punishing and arbitrary.

These two mechanics reinforce each other: the soft ceiling pressures the player to keep the overall board lower, while smart targeting pressures specifically the riskiest column at any given moment — together, they prevent "just stack everything" from being a safe strategy.

---

## 5. TETROMINO AND EQUIPMENT IDENTITY

Equipment can take shapes inspired by the tetrominoes themselves, creating a visual and mechanical link between the piece and its reward.

Initial proposals:
- **I-tetromino — Rocket**: Offensive equipment that fires a single high-damage shot when found.
- **O-tetromino — Tank**: Patrols the surface of the base, firing automatically.
- **T-tetromino — Cannon**: Continuous fire, intermediate range and attack speed.
- **L-tetromino — Helicopter**: Aerial attack, can ignore obstacles.

These associations are initial proposals and may change during development.

### Terminology
- **CONTAINER** → The whole tetromino that holds a weapon inside.
- **BOX** → Parts of, or the whole, empty tetrominoes (no weapon).

---

## 6. CONTAINER MECHANIC (REVISED)

The old model (requiring *every* block of the container to be cleared by completed lines, one by one) was dropped because it was tedious — a container can spread across several lines, and completing all of them is rare and frustrating.

### New flow
1. A line is completed.
2. For each cell in that line, the game checks whether it belongs to a container.
3. Cells belonging to **regular boxes** (no weapon) are removed normally, as in classic Tetris.
4. If **any** cell in the line belongs to a container, the entire container is "triggered" — even though the rest of its cells may be outside the completed line.
5. All of the triggered container's cells detach from the static grid and fall together, moving straight down through the board and exiting through the bottom edge (ignoring collision with other blocks, since it's "leaving the scene").
6. Once the container has fully exited the board, the weapon is released and strikes the enemy.
7. After the line removal + container exit, a **per-column gravity pass** runs: Blocks left above the now-empty cells fall down to fill them (similar to Puyo Puyo, not the whole-row shift of classic Tetris).

### Architecture note
This new flow requires clearly decoupling three systems:
- `LineClearSystem` (detects and removes completed lines)
- `ContainerSystem` (tracks which cells belong to which container and decides when it's triggered)
- `GravitySystem` (recalculates the fall of remaining blocks per column)

This separation is a good opportunity to demonstrate low coupling and SRP — one of the project's stated goals.

**Possible future extension (not required for the first prototype):** if gravity causes a new line to complete automatically, this could become a combo/cascade system. Mark as a *stretch goal* to avoid inflating the initial scope.

---

## 7. BOX CONTENTS

Not every box needs to reveal a weapon. Possible contents:
- Common weapons
- Rare weapons
- Ammo or upgrades
- Special equipment
- Empty boxes

Different probabilities per content type create anticipation, making every completed line potentially interesting.

---

## 8. COMBAT AND SURVIVAL SYSTEM

### Health and durability — does it make sense to have both bars?
Yes, it's recommended to keep both, as they serve different and complementary roles:
- **Enemy health bar**: Gives the player a clear progress metric and defines the win condition.
- **Base durability bar**: Is the "risk timer" — what's at stake with every stacking decision.

Individual soldiers and planes do **not** have their own health bar (see section 2) — this prevents the game from becoming a Tower Defense and keeps combat a consequence of the puzzle, not a parallel unit-management system.

### End conditions
- **Victory**: Defeat the enemy (bring its health bar to zero).
- **Defeat**: Lose all of the base's durability.

Combat does not replace the puzzle — arranging the tetrominoes remains the core mechanic, and weapons are a consequence of the player's decisions.

---

## 9. LAYERED AUDIO

The soundtrack (base theme: "Kumiplok — Main Theme") is already planned in layers (Foundation, Momentum, Intensity). This structure fits perfectly with the new risk system:

- **Foundation layer**: Calm soundtrack, toy theme, normal board state.
- **Momentum layer**: Activates when the player crosses the soft ceiling (section 4.1) — adds percussion and tension elements, without replacing the previous layer (it stacks on top of it).
- **Intensity layer**: Activates when multiple soldiers are firing at the same time (e.g. 3 or more on screen simultaneously) — overlapping gunfire sounds, controlled chaos.

### Technical control of sonic chaos
To prevent the audio from becoming an incomprehensible mess when many soldiers fire at once:
- Limit the number of simultaneous gunfire sfx instances (max polyphony, e.g. 4–5 at a time).
- Apply *ducking* (temporarily lowering the volume of other layers) whenever an enemy line (section 10) is playing, to guarantee legibility.
- Suggested implementation: Unity AudioMixer with Snapshots ("Normal", "Alert", "Chaos"), automatically blended based on two game-state variables: Current stack height (as a ratio relative to the soft ceiling) and the number of active soldiers on screen.

---

## 10. ENEMY DIALOGUE SYSTEM

The original idea was to reuse the Emojiline system from Manna: Odds & Choices (short lines + expression/emoji, organized by gameplay event). As the Plokumi concept moves away from a single antagonist toward a **toy army**, it makes more sense to adapt rather than directly copy it:

### Proposal: a "Toy General"
Instead of each individual soldier or plane speaking (which would clutter both the screen and the audio), keep **a single commander character** who comments on the battle from outside it — reusing the Emojiline architecture (event categories, short text + expression), but re-themed for Plokumi's universe.

Event categories reused from the original design:
1. When dropping a piece
2. When the player finds a weapon
3. When taking damage
4. When at low health
5. About to win
6. Upon defeat

New categories, specific to Plokumi:
7. Player crosses the soft ceiling (e.g. "Now we're talking — all units, attack!")
8. A container escapes through the bottom of the board (the General's frustrated comment)
9. Player's base at critical state (final taunt)

This preserves the personality and humor value that Emojiline brought, while avoiding the problem of "lines from a character that no longer quite exists in the same form" — the General is the face of the army, so it still makes sense for him to have a confidence arc rising and falling with his own health, exactly like the original system.

---

## 11. VISUAL IDENTITY AND ART DIRECTION

- Wooden-toy aesthetic: Colorful, playful, stylized.
- Colorful wooden boxes representing the tetrominoes.
- Breaking animation when lines are completed (boxes) and "falling out" animation (containers, section 6).
- Equipment and weapons stylized as toys.
- An arena built from wood and blocks.
- A charismatic toy General at the top of the board.
- Visual effects for shots, explosions, and destruction, always legible even on a small phone screen.

Breaking boxes and containers exiting the board should be the main moments of visual satisfaction in the gameplay — the player needs to clearly perceive when something was discovered and what it was.

---

## 12. DESIGN GUIDELINE

The priority is to preserve the tetromino puzzle experience. Plokumi should not turn into a traditional Tower Defense — combat is a consequence of the player's decisions while arranging the boxes, never an independent parallel system.

The experience should balance three elements:
- **Puzzle**: Arranging the tetrominoes and clearing lines.
- **Discovery**: Breaking boxes and releasing containers.
- **Survival**: Using the resources found to defeat the enemy and preserve the base.

---

## 13. FIRST PLAYABLE PROTOTYPE

To validate the concept without excessively increasing initial complexity:
- One arena.
- One General (enemy) with a health bar.
- Simple planes and soldiers (no health of their own, no complex animation).
- The seven classic tetrominoes.
- Wooden boxes with a breaking animation.
- Three weapon types.
- Base durability bar.
- Container mechanic with fall-out + gravity (section 6).
- Soft ceiling with hysteresis (section 4.1).
- Smart targeting with telegraph (section 4.2).
- Enemy health bar.
- An initial set of General dialogue lines (categories 1–6 from section 10).
- Audio in at least two layers (Foundation + Momentum).

The goal of this first version is to validate whether the loop of **fit pieces → break/release → discover → attack → manage risk** is fun and sustains full matches.

---

## OVERVIEW

Plokumi combines the familiarity of Tetris with the satisfaction of breaking boxes, freeing containers, building an arsenal, and facing off against a charismatic toy General in a battle for the survival of a wooden base — where every empty column is a calculated risk, and every stack that's too tall is a trap.
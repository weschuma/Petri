# Petri

A top-down microbial RTS set inside a single petri dish, rendered to look like phase-contrast
microscopy. You steer one bacterial colony against 1–3 AI isolates; cells eat, divide, mutate,
and consume each other until one culture owns the dish.

## Running it

Open `index.html` in any modern browser. That's the whole install — no build step, no server,
no dependencies. Single file, Canvas 2D.

## Tech stack

Plain HTML5 Canvas 2D + vanilla JS in one self-contained file. The original brief asked to
confirm a stack before building; this was chosen so the game runs by double-clicking a file
and stays easy to tweak. Everything lives in `index.html`: simulation, rendering, AI, and UI.

## Controls

| Input | Effect |
| --- | --- |
| Click | Select a cell |
| Drag on empty space | Rubber-band box select |
| Click empty space / right-click | Move order for the selection |
| Click an enemy cell or amoeba | Pursue it |
| `W` `A` `S` `D` | Steer the selection directly |
| `Space` | Halt — stops the cell and returns it to idle |
| `R` | Replicate — the offspring joins the parent's selection |
| `Tab` | Select the whole colony — tap twice to deselect |
| `Esc` | Clear the selection (pauses instead when nothing is selected) |
| Mouse wheel | Focus depth (zoom) |
| Arrow keys / middle-drag | Pan the stage · `C` re-centres |
| `P` | Pause · `?` hides the controls panel |
| `F` `H` `G` | Set selection to forage / hunt / attack (press again for idle) |
| `F11` | Fullscreen (or the button in the corner) |
| `M` | Mute / unmute |
| `N` | Restart — press twice to confirm |

The **fullscreen**, **forage**, **pause** and **restart** buttons sit in the top-right corner.
Fullscreen uses the browser's Fullscreen API; `F11` does the same thing and the button label
follows either route (and `Esc` leaves fullscreen, as browsers enforce). The canvas re-resolves
to the new viewport on every size change, so nothing is stretched or cropped. Restart asks for a second
press before abandoning a live match (the button turns red and reads `abandon?`, and forgets
after ~3 seconds), so a stray click can't wipe a game in progress. On the win/lose screen it
takes you straight back to the setup menu without confirming.

## Rules

**Energy.** A resting cell holds its energy indefinitely — only swimming burns it, and the cost
scales with the square of speed, so drifting is nearly free and sprinting is expensive. Every
move order therefore has a metabolic price. Energy hits zero and the cell dies.

**Feeding.** Cells automatically eat any food they touch. Food sources are never consumed in one
bite: organic matter and corpses exist as clouds of individual pellets, each drained over a
fraction of a second, so eating is gradual and visible.

**No population cap.** Neither you nor the AI has a unit limit. Colonies are bounded by the dish
itself: replication costs energy, energy comes from food, and the agar only replenishes so fast.
A colony that outgrows its food supply simply stops dividing until it finds more — the ceiling is
ecological rather than arbitrary. Expect a big colony to strip its neighbourhood bare and have to
push outward for territory.

**Standing modes, per cell.** Every cell carries its own mode and is born **idle**, holding
position until ordered. Select any cells — or the whole colony with `Tab` — and set them:

| Mode | Key | Behaviour |
| --- | --- | --- |
| **idle** | `Space` | Holds position. Resting costs no energy, so idle is always safe. |
| **forage** | `F` | Below ~66% energy, walks to the nearest food within ~260 units. Organic matter *and* amoebae both count as a meal. |
| **hunt** | `H` | Rivals first, food otherwise. A rival entering the cell's vision preempts whatever meal it was chasing; with none in sight it forages normally. |
| **attack** | `G` | Rival cells only, anywhere in its own vision radius. Ignores food entirely. |

Attack and hunt are **leashed to sight**: a cell that picked its own quarry drops the chase the
moment that quarry leaves its vision radius, then goes back to what its mode says. A chase *you*
ordered by clicking is never leashed — it runs the target down wherever it goes.

Each key toggles: pressing `G` on cells already attacking returns them to idle. The corner button
cycles idle → forage → hunt → attack and reads `mixed` for a split selection. Non-idle cells show
a pip beside their energy bar — colony-tinted for forage, amber for hunt, red for attack — so you
can read your gatherers and your front line apart at a glance.

Offspring inherit their parent's mode, so a lineage bred for attack keeps hunting.

**Clicking a target.** With cells selected, clicking a rival cell *or* an amoeba sends them after
it, tracking it as it moves. This is independent of mode — an idle cell told to chase still
chases. Attack mode only decides what a cell does when you *aren't* giving orders.

**Replication.** Costs 44 energy, needs 70 to start, and takes several seconds with a progress bar.
Passive drain pauses while dividing. The parent is never altered — only the offspring can mutate.
The offspring joins the parent's selection, so a selected cell that divides hands you both.

**Dividing cells are defenceless.** A cell deals **no damage** while replicating, but can still be
damaged normally — its mandibles furl and dim for the duration. Division is therefore a real
commitment: expanding mid-fight, or in contested space, invites a cell to be torn apart while it
cannot bite back. Timing when to divide is the central tension.

**Death.** Cells burst into consumable fragments. Corpses are food, including your own.

**Win / lose.** Win by eliminating every rival cell. Lose when your last cell dies.

## Sound

Every sound is **synthesised at runtime** with the Web Audio API — there are no audio files, so
the page stays a single self-contained document you can copy anywhere. Feeding gives a soft wet
blip, combat a gritty filtered click over a low thump, division a rising tone answered by a pop
when the daughter cell appears, mutation a two-note shimmer, and death a low filtered burst.
Selection and move orders get quiet ticks.

Two rules keep it from turning into noise with hundreds of cells. Each sound type is **rate
limited** in wall-clock time — 500 simultaneous combat hits collapse to a single click — and
**you only hear what you can see**: your own cells are always audible, but rival activity is
silent unless it falls inside one of your light bubbles, so the fog of war is something you
hear as well as see.

**UI sounds.** Menu options, corner buttons, mode changes and pause each have their own short
tone; starting a match gets a rising three-note sting, and winning or losing gets a short
ascending or descending phrase.

**The score** is generative rather than a looping track. A low drone in A minor — four detuned
oscillators through a lowpass filter that a very slow LFO sweeps back and forth — shifts between
four chords every few bars, with sparse pentatonic bell notes scattered over it. Nothing repeats
exactly, so it never develops a recognisable loop point. It stops on the win/lose screen and when
you return to the menu, and restarts with the next match.

Audio starts on the first click of the setup screen, since browsers require a user gesture before
playing sound. `music: on` toggles just the score; `audio: on` (or `M`) is the master switch and
silences everything.

## Mutations

Each division has a chance (base 34%) to grant the *offspring* one random trait at +1. Traits stack
additively down a lineage, and each one maps to a literal appendage that grows with its level, so
you can read a cell's build by looking at it:

| Trait | Effect | Visible feature |
| --- | --- | --- |
| Attack | Damage dealt in combat | Mandibles at the head, larger and more splayed |
| Speed | Movement velocity | Flagella at the tail, longer and more numerous |
| Metabolism | Slower energy drain, larger reserve | Storage granules inside the body |
| Replication | Shorter division time | Septal bands across the body |
| Mutability | Higher odds of future mutations | Pili bristling along the flanks |
| Vision | Larger personal light bubble | A brighter, larger eyespot |

This is the build-diversity mechanic: feed your `+Attack` lineages to make front-line fighters,
cultivate high-vision/high-speed cells as scouts, and decide which lineages are worth the energy.

## Vision

There is no full-map view. Each cell lights a circular bubble around itself, the way a focal plane
only reveals what's under it. Ground you've already seen stays dimly remembered but shows no live
activity, and rival populations read as `?` in the HUD until you actually have eyes on them.
Scouts are how you learn anything.

## The dish

Ambient organic matter drifts in continuously, and neutral ciliated protists graze around the
plate — slow, harmless, and worth a lot of energy if you can run one down. Both replenish over
time, but a crowded dish will draw the food down faster than it returns.

## Tuning

All balance lives in the `CFG` object at the top of the script, and AI personalities in
`DIFFICULTIES` just below it (think rate, aggression, replication threshold and cadence,
perception multiplier). `window.__petri` exposes live game state and `window.__step(dt, n)`
advances the simulation headlessly — both are there for balance testing from the console.

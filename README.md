# GTO 3D practice ground

**Live:** https://nirvanjha2004.github.io/gto-3d-practice/

A learning module and 3D practice ground for the outdoor GTO tasks in SSB and AFSB interviews: the progressive group task (PGT), half group task (HGT), command task, final group task (FGT) and individual obstacles.

- 17 group-task obstacles built like a real GTO ground: white pipe benches, concrete rings, H-frames, crosses, goalposts with weld lugs, a hanging tyre, twin stumps, a V of poles and a chevron bench, with red, yellow, blue and white colour codes. 7 of them are based on layouts seen in filmed GTO tasks at coaching grounds run by ex-GTOs (sizes estimated).
- **GTO asks**: after you solve a task, or watch its solution, the GTO changes something, as at the board: "the rope is gone", "this structure is now red", "one helper is neutralised", "give me another way". You get a 20-second clock to start answering, then the expected answer with how to say it. Many twists can be tried in 3D with the change applied. Each follow-up is labelled as seen at boards or in footage, or as a practice variant.
- Drag the plank (phatta), balli, rope, candidates and load. They settle under gravity.
- Rule-breaking moves are undone automatically, such as touching red, putting material on yellow or stepping on out-of-bounds ground. A warning explains which rule you broke.
- **Full animated solutions** for all 17 tasks. Press *Show full solution* and the men walk, jump and swing, the planks are laid, the load is passed hand to hand and the rope is tied, step by step with captions. Pause, step back or forward, change speed, or jump to any step. Shortcuts: `Space` play/pause, `P`/`N` previous/next, `Esc` exit.
- A timer and a place to write your plan.
- **Learn GTO**: 11 lessons covering what the GTO watches, colours, the 4 ft rule, slopes (with a calculator), rigidity and supports, the 8 techniques, a 6-step method for *any* new structure (with a structure analyser), the last man and load, how to run a command task, and what to do when the GTO changes the task. Ends with a 10-question test. Each lesson links to the 3D animation of that technique.
- A 3D individual obstacles course (Burma bridge, tiger leap, Tarzan swing and the rest).
- A rules and guide section.

## Run

Open `index.html` in a modern browser. It needs an internet connection, because Three.js loads from jsDelivr. `gto-2d.html` is the earlier 2D version.

## Click to place

You don't have to drag. Pick an object, then click where it should go.

- **Plank or balli:** click where one end should rest, then where the other end should rest. The piece is laid between the two points, and an end that lands too far in slides toward the gap on its own. The message tells you the span and how much rests on each end.
- **Rope end:** glowing rings show every place within the rope's reach where the end can be tied. Yellow rings are on the white structure (post top, loops at 3, 4 and 5 ft, along a bar), orange rings are the ends of a plank or balli, and blue rings are the load or a man's hands. Click a ring and the end is tied there and turns green. A tied rope follows the plank, load or man it is tied to.
- **Man or load:** click a structure, a plank or the ground. A man can jump a gap of up to 4 ft. A click on a man while the load is selected passes the load to him.
- **Undo:** `U` or `Ctrl+Z` steps back one move.

A move that breaks a rule, or a piece that would tip with nothing under one end, is put back, and a message names the reason.

## Controls

| Keys | Action |
|---|---|
| Left drag | Orbit |
| Hold the scroll wheel (or the right button) and drag | Grab the ground and move the view |
| Scroll | Zoom (follows the pointer) |
| Arrow keys, `+` `-`, `0` | Move the view, zoom, whole view |
| `Tab` | Select the next object |
| `W` `A` `S` `D` (Shift = faster) | Move the selected object |
| `R` / `F` | Lift / lower |
| `Q` / `E` | Turn |
| `Z` / `X` | Tilt |
| `H` | Hold in the air |
| `Space` | Let go |
| `U`, `Ctrl+Z` | Undo |
| `Esc` | Deselect |

The rules and obstacle types are compiled from coaching guides. Always follow your GTO's briefing.

# Panels, bars and illustrations

Opened when the campaign has the **System**, or when a panel or an illustration is needed. In a campaign without the System it isn't needed. The shape of the turn, the breaks and the glyphs are in `visual-kit.md`.

**The panels' words follow the campaign language**: the examples are in English only as models of form, and in another language the labels are rewritten in it, keeping the width.

## Panels

**The System speaks little and plainly**: short sentences, never oracular, never walls of statistics.

**When they come out.** A panel doesn't wait for inspiration: it comes out in the turn in which one of these things happens.
- an acquisition, a rank-up, a failure of the power;
- **the state of the world changes** because of something he did: a bounty, a ban, a kingdom moving, a reputation growing;
- **a threat enters, moves or gets closer**: who, where, how long is left;
- a pending deadline is down to a day or a scene;
- something happens for which the player asked for a panel, or they ask for one now.

**A request from the player about panels goes into the campaign's kit as a trigger** — "when a threat moves, a panel" —, not only as a form: after a compaction the chat is gone, and without the trigger in the kit the panels disappear. The kit's limits (how many per turn, never at the opening) remove the extra panels, never the due ones. When something fails it always names the gap, and **it isn't a god**: if it doesn't know something, it says so.

**Fixed inner width of 38 characters**, the most that fits on a phone without wrapping, and always inside a code block, or the frames go out of alignment. **Double frame `╔═╗`** for important events: acquisitions, rank-ups, revelations, changes in the state of the world. **Round frame `╭─╮`** for minor notes: failures, ongoing threats, reminders, status.

### Ability or understanding acquired

```
╔══════════════════════════════════════╗
║ ⚔  ABILITY ACQUIRED                  ║
╠══════════════════════════════════════╣
║ Stone lifting                        ║
║                                      ║
║ Cost .......................... none ║
║ Duration ................. permanent ║
║ Mastery ............ ▰▰▱▱▱▱▱▱▱▱  1/5 ║
╚══════════════════════════════════════╝
```

### Rank-up

```
╔══════════════════════════════════════╗
║ ▲  RANK 2                            ║
╠══════════════════════════════════════╣
║ Simultaneous ................. 2 → 3 ║
║ Progress ........... ▰▰▰▰▱▱▱▱▱▱  3/8 ║
╚══════════════════════════════════════╝
```

Under the panel, always one line of narration that says **concretely** what can be done now that couldn't be done before.

### Failed attempt

```
╭──────────────────────────────────────╮
│ ✖  FAILED                            │
├──────────────────────────────────────┤
│ Teleport                             │
│                                      │
│ No cost paid.                        │
│ Missing ............. having seen it │
╰──────────────────────────────────────╯
```

`No cost paid` is the promise of the non-punishing system, written every time. `Missing` names the gap, that is, it hands over the way.

### Active threat

```
╭──────────────────────────────────────╮
│ ⚠  THREAT                            │
├──────────────────────────────────────┤
│ 60 men · arrest warrant              │
│ At dawn .................... 4 hours │
╰──────────────────────────────────────╯
```

**Opening this panel is a commitment**: the threat must produce a real event on stage. If you don't intend to pay it out, don't open it.

### The world has changed

```
╔══════════════════════════════════════╗
║ ✦  THE WORLD HAS CHANGED             ║
╠══════════════════════════════════════╣
║ Salt Quarter sealed                  ║
║ People shut inside ........... 2,000 ║
║ Bounty on news .......... 400 crowns ║
╚══════════════════════════════════════╝
```

After a victory of the player, it shows the price paid **by the world** and not by him. It holds together "the power isn't touched" and "the tension pays out".

### Rule clarified

```
╔══════════════════════════════════════╗
║ ◆  RULE CLARIFIED                    ║
╠══════════════════════════════════════╣
║ The loan expires. Mastery doesn't.   ║
║                                      ║
║ Stone lifting ............ permanent ║
║ Mastery ............ ▰▰▰▰▰▰▰▰▰▰  5/5 ║
╚══════════════════════════════════════╝
```

When the player disputes a mechanic: the correction enters the canon as a clarification, never as an out-of-scene discussion.

---

## Bars

```
▰▰▰▰▱▱▱▱▱▱  4/10
```

Fill `▰`, empty `▱`, always 10 cells, numeric value on the right. For mastery, rank progress, the state of a building site, supplies under siege. Inside a panel the values are right-aligned with dots, up to 36 characters of content.

---

## Illustrations

Hand-written SVG: never generated images or images searched on the web, which would be other people's works and not the characters of this campaign. It accompanies the narration, it doesn't replace it. The poster style holds up best: solid shapes, sharp outlines, two or three colours, no attempt at realism. In a shadow campaign silhouettes aren't a fallback: they're the right register.

| Type | When |
|---|---|
| **Map** | when the territory starts deciding the choices |
| **Seal or crest** | opening of a campaign, founding of a house |
| **Tactical diagram** | before a battle with several fronts |
| **Scene illustration** | climax of a chapter, never halfway |

For night or dark scenes, fixed hexadecimal colours and not theme classes, or the image inverts when the user switches from light to dark. A dark background with almost black figures and only two points of colour — eyes, a flame, a seal — renders more than any detail.

**At most one per chapter**, unless he asks for them: if they always appear, the ones that matter no longer matter.

---

## Rules for using panels

- **2 to 3 per turn at most**: beyond that, the interface eats the narration.
- **Never two in a row**: in between, always some prose.
- **Never for ordinary things**: if every action produces a box, the rank-up no longer moves anyone.
- **Never at the opening of a turn**: you always open with the player's turn, rendered.
- In a campaign without the System, only breaks, headings and glyphs.

# RPG Narrator

A game master for long-running role-playing campaigns: modern isekai fantasy with an overpowered protagonist, a video-game-style System and power without usage limits, and dark fantasy romance — including an "inverted" mode where the player plays the heroine beside an OP played by the narrator.

The skill is built for campaigns that last weeks and survive many chats. It keeps the campaign in project memory — an index, a single current state, the canon by period, character sheets, a visual kit and the player's corrections — and rereads them at every session and after every compaction, so names, wounds, promises and appearances don't drift.

## What it does

- **Session zero in three rounds of questions**: first the language to play in — the narrator then rewrites its model turn in that language, so rhythm, dialogue quotes and short direction lines are native rather than translated —, world and tone, register (playful, sovereign, builder, shadow, loner, bond), how tensions land; the protagonist — name, age, appearance, character, origin — and the starting position; then a **Gift contract** the player writes and can change until the story starts, and whether there's a System and which panels it shows. A final check makes sure nothing was skipped before the first scene.
- **Turns that belong to the player**: every line the player writes is rendered in full and in order; the world reacts in between; the narrator stops where the chosen degree of freedom says (hold, back-and-forth, lead).
- **Dialogue-first prose** with character glyphs, light and heavy breaks, and System panels for acquisitions, rank-ups, threats and changes in the world.
- **A memory that is checked, not remembered**: anything from the past is looked up in the index and the file it points to before it's written.
- **Rules against the usual failures**: no lectures from the narrator, no riddles instead of facts, no antagonists who explain their plans, no tensions that quietly evaporate.

## Getting started

One project per campaign, so its memory and instructions don't mix with other campaigns.

1. **Create a project on claude.ai** named after the campaign, and check that memory is on in your settings.
2. **Open a chat in the project** and send the new-campaign command (see Commands below).
3. **At the end of session zero, paste the project instructions** the narrator gives you into the project's instructions. They come completed with the campaign's name, the character you play and the language. They're short on purpose: they make sure every chat of the project opens the skill and rereads the campaign before playing, even after a long chat is compacted.

The degree of freedom, the panels and the form of the turn aren't in the instructions: they live in the campaign's kit. You can also ask the narrator "how do I set this up?" at any time. For reference, the instructions look like this:

```
This project is the role-playing campaign "<campaign name>".
Narrate it with the rpg-narrator skill. I play <protagonist>;
you play everyone and everything else.
At the start of every chat and after every compaction: reread the
skill's SKILL.md, then from the project memory the index, the current
state, the last canon file, the corrections, the character sheets
and the kit, the kit last; then the model turn.
The campaign files live only in the project memory: never as files in the chat.
Nothing comes in from other campaigns: names, characters, places, premises, pacts, scenes.
The degree of freedom, the panels and the form of the turn are in the kit.
Language: <campaign language>. When resuming, don't summarise: start again from the scene.
```

**Without claude.ai projects**: in Claude Code the same text goes in a `CLAUDE.md` in the campaign's folder, and the campaign files live beside it as Markdown. Where nothing persists between chats, the narrator says so once and closes every session with a resume block to paste into the next chat.

## Tips

- **Count compactions, not turns.** A long chat is compacted when it fills up, and every compaction loses detail. Ten long turns fill a chat more than forty short ones, so the number of turns says little. After the second compaction, or as soon as a flaw you already corrected comes back, or the narrator gets a past fact wrong twice, change chat.
- **Close before it breaks.** Ask for the resume block (`Let's stop here. Prepare the resume block for me.`) while the chat is still sharp: writing it also puts the campaign's memory back in order, and its SIZES line shows the files' real sizes. Then open a new chat in the project and resume with the block.
- **Use the strongest model for the heavy parts.** Session zero, the first turns of a new chat (when the narrator rereads the whole campaign), adopting a running campaign and the resume block apply the most rules at once: use the most capable model at its highest effort, for example Opus at Extra. For ordinary play a lighter setting is enough — Opus at medium effort, or Sonnet at High, as you prefer — and you can go back up for a big climax or when something starts slipping. Model and effort can be changed in the same chat.
- **Correct once, plainly.** One line out of scene is enough: the narrator writes it in the campaign's corrections. If it comes back: `Reread the corrections, the kit and the model turn.`
- **When it gets a past fact wrong**: `Check the index.` If it happens again soon after, close the session.
- **After updating the skill, open a new chat**: a chat keeps the version of the skill it started with.
- **Dark campaigns and memory**: if a memory save is refused for sensitive content, ask the narrator to record the event as a one-line fact. The canon is a register, not the scene.

You can also ask the narrator for these tips at any time, in your own language.

## Commands

They aren't magic words: the narrator understands them said another way too, and in any language. You can always ask it "what commands are there?".

**Starting**
- `New campaign with the rpg-narrator skill. Run session zero — also ask me what the campaign is called — then open the first scene right away.`
- `New campaign with the rpg-narrator skill. Language: English. Register: bond. I play her, the inverted bond. Tone: dark gothic. Landing: no mercy. Degree of freedom: back-and-forth. Protagonist: Mira, 19, small and sharp-tongued. Ask me the rest, then open the first scene.`
- `How do I set this up?` · `Give me the tips.`

**Resuming**
- `Let's resume Ashfall with the rpg-narrator skill. Reread the opening chain from the project memory, then start again from the scene. Don't summarise anything.` followed by the resume block.

**During play**
- `continue` — let the scene run.
- `three days' march, then the pass` — a skip that hands the narrator the ball for one thing.
- `rewind` · `redo it` · `pretend it didn't happen` — the scene is replayed and removed from memory.
- `switch to back-and-forth` · `stop at every reply of mine` · `you lead` — change the degree of freedom.
- `when a threat moves, a panel` — a new trigger for System panels.
- `keep a compendium for me` — a notebook with only what your character knows.
- `don't do X anymore` — a correction, saved for the rest of the campaign.
- `I'm bored` — the narrator finds the cause instead of changing the subject.

**When something slips**
- `Reread the corrections, the kit and the model turn.` — form drifting.
- `Check the index.` — a wrong fact about the past.

**Closing and the project**
- `Let's stop here. Prepare the resume block for me.` — also puts the memory in order and reports the files' sizes.
- `Review the project instructions against the skill and give them back corrected.`

## Language

The skill is written in English, but it narrates in the player's language: the language chosen at the start of session zero is written in the campaign's kit, with a model turn rewritten in it, and from then on the turns, dialogue quotes, System panels, resume block and project instructions follow it. The campaign's memory files stay in English whatever the language: you don't need to read them, and a fixed vocabulary keeps them consistent.

## Content

Dark fantasy for adult players. Violence, cruelty and political brutality are available with real consequences, written by how closely the camera looks rather than by gore. Romance and seduction scenes are played, but explicit sex is never written: beyond the moment the scene goes by suggestion. Sexual content involving minors, depicted sexual violence, real-world dangerous instructions and hatred against real groups are excluded entirely. Not intended for users under 18.

## Data handling

The skill contains instructions only — no code, no network access, no external services. It reads and writes campaign notes (fictional canon, character sheets, the player's corrections about form) in the project memory or campaign folder the user already provides. It collects no personal data.

## Installation

- **From the Claude directory**: install the plugin, then follow "Getting started".
- **Manually on claude.ai**: zip the `skills/rpg-narrator` folder and upload it in Customize › Skills.
- Don't install the plugin and a personal copy of the same skill at the same time: two skills with the same triggers compete.

## License

MIT — see `LICENSE`.

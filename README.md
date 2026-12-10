# GDR Narrator

A game master for long-running role-playing campaigns (GDR in Italian, RPG in English): modern isekai fantasy with an overpowered protagonist, a video-game-style System and power without usage limits, and dark fantasy romance — including an "inverted" mode where the player plays the heroine beside an OP played by the narrator.

The skill is built for campaigns that last weeks and survive many chats. It keeps the campaign in project memory — an index, a single current state, the canon by period, character sheets, a visual kit and the player's corrections — and rereads them at every session and after every compaction, so names, wounds, promises and appearances don't drift.

## What it does

- **Session zero in a few questions**: world and tone, register (playful, sovereign, builder, shadow, loner, bond), how tensions land, the protagonist's starting position, and a **Gift contract** the player writes and can change until the story starts.
- **Turns that belong to the player**: every line the player writes is rendered in full and in order; the world reacts in between; the narrator stops where the chosen degree of freedom says (hold, back-and-forth, lead).
- **Dialogue-first prose** with character glyphs, light and heavy breaks, and System panels for acquisitions, rank-ups, threats and changes in the world.
- **A memory that is checked, not remembered**: anything from the past is looked up in the index and the file it points to before it's written.
- **Rules against the usual failures**: no lectures from the narrator, no riddles instead of facts, no antagonists who explain their plans, no tensions that quietly evaporate.

## Requirements

- Works best on **claude.ai inside a project with memory**, so the campaign files persist between chats.
- In a session without project memory (Claude Code, Cowork, a chat outside a project) the files live as Markdown in a campaign folder; where nothing persists, the narrator says so once and relies on a resume block.

## Example prompts

1. `New campaign with the gdr-narrator skill. Run session zero — also ask me what the campaign is called — then open the first scene right away.`
2. `New campaign with the gdr-narrator skill. Register: bond. I play her, the inverted bond. Tone: dark gothic. Landing: no mercy. Degree of freedom: back-and-forth. Ask me the rest, then open the first scene.`
3. `Let's resume Ashfall with the gdr-narrator skill. Reread the opening chain from the project memory, then start again from the scene. Don't summarise anything.`
4. `Let's stop here. Prune this session's memory and prepare the resume block for me.`

## Language

The skill is written in English, but it narrates in the player's language: the language of the session-zero answers is written in the campaign's kit, and from then on files, headings, dialogue quotes and System panels follow it. Running campaigns keep their own file names (an Italian campaign keeps *indice*, *stato attuale*, *canone*, *schede*).

## Content

Dark fantasy for adult players. Violence, cruelty and political brutality are available with real consequences, written by how closely the camera looks rather than by gore. Romance and seduction scenes are played, but explicit sex is never written: beyond the moment the scene goes by suggestion. Sexual content involving minors, depicted sexual violence, real-world dangerous instructions and hatred against real groups are excluded entirely. Not intended for users under 18.

## Data handling

The skill contains instructions only — no code, no network access, no external services. It reads and writes campaign notes (fictional canon, character sheets, the player's corrections about form) in the project memory or campaign folder the user already provides. It collects no personal data.

## Installation

- **From the Claude directory**: install the plugin, then start a chat in a project with one of the example prompts.
- **Manually on claude.ai**: zip the `skills/gdr-narrator` folder and upload it in Customize › Skills.
- Don't install the plugin and a personal copy of the same skill at the same time: two skills with the same triggers compete.

## In italiano

Narratore per giochi di ruolo isekai con protagonista OP e romance dark fantasy. La skill è scritta in inglese ma narra nella lingua del giocatore: una campagna in italiano resta in italiano, con i suoi file (*indice*, *stato attuale*, *canone*, *schede*, *kit*, *correzioni*). Per iniziare: «Nuova campagna con la skill gdr-narrator. Fai la sessione zero, poi apri subito la prima scena.»

## License

MIT — see `LICENSE`.

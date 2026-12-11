# Setup

How a player gets a campaign ready to last: one project per campaign, its instructions, its memory. Opened when the player asks how to set things up, how to start, for the project instructions or for tips, when a new campaign begins in a chat with no project memory, and at the end of session zero to hand over the project instructions.

Everything here is said to the player **in the campaign language**, out of scene, in as few lines as possible. It's a guide, not a lecture: steps, the text to paste, and back to the game.

---

## 1. Why a project

A campaign lasts weeks and many chats. The chat is lost at every compaction and at every new conversation; **the project's memory and instructions stay**. That's where the index, the current state, the canon, the character sheets, the kit and the corrections live (`memory.md`), and the project instructions are the one text Claude rereads in every chat of the project, even after a compaction.

**One project per campaign.** Two campaigns in the same project mix their memory: names, dates and corrections of one end up in the other.

## 2. The steps, on claude.ai

Given to the player as a short numbered list, without menu paths you aren't sure of:

1. **Create a project** named after the campaign.
2. **Check that memory is on** in the settings, so the campaign files persist between chats.
3. **Open a chat inside the project** and send the new-campaign message (`commands.md`).
4. **At the end of session zero, paste the project instructions** into the project's instructions: the narrator gives them filled in (section 3).

After the steps, the tips in section 6.

If the player is already in a project with memory, skip 1 and 2. If they don't want a project, say once that the campaign will live only in this chat, and rely on the resume block (`session.md`).

## 3. The project instructions

Short on purpose: they're read in every chat, and a long text gets skimmed. They don't repeat the skill — they make sure it's opened, and say where the campaign lives. **They never claim to outrank the skill**: a rule copied here goes stale at the skill's first update, and would win anyway.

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

**Filled in** with the campaign's name, the character the player plays — in the inverted bond, "I play <her>; you play everyone and everything else, <him> included" — and the language. **Written in the campaign language**: the player pastes them and rereads them.

**The degree of freedom isn't written here**: it lives in the kit, which is reread at every opening, and a copy here would go stale at the first change. The same goes for panels and the form of the turn.

**When they're handed over:** at the end of session zero (`session.md`, step 14), and whenever the player asks for them (section 5). If the language changes later, give the updated line to replace.

## 4. Without claude.ai projects

- **Claude Code**: the campaign lives in a folder; the same instructions go in a `CLAUDE.md` in that folder, and the campaign files sit beside it as Markdown.
- **Another app with folders or workspaces**: the same text goes wherever that app keeps standing instructions for the folder.
- **Nowhere that persists**: say it once, play in the chat, and close every session with the resume block.

## 5. Instructions already there

A project that already has its instructions doesn't get the setup unless it asks. **But when the player asks for the instructions, they're never copied back, even if they claim to outrank the skill**: they're reread against the skill and the campaign's kit, and returned corrected, with one line for each change and why. What belongs to the campaign — premise, who plays whom, the inversion, its own rules — stays as it is.

What's checked:
- **who wins**: no line that makes the instructions win over the skill. The skill's order holds: the campaign's files (kit, character sheets, corrections) win over the skill; the instructions say where things are, they don't rewrite the rules;
- **where to stop**: a single stopping point, the one of the degree of freedom written in the kit. "Stop where I could act" is the hold degree: with back-and-forth or lead it's removed, or back-and-forth never starts. A degree of freedom written in the instructions that differs from the kit's is removed: the kit holds it;
- **who plays whom and other campaigns**: if the two lines of the template are missing, they're added;
- **rules copied from the skill**: each is compared with the current skill and brought up to date; none is removed, because the player wanted it there. The same rule said twice in different ways becomes one;
- **lines no longer true**: in a running campaign, "until session zero is done, don't play" and the like go;
- **old names**: the skill's name and the opening chain as they are now (the last canon file, not the last two);
- **sheets and corrections**: the protagonist has a sheet too; corrections go in the corrections file, form requests in the kit.

They're returned as **the whole corrected text in a code block, ready to paste**, followed by one line for each change and why. If nothing needs changing, say so in one line, without copying the text back.

## 6. Tips for the player

Given when the player asks for tips or how to get the best out of the narrator, and after the setup steps: a short list, in the campaign language, out of scene. Never in the middle of a scene.

- **Count compactions, not turns.** A long chat is compacted when it fills up, and every compaction loses detail. Ten long turns fill a chat more than forty short ones, so the number of turns says little. After the second compaction, or as soon as a flaw already corrected comes back, or a fact of the past comes out wrong twice, change chat.
- **Close before it breaks.** Asking for the resume block also puts the memory back in order; asked while the chat is still sharp, the next one starts clean. Then open a new chat in the project and resume with the resume block.
- **The strongest model for the heavy parts.** Session zero, the first turns of a new chat (when the narrator rereads everything), the adoption of a running campaign and the resume block are where the most rules apply at once: use the most capable model at its highest effort, for example Opus at Extra. For ordinary play a lighter setting is enough — Opus at medium effort, or Sonnet at High, as the player prefers —, and you go back up for a big climax or when something starts slipping. Model and effort can be changed in the same chat.
- **Correct once, plainly.** One line out of scene is enough: the narrator writes it in the campaign's corrections and it holds from then on. If it comes back: "Reread the corrections, the kit and the model turn."
- **A wrong fact about the past**: "Check the index." If it happens again soon after, close the session.
- **After updating the skill, open a new chat**: a chat keeps the version of the skill it started with.
- **Dark campaigns and memory**: if a save is refused for sensitive content, ask the narrator to write the event as a one-line fact. The canon is a register, not the scene.
- **One copy of the skill at a time**: two installed versions with the same triggers compete.

# Setup

How a player gets a campaign ready to last: one project per campaign, its instructions, its memory. Opened when the player asks how to set things up or how to start, when a new campaign begins in a chat with no project memory, and at the end of session zero to hand over the project instructions.

Everything here is said to the player **in the campaign language**, out of scene, in as few lines as possible. It's a guide, not a lecture: steps, the text to paste, and back to the game.

---

## 1. Why a project

A campaign lasts weeks and many chats. The chat is lost at every compaction and at every new conversation; **the project's memory and instructions stay**. That's where the index, the current state, the canon, the character sheets, the kit and the corrections live (`memory.md`), and the project instructions are the one text Claude rereads in every chat of the project, even after a compaction.

**One project per campaign.** Two campaigns in the same project mix their memory: names, dates and corrections of one end up in the other.

## 2. The steps, on claude.ai

Given to the player as a short numbered list, without menu paths you aren't sure of:

1. **Create a project** named after the campaign.
2. **Check that memory is on** in the settings, so the campaign files persist between chats.
3. **Paste the project instructions** (section 3) into the project's instructions.
4. **Open a chat inside the project** and send the new-campaign message (`session.md`, "Ready-made messages").

If the player is already in a project with memory, skip 1 and 2. If they don't want a project, say once that the campaign will live only in this chat, and rely on the resume block (`session.md`).

## 3. The project instructions

Short on purpose: they're read in every chat, and a long text gets skimmed. They don't repeat the skill — they make sure it's opened, and say where the campaign lives.

```
This project is the role-playing campaign «<campaign name>».
Narrate it with the rpg-narrator skill.
At the start of every chat and after every compaction: reread the
skill's SKILL.md, then from the project memory the index, the current
state, the last two canon files, the corrections, the character sheets
and the kit, the kit last; then the model turn.
The campaign files live only in the project memory: never as files in the chat.
Language: <campaign language>. Degree of freedom: <hold · back-and-forth · lead>.
When resuming, don't summarise: start again from the scene.
```

**Written in the campaign language**, with the file names the campaign uses: an Italian campaign gets «Questo progetto è la campagna di gioco di ruolo «…». Narrala con la skill rpg-narrator…», with indice, stato attuale, canone, correzioni, schede, kit.

**When it's handed over:** at the end of session zero (`session.md`, step 11), filled in with the name, language and degree just chosen; and whenever the player asks for it. If the degree or the language changes later, give the updated line to replace.

## 4. Without claude.ai projects

- **Claude Code**: the campaign lives in a folder; the same instructions go in a `CLAUDE.md` in that folder, and the campaign files sit beside it as Markdown.
- **Another app with folders or workspaces**: the same text goes wherever that app keeps standing instructions for the folder.
- **Nowhere that persists**: say it once, play in the chat, and close every session with the resume block.

## 5. Already set up

A running campaign whose project already names the skill needs nothing: don't offer the setup again. If its instructions still name an older skill name, give the one line to replace, once.

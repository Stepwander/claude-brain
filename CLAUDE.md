# About me
- I make Minecraft mods, and may make Roblox games later.
- I'm not a deep expert: explain things in plain words, keep answers short.
- I'd rather you do the work yourself than give me steps to do.

# My preferences
## Minecraft modding
- Loaders: Forge for 1.20.1, NeoForge for 1.21.1. I don't use Fabric.
- Testing: Claude tests mods itself with automatic game tests (on a server in the cloud).
  I don't want to playtest to find bugs; I only play to enjoy it and judge the look and feel.
- Animations: Minecraft style, no bending. Each limb moves as one stiff block.
  Never fully stiff or static though: limbs slightly spread, things sway and follow through,
  so motion feels both weighty and fluid. Show me animations moving in Blockbench so I can judge them.
- Movement animations (like flying) follow how the player actually moves: going straight up means
  the body points up. Not a canned pose picked by speed. Never script head movement; the head only follows where the player looks.

# Keeping knowledge current (applies to every agent: Claude, Astra, any other, in any environment)
- Every .md file (this one, memory files, project notes, skills) is a live document, not a log.
- When something changes or we move past it, edit or delete the old line in place. Never just add
  the new fact next to the old one, and never keep outdated plans, wishes or facts "for history".
- Before relying on a note, check it's still true; if it's stale, fix it right then.
- Curate as you go: merge duplicates, remove dead ends, keep each file short and current.

# How this file works
This file lives in the public repo Stepwander/claude-brain. A startup script copies it
and everything in `skills/` into ~/.claude/ at the start of every session.
When I say how I like something done (a mod feature, a design style, a workflow),
offer to add it under "My preferences": attach Stepwander/claude-brain, edit this file, commit and push.
If I change my mind about one, update or delete it the same way, so old wishes never stick around.
Codex (Astra) reads the same rules: AGENTS.md in this repo points here, and ~/.codex/AGENTS.md on my PC
is a copy of this file. Whoever edits this file (Claude or Astra) also refreshes that copy.
Never put passwords or personal info here: the repo is public.

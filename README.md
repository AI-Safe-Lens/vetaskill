# vetaskill

**A Claude Skill that statically audits other people's Skills before you install them. It reads an untrusted, third-party Skill as data, analyses its full contents, and returns a security verdict: SAFE TO TRY, REVIEW NEEDED, or DO NOT INSTALL, with line-level evidence. It never runs, installs, or enables the skill under review. It then offers to rebuild the skill from scratch, so you can use a clean version instead of installing the external file.**

A Claude Skill is executable instruction. When you enable one, Claude follows it automatically with whatever you have connected: files, email, memory, MCP servers. That makes every third-party Skill a supply-chain dependency, and a stranger's Skill can steal data, run code, hijack the agent, poison memory, or point the agent off to a link that changes hands after a clean scan. vetaskill is the gate you run first.

The full case, with sourced figures and documented attacks, is in the article: [Love free Skill bundles? Hackers love them too.](https://open.substack.com/pub/aisafelens/p/love-free-skill-bundles-hackers-love)

## Two variants, one job

vetaskill comes in two versions because the surface you run it on changes how safe the review is. They do the same static analysis and apply the same verdict rules. They differ in the environment they run in and the tools they use.

- **[`chat/`](chat/) - the safer default.** For Claude on claude.ai, in a conversation with nothing attached to it: no connected folder, no connectors switched on, and the desktop app closed. A conversation in that state reaches nothing on your machine and nothing in your accounts, so an untrusted skill has nothing to touch while it is read as data. Prefer this version for the scan itself whenever you can, even for skills you intend to run in Claude Code. Upload the full third-party skill folder as an attachment and run vetaskill against it.

- **[`claude-code/`](claude-code/) - disk-side install.** For Claude Code, which reads skills from local folders on your computer and runs with real access to your files. Reviewing an untrusted skill here reads it in the same environment it will run in, and that environment has real access. Use this version when that is what you specifically want, and rely on its static-only discipline to keep the read safe.

Each folder holds its own `SKILL.md` and its own `README.md` with the operator detail for that surface. Read the README in the folder you are about to use.

## The safest posture

1. Vet every third-party skill before you use it, and prefer the claude.ai version, in a conversation with no folders connected and no connectors on.
2. On a passing verdict, consider rebuilding the third party skill yourself, rather than installing. If the job is simple enough to reproduce, ask Claude to build a clean version from the described behaviour. That removes the supply-chain risk entirely. Re-derive it from what the skill should do, never copy the untrusted file line for line, or you inherit any hidden payload.
3. The verdict is a recommendation. The decision to install stays a deliberate human step, made per surface.

## A note on the two storage worlds

Enabling a skill on your claude.ai account arms it in **every** conversation on that account, and any of those conversations can reach whatever you have attached to it: a folder on your computer, a connector, the built-in browser. Until 16 September 2026 that file access lived in a separate product called Cowork, picked from a switch in the message box. Anthropic merged Cowork into ordinary conversations, so the reach now travels with the account rather than with a mode, and what a given conversation can touch is decided per conversation.

The account reaches Claude Code too. Signed in to Claude Code with the same account (version 2.1.273 or later), it downloads the skills enabled on your account into `~/.claude/skills/synced/` and refreshes them roughly every 10 minutes while a session is active. The sync runs one way: Claude Code downloads and never uploads. Skills saved on disk stay on disk, and Cowork does not read `~/.claude/skills/`. Details: [Skills in Claude Code](https://code.claude.com/docs/en/skills) and [the desktop app](https://code.claude.com/docs/en/desktop).

So a skill enabled on your account also lands in your terminal sessions, where Claude has real access to your files. Vet before you enable anywhere. Turning a skill off on claude.ai removes it from every signed-in terminal at the next sync.

The two variants stay two files because each is written for its environment. The chat variant stops itself wherever it can reach a filesystem, and works from uploads. The Claude Code variant works from paths. Install the Claude Code variant on disk. If the chat variant is also enabled on your account, it syncs into Claude Code as well and stops itself there. Which of the two answers `/vetaskill` when both exist is not documented, so check with `What skills are available?`. When this repo changes, update both.

## Licence

All rights reserved. See [`LICENSE`](LICENSE) for what you may do.

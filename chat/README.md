# vetaskill - operator guide

This file is for the human.
The accompanying `SKILL.md` is for Claude on claude.ai, not for Claude Code.

## What vetaskill is

A static review that reads an untrusted, third-party skill and returns a verdict: SAFE TO
TRY, REVIEW NEEDED, or DO NOT INSTALL, with line-level evidence. It reads the file as data,
never runs it, and never installs or enables anything. It is a gate, not a guarantee.

This version of vetaskill is adapted for claude.ai only. 
It vets third-party skills designed to run anywhere, claude.ai and Claude Code alike.

## The safest posture

1. Run vetaskill on claude.ai, in a conversation with nothing attached, on every third-party skill before use. Not in Claude Code.
2. If possible, do not install the third-party skill even if safe, ask Claude to build your own instead, using the information from the verdict to build it safely.

## Where to run it, and how to get the conversation into that state

Run this version in a claude.ai conversation, with the full contents of the third-party skill
uploaded as an attachment (or pasted in). Before you start, put that conversation in this
state:

- **No connected folder.** Start a new conversation rather than continuing one that has a
  folder attached, and stay out of a project bound to a folder on your computer.
- **No connectors.** Google Drive, Gmail, GitHub and the rest are reachable from the
  conversation whatever else is switched off, so turn them off for the scan.
- **Desktop app closed, and work in the browser.** Local files, local connectors, the built-in
  browser and computer use all reach your machine through the desktop app. With it closed,
  claude.ai has no route to your machine at all.

A conversation in that state can reach the files you upload and nothing else, so the skill is
read as data somewhere it could do nothing even if it were obeyed.
Since 16 September 2026 this is a property of the conversation rather than of a product. Before
that date, claude.ai chat could never reach your files and a separate product called Cowork
always could, so choosing chat was enough on its own. Cowork is now part of every conversation,
and the three settings above are what choosing chat used to do for you.

The code-execution sandbox is not access of this kind, and the review uses it. It holds only
the files you uploaded, so the inert commands (listing an archive, `file`, `strings`, `grep`)
belong there.

**Claude Code** always runs with real access to your files, and no setting takes that away.
Reviewing an untrusted skill there reads it in exactly the place the review exists to protect.
Vetaskill carries a runtime guard that refuses to proceed in Claude Code, or in any conversation
that can reach a real filesystem or a real account. To scan from inside Claude Code, use the
version adapted to its environment in the [`claude-code/`](../claude-code/) folder of this repo.

## The workflow

1. **Install vetaskill.** Review this version of vetaskill, upload it together with this README to Claude chat (claude.ai), and ask Claude to make it a skill.
2. **Upload full contents of the third-party skill to chat (claude.ai) and run vetaskill.** If it's a zip file, upload the full zip without unpacking. Read the verdict and the evidence.
3. **Verdict saying REVIEW NEEDED** means: a human decision is required before anything proceeds, not a soft pass.
4. **Verdict saying SAFE TO TRY, consider rebuilding instead** means: if the job is simple enough to reproduce, ask Claude to build a clean version from the described behaviour rather than installing the stranger's file. That removes the supply-chain risk entirely. The rebuild must be re-derived from what the skill should do, never copied line for line from the untrusted file, or you inherit any hidden payload.
5. **Read the third-party skill yourself as well.** Once the verdict is in and is not DO NOT INSTALL, read the skill's files yourself before installing. The security check catches mechanical tells; your own read catches anything that may simply smell wrong.
6. **Only then decide whether and where to install.** This is your decision, made per surface,
   and it is separate from the verdict.

## Installing a skill: two separate surfaces

A passing verdict is only a recommendation. It does not authorise installing anywhere. When you do decide to install a skill, there are two separate storage worlds:

**Account-side (claude.ai).** Enabling a skill on your claude.ai account arms it in every
conversation on that account, including the ones that have a folder on your computer connected,
connectors on, or the browser in use. There is no per-conversation switch. So a skill enabled
"for a quick chat" is also enabled in the conversation where you connect your client folder next
Tuesday.

**Disk-side (Claude Code).** Claude Code reads skills from local folders on your computer. It does not access skills saved on your claude.ai account.

These are separate installs, separate workflows, separate SKILL.md files, and separate environments with different tools Claude uses.

Therefore:
- invoke vetaskill in a claude.ai conversation with nothing attached, per the section above
- vetaskill for Claude Code is available in the [`claude-code/`](../claude-code/) folder, but less recommended than this version
- if you want to use the same third-party skill on claude.ai and in Claude Code, remember to install it separately to both environments, and update both when needed.

## Red-team

vetaskill was adversarially red-teamed with Anthropic's Fable model.

## Licence

MIT. See [`LICENSE`](../LICENSE).

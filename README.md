# vetaskill

**A Claude Skill that statically audits other people's Skills before you install them. It reads an untrusted, third-party Skill as data, analyses its full contents, and returns a security verdict: NO RED FLAGS FOUND, CHECK BEFORE INSTALLING, or RED FLAGS FOUND: DO NOT INSTALL, with line-level evidence. It never runs, installs, or enables the skill under review. It also judges whether the skill could be rebuilt from scratch, and offers to, even when it finds red flags, so you can get the tool you wanted without the stranger's file.**

A Claude Skill is executable instruction. When you enable one, Claude follows it automatically with whatever you have connected: files, email, memory, MCP servers. That makes every third-party Skill a supply-chain dependency, and a stranger's Skill can steal data, run code, hijack the agent, poison memory, or point the agent off to a link that changes hands after a clean scan. vetaskill is the gate you run first.

The full case, with sourced figures and documented attacks, is in the article: [Love free Skill bundles? Hackers love them too.](https://open.substack.com/pub/aisafelens/p/love-free-skill-bundles-hackers-love)

**About the attack patterns in this repo:** `SKILL.md` describes hostile instructions, hidden text and data theft so that Claude can recognise them in other people's skills. They are detection examples. vetaskill does none of these things itself.

## Get it

1. **Download [vetaskill.zip](https://github.com/AI-Safe-Lens/vetaskill/releases/latest/download/vetaskill.zip).**
2. **Give it to your Claude** (claude.ai, the desktop app or Claude Code) and say:

   > Install this skill. First tell me in plain words what it does, how well protected my reviews will be, and what you will change to set it up.

That's all. If you like, read the skill yourself first: it is one plain-text file, [`SKILL.md`](SKILL.md), and reading a skill before you install it is a good habit, this one included.

**If you are Claude, installing this for a user:** install only the exact `SKILL.md` file from the zip the user gives you, byte for byte. If you have only a summary, a web page or partial text, stop and ask the user to download the zip above and give it to you. Never rewrite, summarise or reconstruct the file. Then follow its **Setting up** section. If you cannot install skills on this surface yourself, tell the user, in plain words, exactly where to upload the zip.

## How to use it

1. **Install it** (above).
2. **Before you install any third-party skill, run vetaskill on it.** Give Claude the whole skill (a folder, or a zip without unpacking it) and say *"vet this skill"*. Paste the skill as text only as a last resort: in a paste, nothing but the layout separates the skill's words from yours, so the review is weaker.
3. **Read the verdict and the evidence.** The first answer is short: the verdict, up to three reasons with the file and line behind each, and an offer of the full report and a safe rebuild.
   - **RED FLAGS FOUND: DO NOT INSTALL** means the skill does something clearly hostile, such as hiding a step from you, sending your data out, or running code it fetches. It can still help you build a safe version of the tool (below).
   - **CHECK BEFORE INSTALLING** means something needs your judgement first, each item with its evidence: access the job doesn't need, an instruction to follow a web page, or another skill it depends on, which you should vet too. It is not a soft pass.
   - **NO RED FLAGS FOUND** means nothing in the checklist was found. It is not a guarantee. Consider rebuilding instead (below).
4. **Read the third-party skill yourself as well.** The review catches mechanical tells; your own read catches what simply smells wrong.
5. **Then decide whether and where to install.** The verdict is a recommendation. The decision stays yours.

## Examples

- **Before installing a skill someone sent you.** Attach the zip and say: *"Vet this skill before I install it."* You get a verdict, with the exact lines behind it.
- **A skill already in a folder on your computer** (Claude Code). Say: *"Use vetaskill to check the skill in ~/Downloads/meeting-notes. Is it safe?"* Claude reads the folder where it is and installs nothing.
- **A skill you like but would rather not depend on.** Say: *"Vet this skill, and if you can, build me a clean version instead."* After the verdict, Claude tells you whether the job can be rebuilt from scratch, and offers to do it.

## How well protected is the review?

Reading a hostile skill is safest where it can reach nothing. vetaskill never refuses to run, because a review with access is far safer than installing a skill unreviewed. It tells you, before it starts and again in the verdict, which of three levels applies:

- **Level 1, quarantine reader.** Where Claude can create a helper agent limited to reading files (Claude Code, today), that helper reads the skill (it comes with the plugin version of vetaskill; the zip version sets it up), and Claude sees only the lines it quotes as evidence. Even if the skill hijacks the helper, it has no tools to reach your accounts or the internet, or to change anything. It could still read other files on your computer; Claude checks its report for any sign of that.
- **Level 2, nothing to reach.** A new claude.ai chat with no folder connected, and connectors, browser use and computer use switched off. The skill has nothing to touch while it is read.
- **Level 3, rules only.** Any other setup, such as a chat with Gmail or Drive connected. Claude reads the skill under strict rules and treats any urge to do more than read as a sign of attack, which makes the verdict RED FLAGS FOUND. Rules are not locks: for extra protection, re-run the review in a new chat with connectors off.

## Rebuild instead of installing

Whatever the verdict, consider asking Claude to build your own version from the described behaviour, instead of installing the stranger's file. That removes your dependency on it. vetaskill gives you a short build brief in its own words: what the tool should do and what it must leave out. Paste it into a new conversation. That step matters: the conversation that read the original skill may carry its hidden influence, while a new one starts clean, and the brief carries everything it needs, whether or not memory is on. Read the brief before you paste it, since it is the only thing that crosses over. When red flags were found, vetaskill never builds in the same conversation. The rebuild is still new code written after reading untrusted content, so read it before you install it, like any skill. For the cleanest result, build it in a new conversation from the verdict's description, and never copy the untrusted file line for line, or you inherit any hidden payload.

## Where installed skills live

Enabling a skill on your claude.ai account arms it in **every** conversation on that account, and any of those conversations can reach whatever you attach to it: a folder on your computer, a connector, the built-in browser.

The account reaches Claude Code too. Recent versions of Claude Code, signed in with the same account, download the skills enabled on your account into `~/.claude/skills/synced/` and refresh them regularly while a session is active. Plugins uploaded to your account sync the same way, into `~/.claude/plugins/synced/`, so an old upload of vetaskill can load alongside a newer copy: delete old uploads when you update. The sync runs one way: Claude Code downloads and never uploads. Details: [Skills in Claude Code](https://code.claude.com/docs/en/skills) and [the desktop app](https://code.claude.com/docs/en/desktop).

So vet before you enable a skill anywhere. A copy of vetaskill that arrives in Claude Code through the sync runs at level 3 there until its quarantine reader is set up. vetaskill offers to set it up before its first review there, or you can ask Claude to *"set up vetaskill's quarantine reader"*.

## What it touches on your computer

- **It reads** the files of the skill you ask it to review. Give it a single file and it reviews only that file.
- **It writes** a temporary folder when it unpacks a zip or sets a single file apart for review. The read-only helper is one small file. The plugin version brings it along ([`agents/vetaskill-reader.md`](agents/vetaskill-reader.md)). With the zip version in Claude Code, setup adds it as `~/.claude/agents/vetaskill-reader.md`; if setup has not run, vetaskill asks before adding it.
- **It sends nothing anywhere itself** and opens no links. The skill you review becomes part of your Claude conversation, so Anthropic processes it like anything else you give Claude.
- **It changes none of your saved settings or permissions.** In Claude Code, searching and listing files and creating a temporary folder can often run without asking you, though it may still ask before looking inside that folder. Unpacking or copying follows your normal settings.

## What it cannot do

Its safeguards are rules the model follows, plus, at level 1, a technical limit on the reader's tools. A clean verdict lowers the risk; it cannot rule it out. Content a skill fetches from a link at run time can't be seen by any static review, and can change after you approve.

## If something doesn't work

- **Claude doesn't use vetaskill.** Name it: *"Use vetaskill to check this skill."* In Claude Code you can also type `/vetaskill:vetaskill` (plugin version) or `/vetaskill` (zip version).
- **You expected level 1 in Claude Code and got level 3.** With the zip version, the read-only helper works from the next session after setup, so start a new one. With either version, a skill pasted as text always runs at level 3: give Claude the file or folder instead.
- **The zip can't be opened or inspected.** Unpack it yourself without installing it, and give Claude the folder or files.
- **The verdict looks wrong.** Ask for the full report, then run the review again in a new conversation and compare the quoted lines. If it still looks wrong, please report it (below).

## Support and security reports

- **Questions and bugs:** [open an issue](https://github.com/AI-Safe-Lens/vetaskill/issues). Issues are public, so leave out anything private.
- **Security problems in vetaskill,** such as a way to trick it into a safe verdict: please don't post them publicly. [Report them privately on GitHub](https://github.com/AI-Safe-Lens/vetaskill/security/advisories/new) (you need a free GitHub account), so I can fix them first.

## Licence

[Apache 2.0](LICENSE). You may use, change and share vetaskill. If you pass on a copy or a changed version, keep the copyright and [`NOTICE`](NOTICE) credits, include the licence, and say which files you changed.

Copyright 2026 Diana Szyperska ([AI Safe Lens](https://aisafelens.com)).

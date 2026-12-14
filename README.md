# unfeature

English | [中文](README.zh-CN.md)

**Every PM skill helps AI write PRDs. `unfeature` fixes how AI thinks before a PRD should ever exist.**

Stop letting AI think in features; derive actions from real human minds.

`unfeature` is a lightweight Agent Skill for 0-to-1 product framing and direction resets. Instead of heavy workflows, PRD templates, or checklists of rules, it guides frontier models through one continuous line of product reasoning—from upstream cause down to live human intent, and back into real-world constraints.

## Why unfeature

Frontier models rarely fail at product design because they lack ideas. They fail because they start from the wrong place:

- **Starting from symptoms and assets:** Hand an AI a set of spreadsheets or a vague goal, and it maps database columns into a 30-item feature list—ten reasonable things at 60/100 each.
- **Skin-deep reframing:** Tell it the result feels flat or overly technical, and it repaints the exact same workflow in a new wrapper (chat bubbles, maps, magazine cards) without touching the underlying problem.
- **Polite agreement & vague caution:** It flips 180 degrees with "You're right," treats secondhand product shutdowns as vetoes, and pads decisions with disclaimers instead of taking a clear stance.

Most PM skill packs make this worse—loading dozens of textbook frameworks (RICE, Kano, PR/FAQ, PRD templates) just helps the model write neater checklists while cramping its own reasoning.

`unfeature` takes the opposite approach: **let strong models reason, and fix the causal logic they reason through.**

## How unfeature thinks

1. **Question the symptom—find why the problem still exists.** Every organization or habit is already at equilibrium, run by experienced people with existing workarounds. Never simplify their world into a caricature just to make an AI feature look clever. Before proposing anything, trace why the pain has persisted upstream—in incentives, power dynamics, hidden friction, or broken information flow.
   - *Flat:* "Small clinic doctors want better patient records, but EHR forms take too long."
   - *Clearer:* "A solo pediatrician spends 90 minutes every night typing notes out of fear of missing a billing detail, yet refuses any tool that puts a screen or recording bot between her and an anxious parent."

2. **Follow that tension into a real person's head—and derive the action from there.** People do not live inside "CRM / Analytics / Alerts." Zoom into the specific 10 minutes someone feels stuck or uneasy, and look at what thought actually crosses their mind—not what widgets can be assembled from database columns or what UI skin looks nicer. Every action has to survive real-world friction: not just effort, but trust and social awkwardness (would they actually bother on a chaotic Tuesday afternoon, believe the output enough to act on it, and feel comfortable doing it around the real people in that room?).
   - *From features:* "Click any contract clause to inspect risk scores across 14 legal categories."
   - *From skins:* "Wrap the same breakdown in a friendly mascot chat."
   - *From the human mind:* "If this client refuses to pay, am I personally on the hook—and what two-sentence email pushes back without sounding difficult?"

3. **Bet on one shift, then test it against real constraints.** Mediocrity is ten reasonable things at 60/100 each. Good product judgment means picking one decisive shift that changes how the person works—and cutting the rest. Compare 2–3 distinct directions only when genuinely competing paths exist (and always call your #1 pick); once one direction clearly holds up best, skip filler alternatives and work through the real domain mechanics, organizational transition, fallback paths, and technical boundaries (permissions, confidentiality, actual data capture).

## Working posture

- **Real behavior before pitches:** Ask 1–2 concrete behavioral questions when reality is missing instead of inventing user scripts, and do not reuse an unconfirmed earlier guess as fact later.
- **Clear stance, concrete harm only:** Skip polite filler and vague caution. Only block or warn when you can name a specific real-world harm (confidentiality breach, financial loss, real political blowback).
- **Outside cases as mirrors, never vetoes:** Check whether an external product's premises actually hold here before borrowing, and understand what the user cares about in a reference product before judging how it was built.
- **Plain domain language:** No rubric-speak, no leaked skill jargon, and no code or mockups until direction is aligned.

## What it looks like

### 1. Redefining the product form: AI read-it-later app

> **You:** We're building an AI read-it-later app that fetches full articles, generates 300-word summaries, mind maps, and tags. How do we get users to actually finish reading what they save?

- **Default AI** optimizes around finishing the reading list: tighter summaries, a daily 3-article digest, audio playback, Q&A over saved links, and reminders to clear unread items.
- **With `unfeature`:** Saving a link rarely means "I will schedule time this weekend to study this." It usually means "I don't have time now, and I'm afraid I won't find this when I need it later." Treating a bookmark list like homework turns a safety net into a chore. Instead of trying to pull users back to read, it reframes the product from a consumption tool into an **output-time recall tool**: save effortlessly, never nag users to review, and surface the exact saved passage and source right when they are drafting a doc, making a decision, or writing code on that topic months later.

### 2. Catching the structural cause before building: AI employee weekly reports

> **You:** We want to build an internal tool that reads employees' Git commits, docs, and chat messages to auto-generate weekly reports for the boss, saving everyone time. How should we design it?

- **Default AI** maps straight onto data sources and features: connect Git, chat, and issue trackers, generate structured "Done / Next / Blockers" summaries, and build a team activity dashboard for management.
- **With `unfeature`:** People don't dread weekly reports because typing takes too long—they dread deciding which credit to claim and which risks are safe to put on record. Piping chat messages and commits straight into an automated report for the boss will push real discussion out of public channels into private DMs within a week, while encouraging noisy commits to game the metrics. Meanwhile, managers rarely want twenty 800-word summaries; they care about what is quietly slipping before anyone admits it. Before designing features, it pauses to ask what the boss actually misses today and how work currently surfaces upward.

## Install

`unfeature` is a single [`SKILL.md`](SKILL.md) in the Agent Skills format. Clone this repository into your agent's skills folder.

**Claude Code**

```bash
git clone https://github.com/wanchenxing/unfeature.git ~/.claude/skills/unfeature
```

**Antigravity**

```bash
git clone https://github.com/wanchenxing/unfeature.git ~/.gemini/config/skills/unfeature
```

**Codex**

```bash
git clone https://github.com/wanchenxing/unfeature.git ~/.agents/skills/unfeature
```

Other agents that support Agent Skills can load the same folder from their own skills directory. To update, run `git pull` inside the cloned folder.

## Usage

Type `/unfeature` (in Codex, `$unfeature`) followed by your product question, or run it in a fresh session when you want to rethink a direction from scratch. Your agent can also trigger it automatically during 0-to-1 product framing or when escaping a flat feature list. Pure coding, bug-fixing, and data verification tasks pass straight through.

## Related

- [deblur](https://github.com/wanchenxing/deblur) — Turn vague feelings and adjectives into visible guesses and concrete verbs before your agent edits files.

## License

[MIT](LICENSE)

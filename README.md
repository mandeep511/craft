# Craft · Expert techniques for AI coding agents

**Describe the result you want, even if you don’t know the technical terms.** Craft turns a vague prompt into an expert plan, helps your agent build it, then checks the parts you shouldn’t have to point out yourself.

[Install](#install) · [Try a prompt](#try-a-prompt) · [How it works](#how-it-works) · [Read the skill](skills/craft/SKILL.md)

![One whiteboard request becomes three design decisions. Draw immediately, show where a collaborator is pointing, and recover strokes after a disconnect.](assets/whiteboard.svg)

## Install

Run this in your project. The [Skills CLI](https://github.com/vercel-labs/skills) supports **Claude Code, Codex, OpenCode, Cursor** and other agents.

```sh
npx skills add mandeep511/craft
```

Requires Node.js 22.20+ for the installer. Add `-g` to install across projects. Craft itself is plain Markdown.

**Invoke it** with `@craft` in OpenCode, `$craft` in Codex, or `/craft` in Claude Code. You can also ask your agent to “use the Craft skill.”

<details>
<summary>Choose specific agents or install manually</summary>

To target several agents in one command, keep only the names you use.

```sh
npx skills add mandeep511/craft --skill craft -a claude-code codex opencode cursor
```

Without Node.js, copy the entire [skills/craft](skills/craft) folder, including its references, into one supported location. For example, use `.agents/skills/craft/` in a Codex or OpenCode project, or `.claude/skills/craft/` in a Claude Code project. Open a fresh session if the skill picker is stale.

[OpenCode](https://opencode.ai/docs/skills/) · [Codex](https://learn.chatgpt.com/docs/build-skills) · [Claude Code](https://code.claude.com/docs/en/skills)

</details>

## Try a prompt

> Use Craft. Make our shared whiteboard feel like sketching around a table with friends. The Wi-Fi sometimes drops.

A good agent might suggest **local rendering** to keep ink under your pen, **ephemeral presence** for pointing, and **durable stroke IDs** to recover edits. The important design decision is what to forget. Nobody wants yesterday’s pointing gesture replayed across a drawing.

**How would you know it worked?** Disconnect halfway through a line. Keep drawing while a friend undoes a stroke. Reconnect. Both boards should agree, the line should appear once, and the old pointer should be gone.

| What you need | What to ask |
| --- | --- |
| Build from scratch | “Build a photo viewer that feels instant, even with huge images.” |
| Improve an existing project | “Our editor feels clumsy. Watch what happens between making an adjustment and comparing it with the original. Fix it.” |
| Explore expert techniques | “What would a specialist notice about this scene? Give me 10–20 techniques across disciplines, from basic to advanced. Plan only.” |
| Rewrite a vague prompt | “Turn ‘make search smarter’ into a technical prompt another agent can implement. Return only the prompt.” |
| Review design decisions | “Which choices did you make that I left open? Show me the alternatives and tradeoffs.” |

## How it works

Craft asks a question that changes the scope of discovery without expanding the assignment.

> **If the most obvious part were perfect, what would still feel wrong?**

1. **Discover the vocabulary.** Identify the disciplines involved, research professional methods and connect them to specific weaknesses.
2. **Choose with taste.** Compare alternatives, preserve what gives the work character and decide where another detail would get in the way.
3. **Test the experience.** Exercise the real controls, inspect what someone sees or hears, and check how the pieces behave together.
4. **Iterate before handing off.** Find the next weak spot, fix it and repeat the same check. Explain important choices the prompt left open.

Use it as a **prompt enhancer** when you want a brief, or let the agent take the same process through implementation. For a narrow edit, just ask for the edit.

Craft uses the tools and permissions your agent already has. Web research, screenshots and runtime tests depend on that environment. The agent should say what it couldn’t verify.

---

[Skill instructions](skills/craft/SKILL.md) · [Discovery](skills/craft/references/discovery.md) · [Design judgment](skills/craft/references/judgment.md) · [Field checks](skills/craft/references/field-checks.md) · [Report an issue](https://github.com/mandeep511/craft/issues)

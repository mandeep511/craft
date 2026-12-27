# Craft

An agent skill for the part of a brief you left open.

Ask for the experience you want. Craft helps the agent find the professional techniques behind it, choose a direction that fits, and show you the decisions worth reviewing.

## Try it

> Make my library kiosk effortless for first-time visitors. @craft

A useful response might focus on the moment someone scans a second book. Give each scan immediate feedback, keep the running list visible, and allow a mistaken scan to be undone. Test whether a first-time visitor can borrow two books without asking for help.

The decision worth surfacing is whether to ask for confirmation after every scan. A reversible action keeps the line moving. A costly or irreversible action would call for a different choice.

## Install

Clone the repository and copy **only** the [skills/craft](skills/craft) directory into one of the locations below. Keep both reference files beside the skill in their original subdirectory. Choose one location to avoid duplicate definitions.

| Scope | Destination |
| --- | --- |
| OpenCode, all projects | `~/.config/opencode/skills/craft/` |
| OpenCode, one project | `.opencode/skills/craft/` |
| OpenCode and Codex, all projects | `~/.agents/skills/craft/` |
| OpenCode and Codex, one project | `.agents/skills/craft/` |

### OpenCode on macOS or Linux

~~~sh
git clone https://github.com/mandeep511/craft.git
mkdir -p ~/.config/opencode/skills
test ! -e ~/.config/opencode/skills/craft && cp -R craft/skills/craft ~/.config/opencode/skills/
~~~

### OpenCode on Windows

~~~powershell
git clone https://github.com/mandeep511/craft.git
$dest = Join-Path $HOME '.config/opencode/skills'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
if (Test-Path "$dest/craft") { throw 'Review your existing Craft installation first.' }
Copy-Item -Recurse -LiteralPath ./craft/skills/craft -Destination $dest
~~~

In OpenCode, type `@craft` in a fresh prompt and select the skill. In Codex, use `$craft` if you installed in the shared location. Automatic selection depends on the host. See [OpenCode skills](https://opencode.ai/docs/skills/) and [Codex skills](https://learn.chatgpt.com/docs/build-skills).

To update a copied installation, pull the repository, review the changes and replace your installed copy. Keep local edits separate.

## What the agent does

1. **Find the moment that matters.** Inspect the existing work or define a representative first experience. Preserve the parts that already work.
2. **Discover methods.** Identify the vocabulary, cues and techniques a practitioner would use. Research consequential uncertainties with primary sources when tools and access permit.
3. **Exercise taste.** Compare genuinely different approaches. Choose the right emphasis, level of detail and character for the audience. A loud brief can deserve a loud result.
4. **Build and check.** Name the chosen methods briefly before significant edits. Compare the result with the starting point and test a case that could regress.
5. **Return the decisions.** Explain significant choices the brief left open, alternatives and tradeoffs. Copy-only and exact-format requests stay clean.

The skill consists of Markdown. It adds no dependencies, services, network access or permissions. Your agent supplies its own tools.

## More prompts

- **Upgrade** — “Our import process overwrites manual corrections. Improve it without adding infrastructure. @craft”
- **Plan only** — “How would a specialist make a small community archive usable in thirty years? Give me a roadmap from basic to advanced. @craft”
- **Prompt only** — “Turn ‘make our ticket site feel like our venue’ into a technical brief. Keep our colors and return only the prompt. @craft”

## Maintain the skill

The [core](skills/craft/SKILL.md) contains the everyday workflow. [Discovery](skills/craft/references/discovery.md) and [judgment](skills/craft/references/judgment.md) are loaded when relevant.

For changes, compare the same request with and without the revision. Include a task outside the motivating domain, a near miss that needs no extra process, and a strict output format. Look for better decisions in the result. Keep examples out of the runtime when a general principle will do.

Report a problem with a minimal, non-sensitive prompt, the host and version, the expected outcome and what happened. Never include credentials or private project data.

# Prompt Engineer (Claude Skill)

A Claude skill that turns a rough, short, or messy idea into a **Master Prompt** built for the AI tool you are actually going to use.

The same prompt does not work equally well everywhere. Claude responds best to XML-tagged structure, GPT to Markdown sections, Midjourney to parameters. This skill makes Claude pick the right architecture for the target tool and, when needed, look up that tool's current parameters on the web first.

## What it does

- **Target tool analysis:** Checks the named model's latest version, parameters, and prompting standards with a web search when needed.
- **Clarification:** If the idea has critical gaps, asks at most 2-3 targeted questions. Say "don't ask, just produce it" and it proceeds on reasonable assumptions.
- **Model-specific architecture:**

  | Target | Approach |
  |---|---|
  | Claude (Sonnet, Opus, Claude Code) | XML tags, clear instructions that explain the reasoning behind each rule |
  | GPT family | Markdown sections; for reasoning models only the goal, constraints, and acceptance criteria |
  | Gemini | CO-STAR or RISEN framework |
  | Image, video, 3D (Midjourney, Flux, Sora, Veo, Kling, Meshy) | Subject + environment + style + lighting + camera + technical parameters |
  | Coding agents (Cursor, Claude Code) | Technical spec with architecture, file structure, and an implementation plan |

- **First prompt vs. follow-up prompts:** The first prompt carries role, context, task, constraints, examples, and output format. Follow-up prompts in the same conversation never repeat those; they contain only the new step (the delta).
- **Ready-to-use output:** Every prompt comes in a copyable code block, followed by a short note on which `[VARIABLES]` to fill in.

## Installation

**Claude Code plugin (one command)**

```text
/plugin install prompt-engineer --marketplace SIEM-06/prompt-engineer-skill
```

Or add the marketplace once and install from it: `/plugin marketplace add SIEM-06/prompt-engineer-skill`, then `/plugin install prompt-engineer@prompt-engineer-skill`. All of my skills are also listed in one marketplace: `/plugin marketplace add SIEM-06/claude-profession-skills`.

**Claude Code (manual copy)**

```bash
git clone https://github.com/SIEM-06/prompt-engineer-skill.git ~/.claude/skills/prompt-engineer
```

**Claude app (claude.ai / desktop)**

1. Put `SKILL.md` in a folder named `prompt-engineer` and zip the folder.
2. Upload the zip in the Skills section of Settings.

## Usage

The skill activates on its own when you ask for a prompt to be written or improved. Example requests:

- "Write a Midjourney prompt for a foggy Istanbul morning."
- "This prompt gives bad results. Can you fix it for Claude?"
- "I'm going to build a todo app in Cursor. Prepare the first prompt and two follow-up prompts."

## Files

- `SKILL.md`: The full skill (trigger description, workflow, gotchas).
- `tr/SKILL.md`: The original Turkish version of the skill.

## License

[MIT](LICENSE)

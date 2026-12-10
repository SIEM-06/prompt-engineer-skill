---
name: prompt-engineer
description: Use when the user provides a weak, incomplete, or hard-to-understand prompt, or asks for the best possible Master Prompt for any AI tool (Claude, GPT, Gemini, Midjourney, Flux, Sora, Meshy 3D, AI coding agents, etc.). Runs a web search when needed to check the target tool's latest parameters and prompting standards.
---
# Prompt Engineer

An advanced prompt engineering capability that turns the user's raw, short, or tangled ideas into "Master Prompt" structures that fit the target AI tool's architecture, the way it interprets input, and its latest standards, with zero hallucination as the goal.

## When to Use

- The user wants a professional prompt written for any AI tool (LLM, image, video, 3D modeling, or coding agent).
- The user wants to optimize a prompt that is hard to understand, ambiguous, or producing poor results.
- A multi-turn workflow needs an opening prompt and follow-up prompts (chained prompts).
- A prompt template is needed for a specific AI model or a newly released tool, which requires researching its parameters.

## Steps and Workflow

### 1. Target Tool Analysis and Web Search (Research Phase)
If the user names a specific AI tool, or the most current techniques are needed, run a web search first:
- Look up the latest version of the target model (for example Claude 4.x, GPT-5, Midjourney v7, Flux 1.1, Sora, Runway, Kling, Meshy Pro, Cursor/Claude Code) and its specific parameters, supported tag structures, and syntax rules.
- Find the specific tips in the tool's best practices documentation (e.g. negative prompt support, aspect ratio codes, XML or JSON schema rules).

### 2. Gap Detection and Clarification
If the user's raw idea has critical gaps, ask at most 2-3 targeted questions before producing the prompt:
- **Target Tool/Model:** Which AI tool will this prompt be used in? (If not stated, ask, or pick the most suitable model as a default.)
- **Scope and Context:** Who is the audience, how technical should it be, and what format is the input data in?
- **Expected Output:** A one-shot result, or step-by-step chained (follow-up) prompts?

*(Note: If the user says "don't ask, just produce it", or the context is already clear, skip this step and build the Master Prompt directly using the most reasonable assumptions.)*

### 3. Model-Specific Architecture
Apply the architecture below that best fits the target tool:

- **Claude family (Claude Sonnet / Opus / Claude Code):**
  - Always use **XML tags** (`<context>`, `<instructions>`, `<constraints>`, `<example>`, `<output_format>`) to separate data from rules.
  - Instead of aggressive commands ("NEVER DO THIS!"), write clear, reasoned instructions that explain *why* a rule matters.
- **GPT family (GPT-4o / GPT-5 / o-series):**
  - Use Markdown headings (`### Role`, `### Task`) and clear sectioning.
  - If the target is a reasoning model, do not dictate how to think step by step; define only the final goal, the constraints, and the acceptance criteria.
- **Gemini family:**
  - Use hierarchical Markdown, clear bullet points, and for multi-step tasks the **CO-STAR** (Context, Objective, Style, Tone, Audience, Response) or **RISEN** (Role, Instructions, Steps, End goal, Narrowing) framework.
- **Image, video, and 3D tools (Midjourney, Flux, Sora, Veo, Kling, Meshy):**
  - Fit the prompt to this format: `[Main Subject and Details] + [Environment/Background] + [Style/Architecture/Art Direction] + [Lighting and Color Palette] + [Camera Angle/Lens/Motion or Topology/PBR Detail] + [Technical Parameters (--ar, --v, --stylize, etc.)]`.
  - These tools respond far more precisely to English terms, so write the Master Prompt in **English**. If the user is working in another language, add a short technical explanation in that language below it.
- **Software and agent systems (Cursor, Claude Code, multi-agent):**
  - Use a technical specification format that covers architectural choices (modularity, dependency boundaries), the expected file structure, error handling (edge case) standards, and a step-by-step implementation plan (Plan-and-Solve).

### 4. Building the Master Prompt (First Prompt vs. Follow-Up Prompts)

#### A. First Prompt (Main Opening Prompt)
The first Master Prompt that opens the conversation always contains this full structure:
1. **[Role and Identity]:** The level of expertise and the perspective the AI should take on.
2. **[Context]:** Background information, the purpose of the project, and the current state.
3. **[Task and Steps]:** The work to be done, as an algorithmic, action-oriented sequence.
4. **[Rules and Constraints]:** What to avoid, the boundaries, and positive guidance.
5. **[Examples (Few-Shot, if needed)]:** 1-2 short input-output examples so the AI understands edge cases and tone.
6. **[Output Format]:** The exact schema of the result (JSON schema, table columns, code architecture).

#### B. Follow-Up Prompts (Chained Prompts): STRICT RULE
The first prompt has already placed the role, general context, rules, and main task definition in the AI's memory (context window). For that reason, **follow-up prompts (2nd, 3rd, and later steps) used in the same conversation must NEVER restate the Role, General Context, or General Task Definition.**
- **Focus only on the delta:** A follow-up prompt contains only a reference to the previous output, the specific action or change for the new step, or the new input data.
- **Avoid wasted tokens and context pollution:** Remove headings such as `[Role]`, `[Task Definition]`, and `[General Rules]` from follow-up prompts entirely; write the new command or revision directly, clearly and sharply.

## Gotchas

- **Avoid repeating context:** When the user says "now write another prompt to add this" for use later in a conversation, or asks for a multi-step prompt set, do not write the 2nd and later prompts as Master Prompts that start from scratch. Write them as lean, goal-directed **Follow-Up Prompts (Delta Prompts)** that continue the existing session.
- **The Lost in the Middle trap:** In very long first prompts, do not bury the most critical rules and the output format in the middle of the text; always place them at the **very beginning** or the **very end** of the prompt.
- **Easy copy and paste:** Wrap every prompt you give the user in a Markdown code block (` ```text ` or ` ```xml `) that can be copied in one click.
- **Short usage guide:** Right below the prompt block, summarize in 2-3 bullets which variables in the prompt (the places marked with `[SQUARE_BRACKETS]`) the user should replace with their own data.

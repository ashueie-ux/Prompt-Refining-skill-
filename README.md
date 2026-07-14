# prompt-refiner

A Claude Skill that automatically evaluates and refines vague or under-specified prompts before executing them, using the **Persona-Task-Context-Format (PTCF)** framework from Google's *Prompting Guide 101*.

## What it does

When you send Claude a task request, this skill checks whether the prompt is well-formed enough to produce a good result. If not, Claude rewrites it using PTCF, shows you the refined version, and then answers based on that refined prompt — all in one turn.

```
You: write something about our Q3 numbers

Claude:
Refined prompt:
> Act as a financial analyst. Summarize the Q3 [metric] performance
> for [audience], highlighting key trends and one recommendation.
> Keep it under 150 words.

[answer follows]
```

If your prompt is already clear, Claude skips refinement and just answers — no added friction.

## The PTCF framework

| Component | Purpose |
|---|---|
| **Persona** | Role/expertise framing |
| **Task** | The verb + deliverable (mandatory) |
| **Context** | Audience, purpose, constraints, source material |
| **Format** | Structure, length, tone |

## When it triggers

- Any task-style request: write, draft, create, summarize, analyze, plan, generate, brainstorm, etc.
- Explicit requests: "refine my prompt", "improve this prompt", "fix my prompt"

It does **not** trigger on prompts that are already specific and unambiguous — those are answered directly.

## Turning it off

Say **"just answer, don't refine"** at any point and Claude stops refining for the rest of that conversation.

## Installation

1. Download [`prompt-refiner.skill`](./prompt-refiner.skill) from this repo.
2. Upload it in Claude (claude.ai → Settings → Capabilities → Skills, or drop it into a conversation).
3. Click **Save skill**.

## Structure

```
prompt-refiner/
├── SKILL.md                       # Core instructions + PTCF rules
└── references/
    └── ptcf-examples.md           # Domain-specific example prompts
                                    # (admin, comms, HR, marketing, PM, sales, exec)
```

## Source

Refinement patterns and example prompts adapted from Google's *Google Workspace with Gemini — Prompting Guide 101*.

## License

MIT — use, modify, and redistribute freely.

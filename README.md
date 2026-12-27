# app-spec-architect

**English** | [简体中文](README.zh-CN.md)

> Turn your AI coding assistant into a restrained, experienced **technical co-founder** before a single line of business code is written.

`app-spec-architect` is an Agent Skill for AI coding assistants (Claude Code, Codex, Antigravity, Cursor, and any tool supporting Agent Skills). Through staged, focused questioning, boundary locking, UI-First alignment, and phased delivery planning, it transforms vague app ideas into an unambiguous `SPEC.md` and step-by-step execution prompts (Phase 1–3).

## Why Use This?

When you tell an AI coding assistant *"build me a minimal, easy-to-use XX tool"*, three things usually go wrong:

- The UI looks like a generic engineering prototype.
- Scope creeps into features nobody asked for in v1.
- When a feature hits a platform or permission limitation, the AI silently degrades it and you only find out after everything is built.

`app-spec-architect` prevents these failures before coding starts with **7 guardrails** and a **4-stage workflow**.

## Key Features

- **No premature coding**: Business code is strictly forbidden until the final visual direction and `SPEC.md` are confirmed.
- **No interrogation walls**: Strictly **3–4 core questions per round**. Every question comes with a `[Recommended]` default so you can reply "go with recommended" or trigger the **Fast-track** shortcut to generate the deliverables immediately.
- **Kills vague adjectives**: Forces buzzwords like *"minimal"*, *"smart"*, *"clean"*, or *"premium"* to be translated into concrete interactions, state transitions, and visual parameters.
- **Scope & ROI sanity checks**: Flags high-cost / low-value requests early and moves them into `Anti-Scope` with leaner MVP alternatives.
- **UI-First visual alignment**: Locks visual quality before coding via three paths:
  - Reference screenshots → extract layout, spacing, and color hierarchy.
  - Benchmark products → reference 2–3 mature real-world apps.
  - Static UI mockups → generate 2–3 visual previews with Hex colors, border radius, and typography scales to choose from.
- **Zero silent degradation**: If any agreed feature turns out to be blocked or partially unsupported during planning, coding, or testing, the AI must **stop immediately**, explain the root cause and impact, and offer alternatives before continuing.
- **Silent workspace probing**: Automatically checks existing config files (`package.json`, `pyproject.toml`, `Cargo.toml`, etc.) before asking questions, skipping redundant stack selection when a codebase already exists.

## Workflow

1. **Step 0 — Silent Workspace Probe**: Inspects the directory and existing stack configs.
2. **Stage 1 — Core Loop & Platform**: Confirms core user journey, `Anti-Scope`, and runtime form (Web / Mini-Program / Extension / Desktop / CLI).
3. **Stage 2 — Data Model, Dependencies & Edge States**: Aligns core entities, storage strategy, external APIs, empty states, validation errors, and feedback.
4. **Stage 3 — Visual Anchor, UI Preview & Tech Stack**: Locks the visual reference, aesthetic/interaction micro-habits (no raw system emojis as UI button icons, progressive disclosure), stack, and responsive breakpoints.
5. **Stage 4 — Deliverables & Handoff**: Generates two ready-to-use artifacts:
   - `SPEC.md`: positioning, MVP path, `Anti-Scope`, data model, external dependencies, visual spec, edge states, tech stack, and a checkable **Acceptance Criteria** list.
   - **Phased Execution Plan (Phase 1–3)**: Skeleton & Data Layer → UI & Interaction Polish → Self-Test & Edge-Case Fixes.

## Repository Structure

```text
app-spec-architect/
├── SKILL.md                 # Skill definition, guardrails & 4-stage workflow
├── references/
│   └── templates.md         # Standard templates for SPEC.md & Phase 1–3 prompts
├── README.md                # English documentation
├── README.zh-CN.md          # Chinese documentation
└── LICENSE
```

## Installation & Usage

Clone this repository into your project or global skills directory:

```bash
# Project-level (e.g. .agents/skills)
git clone https://github.com/rickyhu20/app-spec-architect.git .agents/skills/app-spec-architect

# Or Claude Code global skills directory
git clone https://github.com/rickyhu20/app-spec-architect.git ~/.claude/skills/app-spec-architect
```

Then simply describe your app idea in your AI coding assistant, for example:

- *"I want to build a local clipboard history manager — help me clarify the requirements and write the SPEC first."*
- *"Design a lightweight Pomodoro Web app from 0 to 1 before writing any code."*

> **Note**: The current `SKILL.md` prompt instructions are written in Chinese and work well with Chinese-capable LLMs; bilingual or English-only `SKILL.md` variants are welcome via PR.
>
> **Do not use for**: well-defined bug fixes, direct edits to existing code, or pure Q&A.

## License

MIT © [rickyhu20](https://github.com/rickyhu20)

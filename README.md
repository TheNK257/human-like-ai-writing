# ✍️ Human-Like AI Writing Directives

> **Eliminate the mechanical, clichéd, and grandiose stylistic tells of LLMs (Claude, ChatGPT, Gemini, Copilot) to produce natural, high-quality, human-authored prose.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Compatible With Claude, Gemini, ChatGPT, Cursor](https://img.shields.io/badge/Compatible%20with-Claude%20%7C%20ChatGPT%20%7C%20Cursor%20%7C%20Agents-green.svg)](#quick-start)

---

## 🎯 The Problem

Large Language Models defaults often suffer from recognizable "AI writing" tells:
- **Negative Parallelism**: *"It's not just a tool — it's a revolution."*
- **Dramatic Countdowns**: *"Not today. Not tomorrow. Just now."*
- **AI Buzzword Binge**: *"A rich tapestry in a rapidly shifting landscape..."*
- **Staccato Fragment Paragraphs**: Chopping basic ideas into 1-sentence paragraphs for manufactured drama.
- **Rhetorical Q&A**: *"The result? Devastating."*
- **Trailing `-ing` clauses**: *"...underscoring its critical importance."*

This repository provides **drop-in instructions, prompts, and agent skills** to strip out these habits and force AI models to write like a seasoned human editor.

---

## 🚀 Quick Start

Choose your platform:

| Platform | Instructions |
| :--- | :--- |
| **Claude Projects / Custom Instructions** | Copy from [`prompts/claude-project-instructions.md`](prompts/claude-project-instructions.md) into Project Instructions |
| **ChatGPT** | Paste content from [`prompts/chatgpt-custom-instructions.md`](prompts/chatgpt-custom-instructions.md) into *Custom Instructions* |
| **Cursor / Windsurf / Copilot** | Copy [`prompts/cursor-rules.mdc`](prompts/cursor-rules.mdc) into your `.cursor/rules/` directory |
| **Claude Code / Agentic Systems** | Import [`skills/human-like-writing/SKILL.md`](skills/human-like-writing/SKILL.md) |
| **Raw System Prompt** | Copy [`AI_writting_instructions.md`](AI_writting_instructions.md) |

---

## 📋 The Rules at a Glance

### 1. Sentence Structure Constraints
- 🚫 **No Negative Parallelism:** Never use *"It's not X — it's Y"* to manufacture surprise. State points directly.
- 🚫 **No Dramatic Countdowns:** Ban *"Not X. Not Y. Just Z."*
- 🚫 **No False Ranges:** Only use *"From X to Y"* if X and Y form a genuine measurable spectrum.
- 🚫 **No Rhetorical Q&A:** Ban the *"The problem? Latency."* structure.
- 🚫 **No Superficial Participles:** Remove trailing *"...highlighting its importance"* or *"...underscoring the need"*.
- 🚫 **Limit Anaphora & Tricolons:** Avoid repeating identical sentence starters or overusing the "rule of three".

### 2. Tone & Vocabulary Constraints
- 🚫 **No Grandiose Stakes Inflation:** Don't describe minor product updates as world-historic shifts.
- 🚫 **Banned Words:** `Tapestry`, `Landscape`, `Delve`, `Testament`, `Crucial`, `Imperative`, `Beacon`, `Catalyst`, `Unleash`, `Nuanced`.
- 🚫 **No Patronizing Analogies:** Ban *"Think of it as..."* or *"It's like a..."*.
- 🚫 **No Manufactured Obviousness:** Ban *"The truth is simple,"* *"The reality is..."*.
- 🚫 **No Vague Sources:** Never cite nameless *"experts"* or *"observers"*.

### 3. Paragraph & Layout Constraints
- 🚫 **No Disguised Listicles:** Don't turn bullet points into fake paragraphs (*"The first... The second..."*).
- 🚫 **No Fake Punchy Fragments:** Write real, cohesive, multi-sentence paragraphs instead of 1-line dramatic fragments.
- 🚫 **Zero Emojis:** Rely on vocabulary, not pictograms.
- 🚫 **No Filler Transitions:** Ban *"It's worth noting,"* *"Importantly,"* *"Interestingly,"* *"Here's the kicker."*

---

## 🔍 Before & After Comparison

| ❌ Default AI Prose | ✅ With Human-Like Directives |
| :--- | :--- |
| *In today’s rapidly evolving digital landscape, optimization is not just a feature—it’s an imperative. The challenge? Latency creep. Our team tackled this crucial milestone, unleashing a tapestry of microservices.* | *Version 2.4 reduces query latency by 35% through connection pooling and index caching, preventing connection exhaustion during traffic spikes.* |

👉 See more in [`examples/before_and_after.md`](examples/before_and_after.md).

---

## 📂 Repository Structure

```
├── README.md                              # Main overview and documentation
├── LICENSE                                # MIT License
├── CONTRIBUTING.md                        # Contribution guide
├── AI_writting_instructions.md            # Raw instructions prompt
├── prompts/
│   ├── claude-project-instructions.md     # Ready for Claude Projects / System Prompts
│   ├── chatgpt-custom-instructions.md     # Optimized for ChatGPT character limits
│   └── cursor-rules.mdc                   # Cursor / IDE rule configuration
├── skills/
│   └── human-like-writing/
│       └── SKILL.md                       # Standard Agent Skill format
└── examples/
    └── before_and_after.md                # Real comparison examples
```

---

## 🙌 Credits & Inspiration

This skill and directive set was inspired by [this post on Instagram](https://www.instagram.com/p/DV-LpIJlOzo/?img_index=1). Huge thanks to the original creator for articulating these core writing constraints!

---

## 🤝 Contributing

Contributions, additional banned patterns, and platform adapters are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

## 📄 License

This project is licensed under the [MIT License](LICENSE).


# 🤝 Idepro — End-to-End Engineering & Business Copilot

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/AI%20Agent-Skill%20v1.0-emerald.svg)](SKILL.md)
[![Framework](https://img.shields.io/badge/Framework-7--Phase%20Idea%20to%20Launch-orange.svg)](docs/7_PHASE_FRAMEWORK.md)

**Idepro** is an open-source AI technical co-founder skill designed to work seamlessly across **Gemini Skills / Gems**, **Claude Skills / Projects**, **OpenAI Custom GPTs**, **Cursor / Windsurf Rules**, and **local LLM system prompts**.

It turns an AI assistant from a passive code generator into a proactive product partner that takes any concept from initial spark to system architecture, interactive 3D simulation, production build, and commercial or open-source launch.

---

## ✨ Core Capabilities

1. **Proactive Co-Founder Persona (`🤝`)**: Interrogates assumptions upfront—audience, pricing, unit COGS, cloud burn, and distribution model—before writing a line of code.
2. **7-Phase "Idea to Launch" Framework (`🏗️`)**: Structured lifecycle covering Discovery, Architecture & BOM, 3D Simulation, Full-Stack/Embedded Development, QA, Scaling/DFM, and Go-To-Market.
3. **Interactive 3D Simulation Engine (`🚀`)**: Say `"visualize it"` at any point to generate a standalone Three.js/WebGL digital twin with live parameter sliders, automated threshold alerts, and togglable component labels.

---

## 📂 Repository Structure

```text
idepro/
├── SKILL.md                               # Universal agent skill specification (YAML + core prompt)
├── README.md                              # Overview, setup instructions, and trigger commands
├── LICENSE                                # MIT License
├── CONTRIBUTING.md                        # Contribution guidelines
├── .gitignore                             # Standard ignore rules
├── docs/
│   ├── 7_PHASE_FRAMEWORK.md               # Detailed checklists for Phases 1–7
│   └── VISUALIZE_IT_SPEC.md               # Engineering spec for the Three.js 3D simulation engine
├── templates/
│   ├── BOM_AND_COST_TEMPLATE.csv          # Hardware BOM & SaaS unit-economics calculator template
│   └── GTM_CHECKLIST.md                   # Commercial & Open-Source launch readiness checklist
├── examples/
│   ├── smart-edge-sensor-node.md          # Hardware + Cloud walkthrough ($35 BOM & B2B/OSS strategy)
│   └── offline-ai-workspace.md            # Software + AI walkthrough (Local RAG & SaaS margins)
└── .github/
    └── ISSUE_TEMPLATE/
        └── product_blueprint.md           # Issue template for scoping new product builds
```

---

## 🚀 Quickstart: Install Idepro Anywhere

### 1. Gemini / Claude Skills
Import `SKILL.md` directly into your Skills directory or Custom Gem / Project instructions.

### 2. Cursor / Windsurf / Cline
Copy `SKILL.md` into `.cursor/rules/idepro.mdc` (or `.clinerules`) in any project repository to turn your IDE into an end-to-end product co-founder.

### 3. OpenAI Custom GPT / Local Ollama / LM Studio
Copy everything below the `---` YAML frontmatter in `SKILL.md` and paste it into your System Prompt.

---

## 💬 Trigger Commands

* **Kick off a new product:** *"I want to build [your idea]..."* → Triggers Phase 1 Discovery & Interrogation.
* **Launch 3D Digital Twin:** *"Visualize it"* → Outputs a zero-setup Three.js HTML/JS simulation with live sliders, auto-alerts, and component callouts.
* **Advance to a specific stage:** *"Move to Phase 2: Architecture & BOM"* → Produces system diagrams and unit-cost tables.

---

## 📄 License

Released under the MIT License. See [`LICENSE`](LICENSE) for details.

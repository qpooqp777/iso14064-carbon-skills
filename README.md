# ISO 14064-1 Carbon Verification Skills for OpenClaw

> **ISO 14064-1:2018 — Greenhouse Gases — Part 1: Specification with guidance at the organization level for quantification and reporting of greenhouse gas emissions and removals**

This repository contains two OpenClaw AI Agent skills that help you perform carbon inventory (GHG accounting) and verification/compliance management in accordance with **ISO 14064-1:2018** and **ISO 14064-3:2019** standards.

---

## 📦 Skills Overview

### 1. `iso-14064-1-carbon-expert` — Carbon Inventory Expert

**Purpose**: Guide users through the complete organizational GHG inventory lifecycle — from boundary setting to emission calculation, uncertainty assessment, data quality management, and report generation.

**Scope**: Covers all three emission scopes:
- **Scope 1**: Direct emissions (stationary combustion, mobile sources, process emissions, fugitive emissions)
- **Scope 2**: Indirect energy emissions (purchased electricity, steam, heat, cooling)
- **Scope 3**: Other indirect emissions (15 upstream/downstream categories per GHG Protocol)

**Bundled References**:
| File | Content |
|------|---------|
| `references/scope3_categories.md` | Scope 3 15-category breakdown, materiality screening, calculation methods |
| `references/gwp_values.md` | Global Warming Potential tables (IPCC AR5/AR6), common refrigerants, HFCs/PFCs |
| `references/emission_factors.md` | Taiwan & international emission factors, electricity EF by year, transport EF |

**Key Features**:
- Step-by-step inventory workflow
- Pre-built calculation templates
- Emission source identification checklists
- Uncertainty and sensitivity analysis framework
- ISO 14064-1 §7 compliant report structure

### 2. `verification-compliance-expert` — Verification & Compliance Expert

**Purpose**: Manage the entire verification process — from internal audits through third-party verification — ensuring GHG assertions meet international standard requirements.

**Scope**: Covers:
- Internal verification (13-item checklist)
- Third-party verification procedures (ISO 14064-3:2019)
- Assurance level selection (Reasonable vs Limited)
- Compliance gap analysis
- Verification statement generation

**Bundled References**:
| File | Content |
|------|---------|
| `references/iso_14064_3_guide.md` | Deep ISO 14064-3:2019 guide — risk assessment, sampling strategy, findings management |
| `references/compliance_checklist.md` | Full compliance checklist — 10 categories, 60+ MUST/SHOULD items |
| `references/verification_statement_template.md` | Third-party verification statement template with all 4 opinion types |

**Key Features**:
- Internal audit checklists with 13 verification items
- Third-party verification preparation checklist
- Assurance level assessment framework
- Non-conformity management workflow
- Verification statement generation

---

## 🚀 Installation

### Prerequisites
- [OpenClaw](https://github.com/openclaw/openclaw) installed and running
- Node.js v18+ (for the doc generation scripts)

### Install via SkillHub (recommended)

```bash
# Coming soon to SkillHub
# openclaw skill install iso-14064-1-carbon-expert
# openclaw skill install verification-compliance-expert
```

### Install from .skill package

Download the `.skill` files from this repo's root:

```bash
# Copy to the user skills directory
cp iso-14064-1-carbon-expert.skill ~/.qclaw/skills/
cp verification-compliance-expert.skill ~/.qclaw/skills/

# Or install via OpenClaw's skill system
openclaw skill install ./iso-14064-1-carbon-expert.skill
openclaw skill install ./verification-compliance-expert.skill
```

### Manual installation (from source)

```bash
cp -r iso-14064-1-carbon-expert ~/.qclaw/skills/
cp -r verification-compliance-expert ~/.qclaw/skills/
```

After installation, OpenClaw will automatically discover and load both skills on next interaction.

---

## 📖 Usage Examples

### Carbon Inventory ("碳盤查")

> "Run a greenhouse gas inventory for my factory"
> "Calculate Scope 1 emissions from our boilers"
> "What emission factors should I use for natural gas in Taiwan?"
> "Help me set up a baseline year"
> "Generate a GHG report in Word format"

### Verification ("驗證/查證")

> "Perform an internal audit on our GHG inventory"
> "Prepare us for third-party verification"
> "Generate a verification statement"
> "Check our compliance with ISO 14064-1 requirements"
> "What assurance level should we choose?"

---

## 🧠 Skill Architecture

Both skills follow the [OpenClaw Skill Creator](https://github.com/openclaw/openclaw) conventions:

```
skill-name/
├── SKILL.md          # Core workflow & instructions (auto-loaded when triggered)
└── references/       # Deep reference materials (loaded on demand)
    ├── *.md          # Detailed guides, tables, checklists
```

**Design principles**:
- **Progressive disclosure**: SKILL.md contains only essential workflows; details are in reference files loaded on demand
- **Token-efficient**: Reference files are only loaded when Claude determines they're needed
- **Self-contained**: No external dependencies — everything is in Markdown

---

## 📄 License

This project is shared for educational and professional use. Feel free to adapt and extend for your organization's carbon management needs.

---

## 🤝 Contributing

PRs and issues welcome! Areas for improvement:
- Region-specific emission factors (EU, US, APAC)
- Additional verification templates
- Automated calculation scripts
- Integration with carbon accounting platforms

---

**ISO 14064-1 · Carbon Inventory · GHG Verification · Compliance Management**  
*Energy audit · Carbon audit · Greenhouse gas accounting — three-in-one*

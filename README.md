# claude-investment-skills

> 3 investment skills for Claude Cowork that challenge investment theses rather than validate them.

Built to work alongside [Anthropic's Finance Agents](https://github.com/anthropics/financial-services). The Finance Agents build the materials. These skills challenge them.

---

## Overview

Most AI models have a positivity bias. Feed them a thesis and they will validate it. These skills are the adversarial layer built to counter that.

They work best with Claude Opus 4.8, which is more likely to surface uncertainties in its own outputs, less likely to make unsupported claims, and has substantially lower rates of deceptive behavior than its predecessor.

| Skill | What it does | Trigger |
|---|---|---|
| `investment-committee` | 5-seat IC with BUY / HOLD / PASS verdict | Ask for a full investment analysis |
| `bear-case-builder` | Strongest possible short case, no hedging | Ask to build the bear case |
| `base-rate-checker` | Growth assumptions vs historical reality | Ask whether projections are realistic |

---

## Skills

### Investment Committee

Simulates 5 distinct investor perspectives:

| Seat | Focus |
|---|---|
| Growth Analyst | Revenue acceleration, NRR, TAM, path to profitability |
| Value Skeptic | Entry multiple vs fundamentals and comps |
| Risk Officer | Key person risk, concentration, cash burn, dilution |
| Bear Analyst | Dedicated dissenting seat, builds the strongest short case |
| IC Chair | Aggregates all views, delivers BUY / HOLD / PASS + sizing matrix |

**Output:** bull case, bear case, risk pricing, central tension, verdict, sizing matrix, `[UNSOURCED]` items.

---

### Bear Case Builder

Builds the strongest possible short case against a thesis. Deliberately one-sided by design.

| Section | Content |
|---|---|
| Thesis under attack | Steelman of the bull case before attacking it |
| The five flaws | Argumentative flaws, leading with the one that kills the thesis |
| Unpriced risks | 3 risks the current valuation does not appear to price in |
| Permanent-loss scenario | Chain of events + early warning signal |
| Strongest argument out | One sentence |
| Refutability check | What would invalidate this bear case |

---

### Base Rate Checker

Replaces the inside view with the outside view.

| Section | Content |
|---|---|
| Assumptions extracted | Forward assumptions with projected value and time horizon |
| Reference class | Comparable set, justification, limitations |
| Assumption vs base rate | Projection / base rate / gap / verdict per assumption |
| Compounding problem | Joint probability when multiple assumptions are optimistic |
| What would have to be true | Top X% of reference class required |

---

## Installation

### Option A — Upload via Cowork (no terminal required)

1. Open **Claude Cowork**
2. Click **Customize** in the sidebar
3. Go to **Skills**, click **Create New Skill**
4. Click **Upload** and select the `SKILL.md` file for each skill
5. Repeat for all 3 skills

### Option B — Clone and copy via terminal

```bash
git clone https://github.com/bastiencanellas/claude-investment-skills.git
cp -r claude-investment-skills/investment-committee ~/.claude/skills/
cp -r claude-investment-skills/bear-case-builder ~/.claude/skills/
cp -r claude-investment-skills/base-rate-checker ~/.claude/skills/
```

### Verify

Open Cowork and type:

```
which skills do you have loaded?
```

---

## Personalization

Run this prompt once in Cowork to generate a version calibrated to your context. Save the output as your personal `SKILL.md`. You will never need to repeat it.

```
I want to create a personalized version of the Investment Committee 
skill based on my context.

My name: [your name]
My role: [e.g. growth equity analyst, VC associate, PE associate]
My investment focus: [e.g. Series B to pre-IPO, buyout, early stage]
My sector focus: [e.g. B2B SaaS, fintech, generalist]
My geography: [e.g. Europe, US, global]
My language preference: [English / French / both]

Based on this, generate a personalized SKILL.md file I can save 
as ~/.claude/skills/investment-committee/SKILL.md
```

Repeat for `bear-case-builder` and `base-rate-checker` if needed.

---

## Workflow with Finance Agents

```
Finance Agents  →  DCF, comps, football field, IC deck
      ↓
/ic [company]   →  Investment Committee verdict (BUY / HOLD / PASS)
      ↓
/bear           →  Bear Case — strongest short thesis
      ↓
/baserate       →  Base Rate Check — are the projections plausible?
      ↓
Final memo      →  with flagged [UNSOURCED] items
```

---

## Important

These skills are thinking aids, not investment advice. Every `[UNSOURCED]` item requires independent verification before use.

---

## About

I am Bastien Canellas. Over the past few months in the San Francisco Bay Area, I spent a lot of time testing AI tools in practice. I now share what I have personally tested and keep testing on LinkedIn to help people adopt these tools concretely.

[linkedin.com/in/bastiencanellas](https://www.linkedin.com/in/bastiencanellas)

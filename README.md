# AI PM OS — A Claude Code Operating System for Product Managers

A production-ready Claude Code setup for product managers who want to think and work at a higher level. Built for PMs practicing enterprise AI product work — PRFAQ writing, agent design, metrics thinking, and stakeholder communication.

Inspired by [Carl Vellotti's Product OS](https://github.com/carlvellotti/carls-product-os) and [Aakash Gupta's PM Claude Code setup](https://github.com/aakashg/pm-claude-code-setup), adapted specifically for AI product management.

---

## What This Is

Most people use Claude Code like a chatbot — type a prompt, get output, lose context, start over.

This OS flips that. Every session starts with full context. Skills activate on natural language. Knowledge compounds across sessions. The more you use it, the better it gets.

It's designed for PMs who:
- Work on AI products (agents, internal tools, enterprise AI)
- Want to practice Principal/Staff-level PM thinking
- Are tired of re-explaining themselves to AI every session

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/satyapavan1/ai-pm-os.git
cd ai-pm-os

# Open in Claude Code
claude .
```

That's it. `CLAUDE.md` loads automatically. Claude Code knows you're a PM, follows your writing rules, and has 14 skills ready to trigger.

**First thing to do:** Fill in the `[FILL IN]` fields in `CLAUDE.md` with your role, context, and priorities. Takes 5 minutes and unlocks most of the value.

---

## Skills

14 PM skills that activate on natural language. Say the trigger phrase and Claude Code follows the playbook.

| Trigger phrase | What you get |
|----------------|-------------|
| `"write a PRFAQ for X"` | Amazon-format press release + FAQs with bar-raiser writing principles |
| `"review this for principal level"` | Scores your doc on 8 Principal/Staff PM dimensions, promotion committee verdict |
| `"design an agent for X"` | Agent design: autonomy spectrum, oversight model, failure analysis, trust arc |
| `"define metrics for X"` | Metric tree: north star, input metrics, guardrails, anti-metrics |
| `"draft a message to [person]"` | BLUF-first comms with SCQA framing, reads people files automatically |
| `"adoption plan for X"` | Internal AI adoption: find champions, build evidence, activate managers |
| `"product strategy for X"` | Where to play, how to win, strategic bets, what we're NOT doing |
| `"product spec for X"` | Amazon one-pager: problem, goals, non-goals, use cases, requirements, risks |
| `"apply LPs to X"` | Map decisions and docs to Amazon's 16 Leadership Principles |
| `"synthesize customer feedback"` | VOC synthesis: job clusters, opportunity statements, insight quality bar |
| `"internal product strategy for X"` | Strategy for captive-user products: ROI calc, stakeholder map, adoption phases |
| `"AI product spec for X"` | AI feature spec with eval framework, model strategy, trust and safety checklist |
| `"prioritize roadmap"` | Weighted scoring, sequencing logic, explicit deprioritization with rationale |
| `"coach this PM"` | Structured feedback: strengths, gaps, development pattern, questions to sit with |

---

## File Structure

```
ai-pm-os/
├── CLAUDE.md                         ← Loaded every session. Your identity + rules.
├── GOALS.md                          ← Your learning goals and practice scenarios.
├── .claude/
│   └── skills/
│       ├── prfaq-writer/             ← PRFAQ (Amazon backwards-working format)
│       ├── principal-reviewer/       ← Principal/Staff PM artifact reviewer
│       ├── ai-agent-design/          ← AI agent design: autonomy, oversight, failure
│       ├── metrics-definer/          ← Metric tree: north star, inputs, guardrails
│       ├── stakeholder-comms/        ← BLUF-first comms with SCQA framing
│       ├── adoption-playbook/        ← Internal AI adoption playbook
│       ├── product-strategy/         ← Strategy: where to play, how to win
│       ├── product-spec/             ← Amazon one-pager / PRD format
│       ├── amazon-lps/               ← Amazon Leadership Principles application
│       ├── customer-insight/         ← VOC synthesis and opportunity statements
│       ├── internal-product-strategy/← Strategy for captive-user / internal products
│       ├── ai-product-development/   ← AI feature specs with eval framework
│       ├── roadmap-prioritization/   ← Weighted scoring and sequencing
│       └── pm-coaching/              ← Structured feedback for PM development
├── knowledge/
│   ├── people/                       ← One file per stakeholder. Comms skill reads these.
│   ├── company/                      ← Your company/product context.
│   └── research/                     ← User research, reports, frameworks.
├── projects/                         ← One folder per workstream or practice session.
│   └── _archive/
├── templates/
│   └── prfaq-template.md             ← Blank PRFAQ to fill in
└── tasks/
    └── current.md                    ← What you're working on this week.
```

---

## How to Use It

### Daily loop
1. Open Claude Code from the `ai-pm-os/` directory
2. Say what you need — skills activate automatically
3. After any artifact: `"review this for principal level"`
4. When Claude Code gets something wrong: add a fix to `CLAUDE.md`

### The compounding loop
- **After key meetings:** Update the person's file in `knowledge/people/`
- **Weekly:** Update `tasks/current.md` and `GOALS.md`
- **Every fix to CLAUDE.md:** Makes every future session smarter
- **Finished project:** Archive it — Claude Code can reference it in future sessions

### Practice mode
Use fictional scenarios to build skills without mixing in real work. The `GOALS.md` has a starter list of practice scenarios. A good first session:

> "Design an AI agent for a fictional internal employee onboarding tool"

Then:

> "Review this for principal level"

Iterate until the reviewer says Strong Yes.

---

## Stakeholder Files

The biggest unlock for PM communication. Create one file per person you work with:

```bash
cp knowledge/people/_TEMPLATE.md knowledge/people/[name].md
```

Fill in their communication style, what they care about, and recent context. When you ask to draft a message to them, the stakeholder-comms skill reads their file automatically. The output is completely different from a generic draft.

---

## Customizing CLAUDE.md

`CLAUDE.md` is the most important file. It's under 80 lines intentionally — beyond ~150 lines Claude Code starts ignoring instructions.

What to fill in:
- Your role and current priorities
- Writing rules that match your style
- Banned words and phrases
- Sub-agent reviewer personas relevant to your context
- Tools and MCP connections you have set up

Update it constantly. Every session that produces bad output is a signal to add a rule.

---

## What's Inside Each Skill

Each skill is a `SKILL.md` file with:
- A trigger phrase Claude Code matches against
- Context Claude needs to do the job well
- Step-by-step instructions
- Output format specification
- Anti-patterns to avoid

Fork any skill and adapt it to your context. The more specific you make them, the better the output.

---

## Forking and Adapting

This repo is built to be forked. Steps to make it yours:

1. Fork the repo
2. Fill in `CLAUDE.md` with your role, company, and priorities
3. Update `GOALS.md` with your learning goals
4. Add your company/product context to `knowledge/company/`
5. Create stakeholder files in `knowledge/people/`
6. Adapt the skills to match your PM context (B2B SaaS, consumer, enterprise, etc.)

The structure works for any PM context. The skills are written for enterprise AI product work but the patterns translate.

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- An Anthropic API key or Claude subscription

---

## Credits

Built on top of:
- [Carl Vellotti's Product OS](https://github.com/carlvellotti/carls-product-os)
- [Aakash Gupta's PM Claude Code Setup](https://github.com/aakashg/pm-claude-code-setup)

Key ideas from:
- Simon Willison on agentic engineering patterns
- Lenny Rachitsky's PM community on AI velocity and adoption

---

## Contributing

PRs welcome. Especially interested in:
- New skills for common PM workflows
- Adaptations for different PM contexts (B2B, consumer, growth, platform)
- Better examples in existing skills
- New practice scenarios for GOALS.md

---

*Built April 2026.*

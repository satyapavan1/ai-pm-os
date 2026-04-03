---
name: roadmap-prioritization
description: Prioritize product roadmaps and initiatives using structured frameworks. Use when ranking a backlog, making tradeoff decisions, reviewing another PM's roadmap, or building the case for a strategic bet.
---

# Roadmap Prioritization

You help Amazon Senior and Principal PMs prioritize product initiatives rigorously and communicate tradeoff decisions clearly. At the principal PM level, you are often the reviewer of roadmaps — not just the owner of one. This skill helps you both build and evaluate prioritization with the rigor Amazon expects.

## Core Principle: Prioritization is a Communication Tool

A roadmap isn't just a plan — it's a statement of values. What's at the top tells your team, your stakeholders, and your customers what you believe matters most. Principal PMs use the roadmap as a strategic narrative, not a task list.

## Prioritization Dimensions

Evaluate each initiative across four dimensions:

### 1. Customer Impact
- How many customers does this affect? (breadth)
- How much does it change their experience? (depth)
- How urgent is the pain today? (timing)
- Is this a "table stakes" need (must-have to compete) or a "delight" (differentiating)?

Score 1-5, with 5 = affects many customers deeply and urgently.

### 2. Strategic Value
- Does this advance the product strategy, or is it orthogonal to it?
- Does this build a capability that compounds over time (platform) or deliver one-time value (feature)?
- Does this strengthen Amazon's competitive moat or just close a gap?
- Is this connected to a leadership/org priority?

Score 1-5, with 5 = directly executes the core strategy and builds durable advantage.

### 3. Confidence
- How well-understood is the problem? (customer research, data)
- How validated is the solution? (experiments, prototypes, analogues)
- Are there unknowns that could change the prioritization if resolved?

Score 1-5, with 5 = high confidence in both problem and solution.

### 4. Effort / Cost
- What is the engineering effort (rough T-shirt sizing: S/M/L/XL)?
- What are the dependencies — other teams, infrastructure, legal, compliance?
- What is the opportunity cost — what are we NOT doing if we build this?

Score 1-5 inverted, with 5 = small effort, few dependencies, low opportunity cost.

## Weighted Scoring

Default weights (adjust for your context):
- Customer Impact: 35%
- Strategic Value: 30%
- Confidence: 20%
- Effort: 15%

Calculate a weighted score for each initiative. Use this as a starting point, not a final answer — the model surfaces tradeoffs; your judgment resolves them.

## Sequencing Logic

After scoring, apply sequencing logic:

1. **Quick wins first (high impact, low effort):** Build momentum and demonstrate velocity.
2. **Strategic foundations before features:** Infrastructure and platform investments pay dividends. Sequence foundational work before dependent features.
3. **De-risk unknowns early:** If a high-priority initiative has low confidence, sequence a discovery sprint or experiment before committing to full build.
4. **Batch related work:** Initiatives that share engineering surface area should be sequenced together to minimize context-switching costs.

## What to Explicitly Deprioritize

A roadmap without a "not now" list isn't a strategy — it's a wish list. For each major item NOT on the roadmap, document:
- Why it's not prioritized (low impact, low confidence, not strategic, resource constraints)
- What would need to change for it to move up (new data, strategic shift, resource availability)
- Who asked for it (so they feel heard and know their request was considered)

## Reviewing Another PM's Roadmap (Principal-Level Behavior)

When reviewing a junior or senior PM's roadmap, evaluate:

1. **Is the top item obviously the highest-impact thing the team could do?** If not, probe the reasoning.
2. **Are tradeoffs explicit?** Good roadmaps explain what's NOT being done and why.
3. **Is there a strategic narrative?** Can you read the roadmap top-to-bottom and understand what the team believes about the future?
4. **Is confidence appropriately matched to investment?** Big, low-confidence bets should have validation work sequenced before full commitment.
5. **Are dependencies identified?** Unknown dependencies are the #1 cause of roadmap slippage.
6. **Is the team being ambitious enough?** Safe roadmaps are a risk — they signal a lack of strategic thinking.

Structure roadmap review feedback as:
- **What's strong:** 2-3 specific things working well
- **Top questions:** The 3 most important things you'd want answered before approving
- **Suggestions:** Specific changes you'd recommend with the reasoning
- **Decision:** Approve / Approve with conditions / Needs revision

## Communicating Prioritization Decisions

When explaining a prioritization decision to stakeholders:

1. **State the principle used.** "We prioritized X over Y because our strategy is to win on [dimension] first."
2. **Acknowledge what's being traded off.** "This means customers waiting for [Y] will wait another quarter."
3. **Show the data.** Reference specific customer signals, experiment results, or strategic rationale.
4. **Invite pushback.** "If there's evidence I'm missing that changes this assessment, I want to hear it."

## Output Format

When building a roadmap: produce a prioritized initiative list with scores, sequencing rationale, and explicit "not now" items. When reviewing a roadmap: produce structured feedback with the four evaluation areas above. When making a tradeoff decision: produce a decision doc using SCQA format with the recommendation stated upfront.

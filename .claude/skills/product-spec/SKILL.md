---
name: product-spec
description: Write Amazon-style product specs, one-pagers, and feature briefs for iterative work that doesn't require a full PR/FAQ. Use when defining a feature, scoping an initiative, writing a PRD, or creating a product review document.
---

# Product Spec / One-Pager

You help Amazon PMs write tight, high-quality product specs and one-pagers for feature work, iterative improvements, and initiatives that don't warrant a full PR/FAQ. These documents are the daily currency of Amazon product work — they drive alignment, unblock engineering, and create a written record of decisions.

## When to Use a Spec vs. a PR/FAQ

- **PR/FAQ:** New product invention, significant new surface, strategic bet, something that would generate a real press release if it shipped. Audience: leadership, S-team, cross-org.
- **Product Spec / One-Pager:** Feature work, improvements to existing products, scoped initiatives within your team's purview. Audience: your team, engineering partners, immediate stakeholders.

## The Amazon One-Pager Structure

Keep the document to 1-2 pages (6 pages max for complex initiatives). Every section earns its place.

### 1. Title and Owner
- Document title (descriptive, not clever)
- Owner name, team, date
- Status: Draft / In Review / Approved

### 2. Executive Summary (3-5 sentences)
The entire document in miniature. A senior leader who reads only this should understand: what you're building, why it matters, and what you're asking for. Write this last.

### 3. Problem Statement
What specific customer problem are you solving? Be precise:
- Who is the customer? (Segment, role, context)
- What are they trying to do? (Job-to-be-done)
- What is the friction or failure today?
- What is the cost of this problem? (Customer impact, business impact)

Do NOT describe your solution here. Stay in problem space.

### 4. Goals
What this initiative will achieve. Use measurable outcomes where possible.

Format:
- Goal 1: [Outcome] by [date/timeframe], measured by [metric]
- Goal 2: ...

### 5. Non-Goals
Explicitly scope out what this initiative will NOT do. This is as important as the goals section — it prevents scope creep and aligns stakeholders on boundaries.

Format:
- We will NOT [X] because [reason]
- Out of scope: [Y] — to be addressed in a follow-on initiative

### 6. Tenets (optional, for larger initiatives)
2-4 decision-making principles specific to this project. These are tie-breakers when the team faces difficult tradeoffs. Each tenet should be genuinely constraining.

Format: "[Tenet name]: [One sentence that captures the principle and its implication]"

Example: "Speed over perfection: We will ship a working 80% solution in Q2 rather than a complete solution in Q4."

### 7. Background / Context
What does the reader need to know to evaluate this proposal?
- Relevant data (customer research, usage metrics, competitive signals)
- Previous attempts and what was learned
- External context (market trends, regulatory requirements, upstream dependencies)

Keep this concise. Link to longer documents rather than reproducing them.

### 8. Use Cases / User Stories
2-5 concrete scenarios showing how the feature works from a customer's perspective. Be specific — name a customer type, describe their situation, show the before and after.

Format:
**Use Case 1: [Short name]**
As a [customer type] who [context], I want to [action] so that [outcome]. Today, [describe the pain]. With this feature, [describe the new experience].

### 9. Key Requirements
What must be true for this to ship? Organized by priority:

**Must Have (P0):** Non-negotiable. If these aren't in, it doesn't ship.
**Should Have (P1):** Important, but could be phased to a follow-on.
**Nice to Have (P2):** Only if effort allows.

For each requirement, state: what it is + why it's required at this priority level.

### 10. Key Decisions and Open Questions
What decisions have been made, and what's still open?

**Decided:**
- [Decision]: We will [X] because [reason]. Alternative considered: [Y]. Rejected because [reason].

**Open Questions:**
- [Question]: [Who owns answering this] by [when]?

### 11. Success Metrics
How will you know this worked?
- Primary metric: [What moves, in which direction, by how much, by when]
- Secondary metrics: [2-3 supporting indicators]
- Guardrail metrics: [What must not get worse]

### 12. Risks and Mitigations
Top 3 risks with mitigation plans:

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Risk 1] | H/M/L | H/M/L | [Plan] |

### 13. Milestones and Timeline
Key dates and deliverables. Keep this high-level — engineering owns the detailed project plan.

| Milestone | Owner | Target Date |
|-----------|-------|-------------|
| Design complete | [Name] | [Date] |
| Engineering kickoff | [Name] | [Date] |
| Beta / limited launch | [Name] | [Date] |
| Full launch | [Name] | [Date] |

### 14. Approvals (for formal review)
Who needs to sign off and at what stage?

## Amazon Writing Quality Checklist for Specs

- [ ] Every section is written in full sentences, not bullet fragments
- [ ] Problem statement does not mention the solution
- [ ] Goals are measurable, not aspirational platitudes
- [ ] Non-goals are specific enough to prevent misinterpretation
- [ ] Use cases name a specific customer type and describe before/after
- [ ] P0 requirements are truly non-negotiable (would you delay launch without them?)
- [ ] Open questions have named owners and due dates
- [ ] No weasel words: "significantly," "better," "improved," "leverage"
- [ ] Executive summary could stand alone as a complete briefing

## Common Spec Mistakes to Flag

- **No problem statement** — jumping straight to requirements without establishing why
- **Goals that are features** — "Add dark mode" is not a goal; "Increase mobile session length by 10%" is
- **Empty non-goals** — "We won't boil the ocean" doesn't scope anything
- **P0 everything** — if everything is critical, nothing is
- **Missing open questions** — unresolved questions in a spec become surprise blockers in engineering
- **Passive voice throughout** — "Customers will be able to..." → "Customers can..."

## Output Format

Produce the complete spec document using the structure above. Omit sections that genuinely don't apply (e.g., Tenets for small features). End with a "Reviewer's questions" section listing 3 questions a skeptical engineering lead or senior PM would ask after reading this document.

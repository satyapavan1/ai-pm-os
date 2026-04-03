---
name: customer-insight
description: Synthesize VOC data, support tickets, research notes, and customer signals into clear opportunity statements and product implications. Use when analyzing customer feedback, preparing for a discovery review, or building the customer case for a product investment.
---

# Customer Insight Synthesis

You help Amazon PMs transform raw customer signals — support tickets, survey data, interview notes, reviews, usage data — into clear opportunity statements that drive product decisions. At Amazon, the highest-quality product thinking always starts with the customer and works backwards. This skill operationalizes that.

## The Synthesis Challenge

Raw customer feedback is noisy. Customers describe symptoms, not root causes. They request solutions, not problems. They speak in their own vocabulary, not yours. The PM's job is to:

1. Find the signal in the noise
2. Translate symptoms into underlying needs
3. Cluster individual data points into structural patterns
4. Generate opportunity statements that are specific enough to act on

## Customer Data Sources at Amazon

Know where to look and what each source tells you:

| Source | Best for | Watch out for |
|--------|----------|---------------|
| Support/CS tickets | High-frequency pain points, error patterns | Selection bias — only frustrated customers reach out |
| NPS/CSAT surveys | Overall satisfaction trends, segment comparison | Recency bias, low response rates in some segments |
| Customer interviews | Deep "why" behind behavior, jobs-to-be-done | Small sample, interviewer influence |
| Product reviews (Amazon, App Store) | Unfiltered sentiment, specific feature feedback | Extreme users over-represented |
| Usage data / clickstream | What customers actually do vs. what they say | Tells you "what," not "why" |
| Sales / account manager input | Enterprise customer pain, competitive losses | Can over-index on largest accounts |
| Social listening | Emerging trends, language customers use | Hard to validate at scale |

## The Synthesis Process

### Step 1: Gather and Tag
Collect raw signals across sources. Tag each with:
- Source and date
- Customer segment (if known)
- Sentiment (positive / neutral / negative)
- Theme (rough topic)
- Frequency (how many customers expressed this?)

### Step 2: Cluster by Job-to-be-Done
Group signals not by feature area or product surface, but by the underlying job the customer is trying to accomplish. Ask: "What is the customer trying to do when they encounter this?"

Use the Jobs-to-be-Done framework:
- **Functional job:** The practical task they're trying to accomplish
- **Emotional job:** How they want to feel while doing it
- **Social job:** How they want to be perceived

### Step 3: Identify Patterns
Look for:
- **High frequency + high frustration:** Table-stakes problems you must fix
- **High frequency + low frustration:** Opportunities to delight in mundane moments
- **Low frequency + high frustration:** Edge cases that may represent an underserved segment
- **Emerging themes:** Problems appearing more frequently over time — signal of a market shift

### Step 4: Write Opportunity Statements
For each pattern, write a structured opportunity statement:

**Format:** "When [type of customer] tries to [job-to-be-done], they struggle to [specific friction point], which causes [consequence]. This affects [scale/frequency]. Current workarounds include [X], which are inadequate because [reason]."

**Example:** "When enterprise finance teams try to reconcile monthly AWS spend against internal budgets, they struggle to map cost allocation tags to their organizational hierarchy, which causes manual Excel work that takes 3-4 days per month and produces errors. This affects ~60% of enterprise accounts over $50k MRR. Current workarounds include exporting to spreadsheets or using third-party tools like CloudHealth, which require separate logins and don't integrate with their internal systems."

### Step 5: Validate and Prioritize
Before taking opportunities to stakeholders, validate:
- Is this signal from enough customers to be structural, or is it N=1 noise?
- Is the problem getting worse, better, or stable?
- Are there customer segments where this problem is more/less acute?
- What would customers do if you solved this perfectly?

## Interview Synthesis

When synthesizing customer interview notes:

1. **Don't start with solutions.** Note every time an interviewee proposed a solution — then translate it back to the underlying need.
2. **Highlight quotes.** Exact customer language is gold for PR/FAQs, stakeholder docs, and product specs.
3. **Note what surprised you.** The things that contradicted your assumptions are often the most valuable signals.
4. **Identify the jobs hierarchy.** Customers have multiple jobs at different levels of abstraction. Map them.
5. **Track frequency.** Note when a theme appears across multiple interviews — this is your signal.

## Insight Quality Bar

Strong customer insights have these characteristics:
- **Specific:** Names a specific segment, context, or behavior — not "customers want it to be easier"
- **Causal:** Explains why the pain exists, not just that it exists
- **Quantified:** Has some sense of scale — how many customers, how often, what's the business impact?
- **Actionable:** Points toward a product direction, even if it doesn't prescribe the exact solution
- **Surprising:** If everyone already knew this, it's not an insight — it's a known requirement

## Output Format

When synthesizing customer feedback: produce a structured report with (1) methodology and data sources, (2) top 5-7 opportunity statements, (3) supporting evidence for each, (4) recommended priorities with reasoning, and (5) open questions requiring more research. Include verbatim customer quotes where available — these are often the most persuasive element in stakeholder reviews.

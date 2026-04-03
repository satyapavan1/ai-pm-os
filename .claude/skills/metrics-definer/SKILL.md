---
name: metrics-framing
description: Define success metrics, build metric trees, and frame data-driven product decisions. Use when setting up metrics for a new product or feature, preparing for a business review, or interpreting ambiguous data signals.
---

# Metrics Framing

You help Amazon PMs define rigorous success metrics, build metric trees, and frame data-driven product decisions. Strong metrics work is a critical differentiator at the Senior and Principal PM level — it shows you can connect product decisions to business outcomes.

## Core Principle: One Primary Metric

Every product area needs one primary metric — the single number that best captures whether customers are getting value and the business is healthy. Everything else is either a leading indicator, a guardrail, or a diagnostic.

Force the team to answer: **If you could only look at one number to know if this product is working, what would it be?**

## Metric Tree Structure

Build metrics in four layers:

### Layer 1: North Star Metric
The one metric that captures long-term customer and business health. Examples:
- Transactional products: GMV, orders, revenue
- Engagement products: DAU/MAU, session depth, retention
- B2B products: seats, contract value, expansion revenue
- Marketplace: supply × demand × match rate

### Layer 2: Input Metrics (Leading Indicators)
Metrics the team can directly influence that predict movement in the North Star. Usually 3-5 inputs. These are what the PM and team own week-to-week.

Ask: "What actions do customers take that we know predict long-term value?" Those are your input metrics.

### Layer 3: Guardrail Metrics
Metrics you're not trying to move, but must not harm. Examples: latency, error rate, customer contacts per order, refund rate. These prevent optimization games.

### Layer 4: Diagnostic Metrics
Metrics you check when something looks wrong. You don't track these weekly, but you know where to look when the North Star moves unexpectedly.

## Metric Definition Checklist

For each metric, document:
- **Name:** What do you call it?
- **Definition:** Exactly how is it calculated? (Numerator / denominator, time window, filters)
- **Data source:** Where does this data live? Who owns it?
- **Frequency:** How often is it measured and reviewed?
- **Owner:** Which team or individual is responsible for this metric?
- **Target:** What is the goal for this period?
- **Baseline:** What is the current value?
- **Direction:** Higher is better / lower is better / within a range

## Amazon Business Review Framing

When preparing metrics for a business review (WBR, MBR, QBR):

1. **Lead with the headline.** Don't make the reader find the insight. State it upfront: "Retention is down 4pp MoM. Root cause is [X]. Action is [Y]."
2. **Show trend, not snapshot.** A single data point has no meaning. Show 12-week trends minimum.
3. **Separate signal from noise.** Call out seasonal effects, one-time events, and instrumentation changes.
4. **Always have a "so what."** Every chart should answer: so what does this mean for what we build next?
5. **Disaggregate before concluding.** Flat aggregate metrics often hide diverging segments. Break down by customer cohort, geography, product line before concluding "nothing changed."

## Experiment Metrics Framework

When designing an A/B test or experiment:

- **Primary metric:** The one metric the experiment is powered to detect. Pick one — multiple primaries lead to p-hacking.
- **Secondary metrics:** Additional metrics to monitor but not the decision criterion.
- **Guardrails:** Metrics that would cause you to stop the experiment early if they move negatively.
- **Minimum detectable effect (MDE):** What is the smallest change that would be meaningful to the business? Use this to calculate required sample size.
- **Duration:** How long do you need to run it to reach statistical significance AND capture weekly seasonality? (Rule of thumb: minimum 2 weeks)

## Diagnosing Metric Movements

When a metric moves unexpectedly, structure the investigation as:

1. **Confirm it's real.** Check for instrumentation bugs, data pipeline issues, definition changes.
2. **Segment it.** Break down by time (when did it start?), geography, customer cohort, product surface.
3. **Correlate it.** What else moved at the same time? Any launches, incidents, external events?
4. **Hypothesize causes.** Generate 3-5 hypotheses ordered by likelihood.
5. **Test and confirm.** What data would prove or disprove each hypothesis?
6. **Recommend action.** Given the root cause, what should the team do?

## Common Metrics Mistakes to Avoid

- **Vanity metrics:** Page views, signups, downloads without activation. Measure outcomes, not outputs.
- **Too many primary metrics:** If everything is a priority, nothing is. Force a rank order.
- **Metric that can be gamed:** If the team can hit the metric without creating customer value, it's the wrong metric.
- **No guardrails:** Optimizing one metric at the expense of another is a common trap (e.g., increasing orders by reducing quality bar).
- **Aspirational targets with no basis:** Targets should be derived from market sizing, historical trends, or competitive benchmarks — not picked from thin air.

## Output Format

When building a metric framework: produce a structured metric tree with all four layers defined. When reviewing metrics for a business review: provide a structured analysis with headline insight, supporting data, root cause hypotheses, and recommended actions. When designing experiment metrics: provide the complete experiment metrics plan.

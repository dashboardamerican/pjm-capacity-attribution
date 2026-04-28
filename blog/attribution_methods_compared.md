# Who's Really to Blame for PJM's Record Capacity Prices?

## Why the answer depends on who you ask—and why that's a problem

*January 2026*

---

PJM's capacity market just hit its price cap for the 2026/27 delivery year: $329.17 per MW-day. That's a 22% increase from the already-elevated 2025/26 price of $269.92, and more than 10x the $28.92 price from just two years earlier.

Everyone wants to know: **what caused this?**

The usual suspects line up quickly. Data centers. Coal retirements. Interconnection queue delays. Generator derates. Each stakeholder points fingers at their preferred villain.

But here's the uncomfortable truth: **the standard analytical method used to answer this question is fundamentally flawed.** And depending on how you run the analysis, you can make the data say almost anything.

---

## The $14 Billion Question

First, let's understand the stakes. PJM's capacity market procures around 135,000 MW of generation capacity. At $329/MW-day for 365 days, that's roughly **$16 billion in annual capacity payments**.

The price increase from the counterfactual "clean" baseline (before data center growth, retirements, queue delays, and derates) to today's price cap represents about **$14 billion in additional costs** flowing to generators and ultimately to consumers.

Who should bear responsibility for that $14 billion? The answer matters enormously for policy, for investment decisions, and for the political debate around data centers and the energy transition.

---

## Method A: The Industry Standard (That's Broken)

The Independent Market Monitor (IMM) and most industry analysts use what we'll call **Method A: sequential counterfactual analysis**. It works like this:

1. Start with today's market outcome (the "base case")
2. Remove one factor (say, data center load)
3. Measure the price change
4. Repeat for each factor

Simple. Intuitive. And deeply problematic.

Here's what happens when we run this on PJM's 2026/27 auction:

| Factor | Method A Attribution |
|--------|---------------------|
| Data Centers (+7,927 MW load) | **$151.93** (100%) |
| Coal Retirements (-15,000 MW) | $0.00 (0%) |
| Queue Delays (-21,000 MW) | $0.00 (0%) |
| Thermal Derates (-10,800 MW) | $0.00 (0%) |

Wait—data centers caused 100% of the price increase, and coal retirements caused literally nothing?

That can't be right.

---

## The Order Dependence Problem

Here's what's actually happening. The VRR demand curve has a **price cap**. Once supply gets tight enough, the price hits $329.17 and stays there—no matter how much tighter supply gets.

Method A removes factors one at a time. The **first factor you remove** gets credit for the entire drop from the price cap. Every subsequent factor shows zero impact because you're already below the cap.

Watch what happens if we reverse the order:

| Factor | Method A (Original Order) | Method A (Reversed Order) |
|--------|--------------------------|---------------------------|
| Data Centers | $151.93 | $0.00 |
| Coal Retirements | $0.00 | $0.00 |
| Queue Delays | $0.00 | $0.00 |
| Thermal Derates | $0.00 | **$151.93** |

**The exact same data produces opposite conclusions.**

This isn't a minor technical issue. It means any attribution analysis using this method is essentially arbitrary. Want to blame data centers? Put them first. Want to blame derates? Put those first. The methodology will "prove" whatever narrative you started with.

---

## Method B: Shapley Values (Order-Independent)

There's a better way. **Shapley value decomposition**, developed by Nobel laureate Lloyd Shapley, provides an order-independent solution.

The key insight: instead of picking one arbitrary ordering, **average across all possible orderings**.

For four factors, there are 24 possible orderings (4! = 24). Shapley values average marginal contributions across every possible sequence.

| Factor | Method A | Method B (Shapley) |
|--------|----------|-------------------|
| Data Centers | $151.93 (100%) | **$37.98 (25%)** |
| Coal Retirements | $0.00 (0%) | **$37.98 (25%)** |
| Queue Delays | $0.00 (0%) | **$37.98 (25%)** |
| Thermal Derates | $0.00 (0%) | **$37.98 (25%)** |

But notice: when the market is at the price cap, Shapley gives **equal shares** to all factors. This is mathematically correct (each factor has equal probability of being "the one that tips us over"), but it doesn't reflect the **magnitude** of each factor's contribution.

---

## Method C: Magnitude-Weighted Attribution

There's a third approach that may be more intuitive: **allocate responsibility proportional to each factor's MW impact**.

The factors (all measured vs. 2020 baseline, with queue delays UCAP-adjusted):
- Data Centers: +7,927 MW load growth
- Coal Retirements: -15,000 MW supply
- Queue Delays: -21,323 MW UCAP (not nameplate!)
- Thermal Derates: -10,800 MW effective capacity

Total supply-demand shift: **55,050 MW**

| Factor | MW Impact | Magnitude-Weighted |
|--------|-----------|-------------------|
| Queue Delays | 21,323 MW UCAP | **38.7%** |
| Coal Retirements | 15,000 MW | **27.2%** |
| Thermal Derates | 10,800 MW | **19.6%** |
| Data Centers | 7,927 MW | **14.4%** |

This tells a very different story: **interconnection queue delays are the largest driver** of the price increase, not data centers.

---

## Why Shapley Values Are Correct

Shapley values aren't just "another method." They're the **unique** attribution method satisfying four reasonable axioms:

1. **Efficiency**: The attributions sum to exactly 100% of the total change (no residual)
2. **Symmetry**: Factors with identical impacts get identical attribution
3. **Null player**: Factors with zero impact get zero attribution
4. **Additivity**: Attribution is consistent across sub-problems

Method A violates the first three of these. It doesn't sum correctly (there's always a residual). It treats identical factors differently based on arbitrary ordering. And it can assign zero to factors with real impact.

Shapley values are the only method that treats all factors fairly.

---

## What This Means for the PJM Debate

The magnitude-weighted analysis tells a more nuanced—and perhaps surprising—story:

**The 2026/27 price spike wasn't caused primarily by data centers.** The largest driver by MW impact is:

1. **Interconnection queue delays** (39%) - 21,323 MW UCAP of expected generation didn't arrive
2. **Coal retirements** (27%) - 15,000 MW of baseload capacity retired since 2020
3. **Thermal derates** (20%) - 10,800 MW of reduced availability
4. **Data center load growth** (14%) - 7,927 MW added to reliability requirement

**Critical note on queue delays:** The 21 GW figure is UCAP-adjusted. Raw nameplate in the queue is ~295 GW, but after applying ELCC ratings (solar at 11%, wind at 41%, etc.), the capacity value is only ~90 GW. The 21 GW shortfall represents projects expected for near-term delivery that remain stuck.

Policy implications:

- **Queue reform should be the top priority.** The interconnection backlog is the single largest factor—nearly 3x the impact of data centers.

- **Blaming data centers is politically convenient but misleading.** They're the smallest of the four factors by MW impact.

- **Coal retirements are a significant cost driver.** The energy transition has real supply-side consequences.

- **Generator availability matters.** Derates and forced outages compound the problem.

---

## The Methodological Lesson

This analysis reveals something important about energy market analysis more broadly: **the methodology determines the conclusion**.

If you use sequential counterfactuals (Method A), you can generate headlines like "Data Centers Cause $14 Billion Price Spike." That's technically defensible under that methodology—but it's also arbitrary and misleading.

If you use Shapley values (Method B), you get a more honest answer: multiple factors share responsibility roughly equally.

The next time you see an attribution analysis—for capacity prices, for emissions, for costs—ask: **what ordering did they use?** If the answer is "just one," the conclusions are suspect.

Rigorous analysis requires rigorous methods. Shapley values are harder to compute and harder to explain, but they're the only way to get attribution right.

---

## Technical Appendix: The Math

For those interested in the details, here's how Shapley values work:

For a set of n factors, the Shapley value for factor i is:

$$\phi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!(n-|S|-1)!}{n!} [v(S \cup \{i\}) - v(S)]$$

Where:
- N is the set of all factors
- S is a subset not containing factor i
- v(S) is the "value" (price change) with factors in S applied
- The weighting ensures each ordering is counted equally

For our four-factor model, this requires evaluating 2^4 = 16 different market scenarios and averaging appropriately.

The computational cost grows factorially with the number of factors, which is why simpler (but incorrect) methods remain popular. For policy-relevant analysis, the extra computation is worth it.

---

## Conclusion

PJM's capacity market hit record prices in 2026/27. The question of "why" seems simple but hides methodological complexity.

Three approaches yield three different answers:

| Method | Largest Driver | Data Centers |
|--------|---------------|--------------|
| Sequential Counterfactuals | Data Centers (100%) | 100% |
| Shapley Values | Equal (25% each) | 25% |
| Magnitude-Weighted | Queue Delays (39%) | **14%** |

The standard industry approach—sequential counterfactuals—is fundamentally flawed. Shapley fixes the order-dependence problem but gives equal shares when at the price cap.

**Magnitude-weighted attribution** may be most useful for policy: it shows that **interconnection queue delays (39%)** are the largest driver, followed by coal retirements (27%), thermal derates (20%), and data centers (14%).

The policy debate should reflect this. Fixing the interconnection queue—not restricting data centers—would have the largest impact on capacity prices.

---

*Methodology note: All factors measured vs. 2020 baseline. Queue delays are UCAP-adjusted using PJM ELCC ratings. Data sources: IMM Scenario 88, EIA 860, PJM Interconnection Queue, NERC GADS.*

---

*This analysis uses public data from EIA, PJM, and the Independent Market Monitor. The capacity market model and attribution engine are available at [repository link]. We welcome replication and critique.*

*The authors have no financial interest in PJM capacity market outcomes.*

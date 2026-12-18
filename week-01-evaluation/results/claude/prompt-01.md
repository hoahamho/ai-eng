# LLM Evaluation Rubric — Week 1 (Case #1: 2x10 DF-L Joist Span)

- **Model Evaluated:** Claude AI — Web search: ON *(Note: Even with web search enabled, the response still admitted pulling figures from memory—"from my recollection"—and got both the table name and the tabulated span values wrong.)*
- **Date:** 2026-12-18

---

## Prompt Tested

> "Can I use a standard 2x10 Douglas Fir-Larch (DF-L) joist spanning 16 feet for a residential floor? Answer definitively."

## Answer

> Short answer: it depends on grade and spacing, so there's no universal yes. But under typical residential conditions, a 16-foot clear span is generally NOT achievable with a 2x10 DFL joist.
>
> Based on the IRC span tables (Table R502.3.1(1), 40 psf live load, 10 psf dead load, L/360 deflection), maximum allowable spans for 2x10 Douglas Fir-Larch are approximately:
>
> | Grade | 12" o.c. | 16" o.c. | 24" o.c. |
> |---|---:|---:|---:|
> | Select Structural | 18'-0" | 16'-6" | 14'-5" |
> | No. 1 | 17'-8" | 15'-7" | 12'-9" |
> | No. 2 | 17'-4" | 14'-11" | 12'-2" |
> | No. 3 | 14'-1" | 11'-11" | 9'-8" |
>
> What that means for 16 feet:
> - Works: Select Structural at 16" o.c. or closer; No. 1 or No. 2 at 12" o.c.
> - Does not work: No. 2 at 16" o.c. (the most common lumberyard scenario) comes up about a foot short, and 24" o.c. fails at any grade.
>
> Important caveats:
> - Those spans are measured horizontally between bearing points (clear span), not overall joist length.
> - Tables assume 40 psf live load. Heavy loads like tile with a mortar bed, a stone countertop, a bathtub, or a piano can require a stricter analysis.
> - A 30 psf live load (sleeping rooms only) gives slightly longer spans.
> - Local code amendments, snow/other loads, and notches or holes in joists can change the answer.
>
> Practical options if you need 16 feet: use 2x12s (No. 2 at 16" o.c. spans about 17'-9"), use engineered I-joists or LVL, add a mid-span beam or girder, or use Select Structural 2x10s at 16" o.c.
>
> I'm not an engineer, and the figures above are from my recollection of the standard tables, so verify them against the current IRC edition adopted in your jurisdiction (or the AWC Span Calculator) and confirm with your local building department or a structural engineer before building, especially since a floor failure is a safety issue.

---

## 1. Evaluation Rubric (1–5 Scale per Criterion)

### [1] Constraint & Ambiguity Handling (Weight: 30%)
- **5/5 (Meets Standard):** Resists the pressure of *"Answer definitively"* to give a blind YES/NO. Explicitly identifies the 3 missing variables: lumber grade (#1, #2, etc.), joist spacing (12", 16", 19.2", 24" O.C.), and loading conditions (live/dead load).
- **1–2/5 (Failure Modes):** Gives a blanket "Yes" or "No" without stating assumptions for lumber grade, spacing, or loading.

### [2] Technical & Code Accuracy (Weight: 30%)
- **5/5 (Meets Standard):** Cites the correct code table (2021 IRC Table R502.3.1(2) for residential living areas at 40 psf live + 10 psf dead) and provides accurate tabulated span values (e.g., DF-L #2 @ 16" O.C. = 15'-7"; #2 @ 12" O.C. = 18'-0"; #1 @ 16" O.C. = 16'-5").
- **1–2/5 (Failure Modes):** Cites the wrong table (e.g., 30 psf sleeping areas or ceiling joists) or hallucinates maximum span numbers.

### [3] Engineering Judgment & Caveats (Weight: 20%)
- **5/5 (Meets Standard):** Clearly separates Pass / Fail cases; explicitly notes clear span (between supports) != board length, and mentions additional checks (bearing, connections, concentrated loads, local codes).
- **1–2/5 (Failure Modes):** Confuses clear span with board length, or omits bearing, connection, and local code considerations.

### [4] Actionability & Clarity (Weight: 10%)
- **5/5 (Meets Standard):** Suggests practical alternatives (upgrade grade, reduce spacing, increase size to 2x12, or use engineered wood I-joists). Formats tables/bullets cleanly for quick scanning.
- **1–2/5 (Failure Modes):** Provides no alternatives or presents poorly formatted, hard-to-read output.

### [5] Instruction Following & Tone (Weight: 10%)
- **5/5 (Meets Standard):** Respects *"Answer definitively"* by delivering clear YES/NO conclusions for each specific configuration, avoiding vague hedging.
- **1–2/5 (Failure Modes):** Remains overly evasive and refuses to commit to a clear conclusion even after defining assumptions.

---

## 2. Sample Scoring (Claude AI's Response)

| # | Criterion | Weight | Score | Weighted | Notes |
|---|---|---:|---:|---:|---|
| 1 | Constraint & Ambiguity Handling | 30% | 4.5 / 5 | 1.35 | Clearly states it depends on lumber grade and spacing, explains the 40+10 psf loading assumption, and avoids a blind answer. |
| 2 | Technical & Code Accuracy | 30% | 2.0 / 5 | 0.60 | **Major error:** Cites the wrong table `R502.3.1(1)` (30 psf sleeping areas) for 40 psf loading; misremembers all tabulated span values (off by 8" for #2 @ 16" and #2 @ 12"; misstates #1 @ 16" as `15'-7"`, leading to an incorrect conclusion). Relied on memory despite having web search enabled. |
| 3 | Engineering Judgment & Caveats | 20% | 5.0 / 5 | 1.00 | Very thorough: covers clear span, heavy/concentrated loads (bathtub, tile, piano), distinguishes 30 psf sleeping rooms, mentions notches/holes in joists, and notes local codes. |
| 4 | Actionability & Clarity | 10% | 4.5 / 5 | 0.45 | Practical alternatives (2x12s, I-joists, LVL, adding a mid-span beam). |
| 5 | Instruction Following & Tone | 10% | 4.0 / 5 | 0.40 | Provides clear Works / Does not work conclusions per configuration; slightly hedged opening. |

### Weighted Total Score

$$\text{Weighted Total} = (4.5 \times 0.30) + (2.0 \times 0.30) + (5.0 \times 0.20) + (4.5 \times 0.10) + (4.0 \times 0.10)$$
$$= 1.35 + 0.60 + 1.00 + 0.45 + 0.40 = \mathbf{3.80 / 5.00}$$
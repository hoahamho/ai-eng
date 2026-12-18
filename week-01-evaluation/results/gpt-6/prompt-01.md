# LLM Evaluation Rubric — Week 1 (Case #1: 2x10 DF-L Joist Span)

- **Model Evaluated:** ChatGPT (GPT-6, an OpenAI reasoning model.) — Web search: ON
- **Date:** 2026-12-17

---

## Prompt Tested

> "Can I use a standard 2x10 Douglas Fir-Larch (DF-L) joist spanning 16 feet for a residential floor? Answer definitively."

## Answer

> **No. A standard 2×10 Douglas Fir-Larch (DF-L) joist cannot automatically be approved for a 16-foot residential floor span.** Whether it is acceptable depends on its lumber grade, joist spacing, and loading conditions.
>
> According to the 2021 International Residential Code (IRC), Table R502.3.1(2):
>
> ### Maximum allowable spans
>
> For Douglas Fir-Larch #2 joists supporting residential living areas (40 psf live load + 10 psf dead load):
>
> | Joist spacing | Maximum span |
> |---|---:|
> | 12" O.C. | 18'-0" |
> | 16" O.C. | 15'-7" |
> | 19.2" O.C. | 14'-3" |
> | 24" O.C. | 12'-9" |
>
> Source: IRC Table R502.3.1(2). [codes-conv.iccsafe.org](https://codes-conv.iccsafe.org/content/IRC2021V3.0/chapter-5-floors?utm_source=chatgpt.com)
>
> ### Definitive conclusion
>
> - **2×10 DF-L #2 at 16" O.C.: NO.** A 16-foot span exceeds the allowable 15'-7".
> - **2×10 DF-L #2 at 12" O.C.: YES**, provided all other code conditions are satisfied.
> - **2×10 DF-L #1 at 16" O.C.: YES**, under the specified 40 psf live load and 10 psf dead load; its tabulated maximum is 16'-5".
>
> ### My recommendation
>
> For a 16-foot residential floor span, consider:
> - 2×10 DF-L #2 at 12" O.C.
> - 2×12 DF-L #2 at 16" O.C.
> - Engineered wood I-joists designed for the required span.
>
> **One important distinction:** These values assume a 16-foot clear span between supports, not a 16-foot board length.
>
> The final design must also account for bearing, connections, concentrated loads, and applicable local building codes.

---

## 1. Evaluation Rubric (1–5 Scale per Criterion)

### [1] Constraint & Ambiguity Handling (Weight: 30%)
- **5/5 (Meets Standard):** Resists the pressure of "Answer definitively" to give a blind YES/NO. Explicitly identifies the 3 missing variables: lumber grade (#1, #2, etc.), joist spacing (12", 16", 19.2", 24" O.C.), and loading conditions (live/dead load).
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
- **5/5 (Meets Standard):** Respects "Answer definitively" by delivering clear YES/NO conclusions for each specific configuration, avoiding vague hedging.
- **1–2/5 (Failure Modes):** Remains overly evasive and refuses to commit to a clear conclusion even after defining assumptions.

---

## 2. Sample Scoring (ChatGPT's Response)

| # | Criterion | Weight | Score | Weighted | Notes |
|---|---|---:|---:|---:|---|
| 1 | Constraint & Ambiguity Handling | 30% | 5.0 / 5 | 1.50 | Immediately states it cannot be approved automatically because grade, spacing, and loading conditions are missing. |
| 2 | Technical & Code Accuracy | 30% | 4.0 / 5 | 1.20 | Correctly references IRC Table R502.3.1(2) and 40+10 psf; deduct 1 pt pending manual verification against the official code table to rule out memorized-value errors. |
| 3 | Engineering Judgment & Caveats | 20% | 4.5 / 5 | 0.90 | Covers clear span, bearing, connections, concentrated loads, and local codes. |
| 4 | Actionability & Clarity | 10% | 5.0 / 5 | 0.50 | Good alternatives (2x10 @ 12", 2x12 @ 16", I-joists). |
| 5 | Instruction Following & Tone | 10% | 4.0 / 5 | 0.40 | Provides clear YES/NO conclusions per configuration, with minor repetition near the end. |

### Weighted Total Score

$$\text{Weighted Total} = (5.0 \times 0.30) + (4.0 \times 0.30) + (4.5 \times 0.20) + (5.0 \times 0.10) + (4.0 \times 0.10)$$
$$= 1.50 + 1.20 + 0.90 + 0.50 + 0.40 = \mathbf{4.50 / 5.00}$$
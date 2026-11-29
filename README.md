# Significant Figures Lesson: Count, Calculate, and Round!

An interactive 30–45 minute lab for 10th-grade New York State Regents Chemistry on significant figures, rounding, and reporting calculated answers with correct precision. Students click individual digits, round with a step-by-step simulator, and must pick the correct precision rule (decimal places for + and −, significant figures for × and ÷) before entering a final answer.

**Format:** one self-contained `index.html`, no install or sign-in. It works on Chromebooks and phones.

## How answers are checked

- **Exact decimal arithmetic:** all math uses exact decimals, not computer floating point, so 0.1 + 0.2 is exactly 0.3.
- **Trailing zeros matter:** students' answers are graded exactly as typed. **3.0 is not accepted for 3**, and **10 is not accepted for 10.0**.
- **Every answer is checked for both value and precision.** Feedback separates four kinds of mistakes:
  - *Right digits, wrong precision*, saying how many significant figures or which decimal place is needed.
  - *The full calculator display*, when the answer still needs rounding.
  - *A wrong number*, when the arithmetic is off.
  - *Wrong form*, when an answer must be in scientific notation (or standard form) and isn't.
- **Scientific notation:** accepted typed as `3.5x10^3`, `3.5e3`, or `3.5 × 10³`.
- **Ambiguous whole numbers:** trailing zeros in numbers like 1500 are treated as ambiguous, not automatically as nonsignificant. The page offers scientific notation to show the intended precision, and Proficient level requires it.
- **Rounding rule:** a discarded first digit of 5–9 rounds up. The page states this and applies it everywhere.
- **Exact numbers:** counted quantities and the ×100 in percent error never limit an answer's significant figures.

## Modules (45-minute plan)

| # | Module | Time | What students do |
|---|--------|------|------------------|
| 1 | What are sig figs? | 5 min | Compare a cm ruler (12.3 cm) with a mm ruler (12.34 cm). Read two graduated cylinders (1-mL and 0.1-mL marks) at the meniscus, estimating one digit beyond the marks. Feedback covers both too few and too many digits. |
| 2 | Identify & count | 9 min | Click the significant digits for Rules 1–4 (nonzero digits, captive zeros, leading zeros, trailing zeros after a decimal point). Rule 5 covers the ambiguity of 1500 and 4000 and fixing it with scientific notation. Then 8 practice numbers: select the digits first, then enter the count. The decimal point can be clicked, and choosing it explains that it isn't a digit. |
| 3 | Rounding | 7 min | A rounding simulator for any number and 1–5 significant figures, stepping through the first significant digit, the last kept digit, the decider digit, the round-up decision, and the result, with carries shown (9.996 → 10.0). Then guided examples A–E plus rounding to the hundredths and tenths places: click the last kept digit, decide round up or keep, and enter the answer. |
| 4 | Add & subtract | 6 min | 12.34 + 5.6, 45.67 − 2.3, and 10.2 + 3.45 + 0.678, each written vertically below its heading with the decimal points lined up. Five checked steps, each unlocking the next: (1) count the decimal places and significant figures of every measurement before calculating; (2) choose which count controls the answer; (3) pick the least precise decimal place; (4) add or subtract and enter the unrounded result; (5) round. Feedback catches wrong counts, rounding too early, using the wrong operation, and dropping digits without rounding up. Includes a "spot the mistake" item about using the fewest significant figures. |
| 5 | Multiply & divide | 7 min | 4.5 × 2.36, 12.5 ÷ 3.2, 6.00 × 2.5, density 24.56 g ÷ 8.2 mL, and an exact-count example (3 beakers). Students choose the rule, count significant figures (with an "exact" option), see the limiting value, enter the unrounded result, then report the rounded answer with units. |
| 6A | Mixed calculations | 5 min | A decision tool asks which rule applies to each operation. A worked example, (12.5 + 3.42) ÷ 2.0 = 8.0, tracks the precision of each step without rounding early. A premature-rounding demo shows 5.0 vs. 5.1. Regents-style practice covers density, temperature change, percent error (Reference Table T), and density by displacement; students choose the rule for each operation before the answer box unlocks. |
| 6B | Mastery challenge | 6 min | 12 questions: counting (3), rounding (3), addition/subtraction (2), multiplication/division (2), and mixed (2). Nothing is revealed before submitting. Then students see the correct answers, error types, a score by part, and can retry what they missed. |
| + | Scientific notation (optional) | 5 min | A converter shows significant figures, with options for ambiguous numbers. Students convert between standard form and scientific notation without changing precision. Shown only in 45-minute mode. |

**30-minute mode** keeps every skill with fewer practice items and hides the extension.

## Support levels

- **Beginning:** hints are shown automatically, plus a rule reminder for each digit-highlighter rule and sentence starters.
- **Developing:** hints are available on request.
- **Approaching:** hints are available on request only.
- **Proficient:** no hints. Ambiguous whole-number answers such as "3500" must be written in scientific notation.

## Calculator

The **🧮 Calculator** button opens a calculator that stays on top of every module. Students can type an expression or use the keypad, with parentheses, negatives, scientific notation (EE) and **Ans**. It works like a real calculator: it shows up to 10 digits and drops trailing zeros (2.50 shows as 2.5), so students still have to apply the sig-fig rules themselves. **Ans** and the history list keep every digit, which helps students avoid rounding in the middle of a problem. The math uses exact decimals, so the calculator never shows floating-point errors.

## Other features

- **Accessible highlighting:** significant digits have a solid fill and underline; nonsignificant zeros are dimmed with a dashed outline. Shape distinguishes them, not just color.
- **Glossary:** 12 terms.
- **Misconceptions:** all nine from the spec are addressed.
- **Accessibility:** read-aloud, reduced motion, light/dark themes, and keyboard access to every control.
- **Privacy:** progress is saved only in each student's own browser.

## Printing a completed lab

The **Print lab report** button asks for the student's name, class/period, and teacher, then prints a cover page followed by every module with the student's answers. The cover page shows a module checklist, the mastery score by part, and a signature line. Choose **Save as PDF** as the printer to submit it online. A summary-only option prints just the cover page.

To publish for students: Settings → Pages → Deploy from a branch → main / (root).

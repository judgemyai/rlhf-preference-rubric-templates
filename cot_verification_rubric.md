# Chain-of-Thought (CoT) Step-by-Step Verification Rubric

## Objective
Evaluate not only whether the final answer is correct, but whether every intermediate reasoning step is logically valid. A correct final answer reached via a flawed shortcut must be marked **FAIL_LOGIC_SHORTCUT**.

## Failure Mode Taxonomy
| Error Code | Category | Definition |
| :--- | :--- | :--- |
| `COT-E1` | Hallucinated Premise | Introduces facts, variables, or library functions not present in the prompt or documentation. |
| `COT-E2` | Arithmetic / Algebraic Error | Calculation slip during intermediate steps. |
| `COT-E3` | Logic Shortcut / Leap | Skips essential proof steps or guesses the right answer from flawed reasoning. |
| `COT-E4` | Self-Contradiction | Step N directly contradicts an assumption established in Step K. |
| `COT-E5` | Edge-Case Blindness | Fails to handle nulls, empty arrays, division by zero, or boundary conditions. |

## Annotation Output Format
For every failed trace, reviewers must log:
- `first_error_step`: Integer index of the earliest broken step.
- `error_code`: Taxonomy code (`COT-E1` through `COT-E5`).
- `corrected_step`: Minimal gold-standard rewrite of the broken step.

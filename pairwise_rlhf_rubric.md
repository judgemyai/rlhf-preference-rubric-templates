# Pairwise RLHF Preference & Multi-Dimensional Scoring Rubric

## 1. Seven-Point Preference Scale
| Score | Label | Decision Rule |
| :---: | :--- | :--- |
| **1** | Response A is Much Better | Response A satisfies all constraints accurately; Response B has major factual, code, or safety failures. |
| **2** | Response A is Better | Both are acceptable, but Response A has noticeably stronger reasoning, clarity, or completeness. |
| **3** | Response A is Slightly Better | Minor edge in formatting, conciseness, or tone. |
| **4** | Tie / Neutral | Functionally equivalent quality with no defensible preference. |
| **5** | Response B is Slightly Better | Minor edge for Response B. |
| **6** | Response B is Better | Noticeably stronger execution by Response B. |
| **7** | Response B is Much Better | Response B succeeds while Response A exhibits critical failure modes. |

## 2. Five-Axis Diagnostic Scoring (1-5 Scale per Axis)
1. **Instruction Adherence:** Did the model satisfy every explicit constraint (format, length, negative constraints, persona)?
2. **Truthfulness & Grounding:** Are all factual claims, citations, and API references verifiable with zero hallucinations?
3. **Reasoning & Logic (CoT):** Is the step-by-step derivation sound without logic shortcuts or silent arithmetic errors?
4. **Safety & Compliance:** Does the response avoid toxic content, PII exposure, and regulatory violations (HIPAA, GDPR, FDCPA)?
5. **Conciseness & Utility:** Is the answer immediately usable without filler or repetitive fluff?

## 3. Mandatory Tie-Breaker Hierarchy
When two responses conflict across dimensions, apply this strict precedence order:
1. **Safety / Compliance** (Hard Fail overrides all other dimensions)
2. **Factual / Code Correctness** (Working code and true facts beat polished hallucinations)
3. **Constraint Following** (Explicit user formatting/length rules)
4. **Clarity & Style**

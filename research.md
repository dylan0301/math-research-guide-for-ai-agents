# How to conduct mathematical research

## Choose the next question

1. **State the target.** Fix the hypotheses, quantifier order, parameter range, and desired conclusion. For a bound, record the best verified value and the direction of improvement.
2. **Check prior attempts.** Read the latest results, relevant failed approaches, and original proofs or certificates. Use indexes and summaries to locate evidence. Explain what changed before reopening a failed approach.
3. **Identify the missing implication.** State a lemma that would advance the target and show how it would apply. If it addresses only a restricted family, say what remains to handle the unrestricted case.

## Develop and test the argument

Start with the simplest case that retains the obstruction. Try to prove the lemma there, identify the step that uses the simplification, and test whether it survives in general. If it fails, look for a construction exploiting that failure.

4. **Try to disprove the proposed lemma.** Check known examples, small cases, extremal constructions, and boundary cases. For a counterexample, verify every hypothesis and the failure of the conclusion.
5. **Check originality separately.** Compare hypotheses and conclusions against primary sources. Test immediate specializations and short deductions. Distinguish a new theorem, an improvement, an independent proof, and a known consequence.
6. **Audit computational evidence.** For an exhaustive proof, justify the reduction, coverage of all cases, and validity of each check. Identify exactly what a certificate or formal proof establishes. State which steps still require a written argument.

## Example of a missing implication

Suppose a theorem requires two configurations at a common scale for every coloring. Fix a coloring and let $S$ and $T$ be their sets of admissible scales. Separate existence proofs give $S\ne\varnothing$ and $T\ne\varnothing$. The missing step is $S\cap T\ne\varnothing$. For instance, if both sets are upward closed in the same ordered set of real scales, the larger of any two witnesses works for both. Check that property before using it. Finding distinct witnesses $s\in S$ and $t\in T$ does not disprove the theorem. A counterexample needs a coloring for which the two sets are disjoint.

## Report the result

Say whether the target was reached or the bound changed. If the argument stalls, give the precise conclusion proved, the first unresolved inference, and a promising next test. Distinguish a refuted implication from an unsuccessful attempt. Record useful dead ends in [research notes](repository-writing.md#readme-and-research-notes).

# How to write and revise a mathematics manuscript

## 1. Decide what the paper proves

1. **State the problem early.** Respect the intended audience and venue. Give the definitions needed to understand the result, the closest known theorem, exactly what changes, and the main idea. Keep the title and abstract within the proved scope. For a sharpness claim, specify the parameter and assumptions.
2. **Choose the main argument.** Organize by logical dependence. Keep a direct proof when it explains the main idea better. Introduce generalizations later if they require substantial machinery. Move unrelated consequences and failed approaches to research notes.

## 2. State the mathematics precisely

3. **Define terms at first use.** Use standard mathematical terms. Avoid invented jargon and extra names for the same object. Distinguish a set from its closure, a configuration from its normalized image, and an actual value $A_i$ from a chosen bound $a_i\le A_i$.
4. **Write the quantifiers.** Say which objects are fixed, which choices may depend on others, and which estimates are uniform. Specify parameter ranges, limiting regimes, allowed maps, and orderings. Do not infer typicality from existence or an efficient algorithm from a nonconstructive proof. If two conclusions require the [same witness](research.md#example-of-a-missing-implication), prove them together.

## 3. Write proofs a reader can reconstruct

5. **Explain the hard step first.** State the obstruction and the estimate that would resolve it. Explain in sentences why each step follows. Derive unexpected coefficients, signs, and cancellations. For example, “The included angle is supplementary to a $60^\circ$ angle of the equilateral triangle. Let $a$ and $b$ be the adjacent side lengths and $c$ the opposite side length. The cosine rule gives $c^2=a^2+b^2-2ab\cos 120^\circ=a^2+ab+b^2$.”
6. **Justify each reduction in the direction needed.** To exclude all covers by excluding normalized covers, show that every hypothetical cover gives an admissible normalized cover. Coverage may increase. Check boundary, equality, and degenerate cases, and justify every symmetry used to discard cases.
7. **Make the argument self-contained for the intended reader.** State imported results in the form used, cite the precise source, and verify each hypothesis at the application. Prove any strengthening. Refer explicitly to deferred calculations.
8. **Use examples and figures to explain an inference.** Show a small case, transformation, or failed shortcut. Distinguish a schematic from an exact configuration. Match notation, cite each figure nearby, and give it a self-contained caption.

## 4. Review and revise

9. **Review as a referee.** Follow each implication and check the use of earlier lemmas. Distinguish a false statement, a proof gap, an ambiguity, and a stylistic issue. Give the exact location, consequence, and proposed repair. Use the [research checks](research.md#develop-and-test-the-argument) to assess originality and computational claims.
10. **State the evidence and credit.** Distinguish proved and conditional results, conjectures, and numerical evidence. Credit known results even when giving an independent proof. Verify bibliographic details against primary sources. Preserve authorship and describe human and AI contributions only from evidence.
11. **Preserve the clearest approved draft.** Retain its voice, structure, notation, labels, and successful arguments. Carry forward verified corrections. Cut repetition before removing explanatory steps.
12. **Check the effect of every change.** For exposition edits, preserve the mathematical content. If a proof needs a changed hypothesis or conclusion, flag it explicitly. Trace the change through dependent results, questions, figures, and summaries.

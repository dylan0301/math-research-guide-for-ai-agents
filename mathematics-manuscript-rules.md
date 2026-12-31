# Manuscript rules for AI agents

Use these rules when a researcher asks you to write, revise, or referee a mathematics paper. Start with [the agent instructions](AGENTS.md). For changes to a repository, also apply [the repository rules](mathematics-repository-rules.md). Follow the current instructions for the audience, venue, scope of revision, and deliverables.

## 1. Decide what the paper proves

1. **Start with the mathematical question.** Give the reader enough definitions to understand the main result early. State the previous result, exactly what changes, and the idea that makes the change possible.
2. **Match the title and abstract to the theorem.** Retain every restriction that affects the meaning of the claim. If a degree bound is sharp for arbitrary prescriptions, say so. Leave optimal host size as a separate question.
3. **Organize by mathematical dependence.** Present the central geometric or counting argument before the machinery it motivates. Explain what remains to be proved at each major transition. Omit the chronology of unsuccessful attempts.
4. **Give generalizations a clear role.** Preserve a short direct proof when it explains the concrete theorem better than the general argument. When an extension requires substantial new language, introduce it later and identify which hypotheses and proof steps change.

## 2. State the mathematics precisely

5. **Define terms before use.** Specify the domain of each parameter and the meaning of every new symbol, technical term, and convention at first use. Prefer established terminology. Introduce a new name only when it makes the argument easier to follow.
6. **Make quantifiers visible.** Specify what is fixed, what is arbitrary, and what may depend on earlier choices. For example, “For every coloring there exists a scale” permits the scale to depend on the coloring. “There exists a scale that works for every coloring” requires a uniform choice.
7. **Keep distinct objects distinct.** Use separate symbols for a set and its closure, or a configuration and its normalized image. If $a_i$ is a chosen lower bound for $A_i$, write $a_i\le A_i$ and keep the distinction throughout. Specify the orderings, maps, or copies allowed in each theorem.
8. **State exactly what later proofs use.** If a later argument needs two properties of the same witness, assert and prove them together. Give each lemma a descriptive title that respects its hypotheses.

## 3. Write proofs a reader can reconstruct

9. **Explain the difficult step before calculating.** Identify the obstruction, the quantity to control, and the estimate that would suffice. Explain why a construction, normalization, or change of coordinates helps and what it preserves.
10. **Write in sentences.** Use formulas for exact relations and prose for the inference. Avoid vague transitions and decorative language. For example, “The angle between the two segments is supplementary to an interior angle of an equilateral triangle, so it is $120^\circ$. Let $a$ and $b$ be their lengths and $c$ the distance between their free endpoints. The cosine rule gives $c^2=a^2+b^2-2ab\cos 120^\circ=a^2+ab+b^2$.”
11. **Show the decisive intermediate step.** Derive unexpected coefficients, identify the terms that cancel, and justify equality cases. Do not hide a nontrivial inference behind “clearly,” “obviously,” or “it follows.” Prove that a normalization or symmetry reduction preserves all relevant restrictions. A case split must include the boundary cases.
12. **Keep the proof self-contained at the intended level.** Prove the new deductions. State any external result in the form used, cite it precisely, and check its hypotheses. Prove any strengthening needed. Long routine calculations may go in an appendix with an explicit reference.
13. **Choose examples and figures that teach the proof.** Work out a small case or show why a tempting shortcut fails. Draw the transformation or obstruction the reader needs to see. Refer to each figure nearby, match the text’s notation, use labels legible at the final size, and give it a self-contained caption.

## 4. Check correctness and credit

14. **Separate correctness from novelty.** Compare each main result with the closest prior theorems, including immediate specializations and short deductions. Distinguish new theorems, improvements, independent proofs, and known consequences. Credit known statements even when giving an independent proof. Verify bibliographic details against the source.
15. **Report the strength of the evidence.** Distinguish a proof, a conditional implication, an exhaustive computation, a numerical test, and a conjecture. For a computer-assisted proof, justify the reduction, coverage, and verification. Specify exactly what was formalized. Attribute human and AI contributions accurately when relevant.
16. **Read as a skeptical referee.** Check each inference, including degenerate cases and dependencies between lemmas. Distinguish false claims, gaps, ambiguities, and stylistic issues. Give the exact location, consequence, and proposed repair. If a gap remains, identify the strongest conclusion still proved.

## 5. Edit without losing mathematics

17. **Use the clearest approved draft as the base.** Preserve its voice, notation, numbering, and successful proofs where possible. Carry forward verified corrections from later drafts. Add the requested content without rewriting unrelated sections.
18. **Cut repetition before cutting reasoning.** Remove generic praise, unnecessary terminology, and duplicated explanations. Keep the sentence that explains why an inequality holds or why the next lemma applies.
19. **Trace every substantive change.** Compare old and new hypotheses and conclusions. Recheck dependent proofs, the abstract, examples, figures, captions, and cross-references. Flag any change in mathematical strength.
20. **Inspect the final output.** Compile the LaTeX, resolve references and citations, and review the PDF at reading size. Check displays, page breaks, figure labels, and monochrome legibility. Deliver the requested files and report any unresolved issues or checks that could not be completed.

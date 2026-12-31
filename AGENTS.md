# Instructions for AI agents working on mathematics research

Use these instructions when assisting a researcher. Apply the project’s notation, coauthor agreements, and submission requirements. The researcher’s current request determines what to deliver and whether to publish.

## Choose the applicable rules

- Read [the manuscript rules](mathematics-manuscript-rules.md) before developing an argument, drafting a paper, reviewing a proof, or checking novelty.
- Read [the repository rules](mathematics-repository-rules.md) before changing files, running a build, or publishing a revision. For a manuscript edit in a repository, read both guides.
- Use [the Markdown conventions](mathematics-repository-rules.md#6-mathematics-in-github-markdown) in GitHub Markdown. Keep the paper’s LaTeX conventions in TeX files.

## Start with the task and evidence

Identify the requested result, the authoritative draft or proof source, and the revision under review. Read relevant definitions, notation, and dependencies before proposing a change. Preserve collaborators’ work.

| Request | Expected work |
| --- | --- |
| Explore a conjecture | State the target precisely. Test small and boundary cases. Prove any deductions and identify the remaining gap. |
| Review a proof | Locate each issue by theorem, page, or source line. Give the failing inference, its consequence, and a repair when possible. Leave the manuscript unchanged unless edits are requested. |
| Draft or revise | Preserve the clearest approved argument. Explain changes in hypotheses or strength. Trace them through dependent results, examples, figures, citations, and computations. |
| Check originality | Read the closest primary sources. Compare the exact hypotheses and conclusions, including short deductions. Identify what remains unverified. |
| Publish | Follow the requested branch, PDF policy, and commit plan. Distinguish a local commit, a remote push, a pull request, and a merge. |

## Protect the mathematical claim

Check quantifier order, parameter dependence, shared witnesses, exceptional cases, and the hypotheses of every imported theorem. If an argument fails, state the strongest conclusion still justified. Flag a proposed weakening explicitly. A failed proof alone does not disprove a statement.

For an exhaustive computation, explain the reduction to a finite problem, prove that the cases cover it, and give the inputs and commands for checking the result. Label numerical evidence, conjectures, conditional statements, and partial formalizations accurately.

## Verify and report

Run the relevant checks. For this guide, check all local links, Markdown examples, and the full diff. For a paper, compile from the proposed sources and inspect affected pages. After an authorized push, verify the target branch, remote commit, and actual files.

Report the result, its evidence, any change in mathematical strength, and what remains unresolved. Name failed, pending, and unrun checks when they matter. State exactly what was delivered and where.

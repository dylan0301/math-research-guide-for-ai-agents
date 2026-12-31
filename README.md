# Mathematics research guide

Use this guide to write a paper, check a proof, or maintain the GitHub repository behind a result. The rules are defaults. Follow the project’s mathematical conventions, coauthor agreements, and submission requirements.

| Task | Start here |
| --- | --- |
| Draft a paper or add a generalization | [Manuscript rules 1–8](mathematics-manuscript-rules.md#1-decide-what-the-paper-proves) |
| Explain a difficult proof or design a figure | [Manuscript rules 9–13](mathematics-manuscript-rules.md#3-write-proofs-a-reader-can-reconstruct) |
| Referee a result, check novelty, or revise a draft | [Manuscript rules 14–20](mathematics-manuscript-rules.md#4-check-correctness-and-credit) |
| Organize sources, computations, and historical notes | [Repository rules 1–12](mathematics-repository-rules.md#1-before-editing) |
| Rebuild, publish, and verify a revision | [Repository rules 13–20](mathematics-repository-rules.md#4-build-and-verification) |
| Write formulas in a GitHub README or proof note | [Markdown rules 21–28 and examples](mathematics-repository-rules.md#6-mathematics-in-github-markdown) |

## Example of a proof revision

Suppose a proof gives a constant $C_r$ for each number of colors $r$, while the abstract claims a single constant $C$ works for every $r$.

1. Identify where the proof chooses the constant. Check whether that choice depends on $r$.
2. If the dependence remains, state that for every $r$ there exists a constant $C_r$. Flag any corollary that needs the uniform bound.
3. Update the abstract, theorem, examples, and README consistently. Record the uniform version as an open question only after checking the literature.
4. Rebuild the manuscript and inspect the changed pages. If publishing, verify the source and PDF on the intended branch.

## Reuse in another project

Copy the two rule files into the project or link to a specific revision. For example, if both files are in the repository root, the following can go in its `AGENTS.md`.

```markdown
Read mathematics-manuscript-rules.md before drafting or reviewing proofs.
Read mathematics-repository-rules.md before editing the repository.
Use its Markdown conventions for .md files. Keep the paper's LaTeX conventions for .tex files.
Follow the project's build commands, PDF policy, and publication instructions.
```

Record the main TeX file, build command, verification command, and PDF path alongside those instructions.

# Mathematics research guide for AI agents

**AI agents should start with [AGENTS.md](AGENTS.md).** It explains how to handle a research question, review a proof, revise a manuscript, and verify a GitHub update. Use the two rule files below for the details of each task.

| Task | Start here |
| --- | --- |
| Draft a paper or add a generalization | [Manuscript rules 1–8](mathematics-manuscript-rules.md#1-decide-what-the-paper-proves) |
| Explain a difficult proof or design a figure | [Manuscript rules 9–13](mathematics-manuscript-rules.md#3-write-proofs-a-reader-can-reconstruct) |
| Referee a result, check novelty, or revise a draft | [Manuscript rules 14–20](mathematics-manuscript-rules.md#4-check-correctness-and-credit) |
| Organize sources, computations, and historical notes | [Repository rules 1–12](mathematics-repository-rules.md#1-before-editing) |
| Rebuild, publish, and verify a revision | [Repository rules 13–20](mathematics-repository-rules.md#4-build-and-verification) |
| Write formulas in a GitHub README or proof note | [Markdown rules 21–28 and examples](mathematics-repository-rules.md#6-mathematics-in-github-markdown) |

## Use the guide with another research project

For a single task, give the agent access to this repository and the target project. A review request might read as follows.

> Read the AI agent guide and both rule files. Review Lemma 4.2 in the current draft. Check whether the same witness satisfies both inequalities and trace every use of the lemma. Report the strongest justified statement, any gap, and a proposed repair. Leave the files unchanged.

For repeated use, copy `AGENTS.md`, `mathematics-manuscript-rules.md`, and `mathematics-repository-rules.md` into the project root. If the project already has an `AGENTS.md`, keep it and incorporate the relevant instructions. Adjust relative links if the files move.

Record the main TeX file, verification commands, PDF policy, and publication procedure in the project’s own instructions. Pin the guide to a specific commit when a collaboration needs a stable version.

## Example of a proof gap

A paper claims that for every coloring there is a common scale at which both prescribed configurations occur. The proof finds the first at a scale $s$ and the second at a scale $t$. It never establishes $s=t$ or finds a different scale that works for both.

- **During a review**, identify the missing common scale, locate the dependent corollaries, and report that the proof gives separate existence statements. The original claim may still be true.
- **During a revision**, try to prove that a common scale exists. If the gap persists, flag the change in strength before proposing a weaker theorem. Check the abstract, dependent results, and examples against what is proved.
- **When publishing an agreed revision**, build the paper from the revised sources, inspect the affected pages, and verify the files at the remote commit.

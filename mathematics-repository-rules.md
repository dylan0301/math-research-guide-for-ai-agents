# GitHub repository rules for AI agents working on mathematics manuscripts

Use these rules when you maintain a mathematics research repository. Start with [the agent instructions](AGENTS.md). When a change affects the paper, also apply [the manuscript rules](mathematics-manuscript-rules.md).

A reader should be able to find the current paper, rebuild it, and identify the evidence behind each computational claim. A collaborator should be able to identify the exact revision reviewed and published.

## 1. Before editing

1. **Identify the starting revision.** Read the applicable `AGENTS.md`, README, build instructions, and workflows. Check the repository, branch, remote commit, and local changes. Preserve collaborators’ work.
2. **Establish the scope.** Follow the current request for files, branch, commit grouping, PDF delivery, and publication. A request for a review or sample PDF leaves GitHub unchanged.
3. **Find the active manuscript.** Trace the main TeX file through its chapters, macros, bibliography, and figures. Check which PDF the README links to and whether it matches the intended revision.
4. **Check the starting build when practical.** Record existing failures so the final report can distinguish them from regressions introduced by the revision.

## 2. Repository structure

5. **Preserve a working layout.** For a new long paper, use a main TeX file, one file per substantial section or chapter, shared macros, a bibliography, and a figures directory. Add directories for computations, data, or reports as needed.
6. **Write the README for a first-time reader.** Link the current PDF or explain how to obtain it. Identify the main source, summarize the result and its scope, list dependencies, and give the exact build and verification commands with output paths.
7. **Maintain one authoritative source for each result.** Generate shortened versions from shared sources when practical. Isolate venue-specific formatting and document deliberate differences between full and submitted versions.
8. **Preserve research history.** Distinguish dated reports, superseded proofs, and earlier computations from active material. Identify the revision each report reviewed. Check dependencies before removing files. Preserve historical reports as written.

### Example layout for a new paper

Keep an existing project’s conventions. Create only the files and directories the paper needs.

| Path | Purpose |
| --- | --- |
| `README.md` | Current result, PDF link, dependencies, and build instructions |
| `AGENTS.md` | Project instructions for AI-assisted work |
| `main.tex` | Manuscript entry point |
| `main.pdf` | Compiled paper when the project tracks it |
| `preamble.tex` | Packages and formatting |
| `macros.tex` | Mathematical notation |
| `chapters/` | Individual sections or chapters |
| `figures/` | Editable drawings and generators |
| `references.bib` | Bibliography |
| `verification/` | Checkers and certificates |
| `data/` | Mathematical input data |
| `reports/` | Dated research notes and reviews |
| `Makefile` | Build and verification commands |
| `.github/workflows/` | Automated checks |
| `.gitignore` | Temporary files excluded from Git |

## 3. Mathematical consistency

9. **Keep the diff focused.** Avoid unrelated reformatting and mass renaming. Use stable LaTeX labels and cross-references instead of hard-coded theorem numbers.
10. **Trace changes through the paper.** When a hypothesis, bound, or proof changes, inspect dependent lemmas, the abstract, examples, captions, tables, README, and supporting code. Update affected items within scope and flag any remaining inconsistency.
11. **Keep figures editable.** Retain sources or generators and document how to regenerate the included files. Check the rendered figures against the proof. A coordinate check should test the coordinates the drawing actually uses.
12. **Make computational claims reproducible.** Link each computer-assisted result to its inputs, code, command, expected output, and verifier where applicable. Provide independently checkable certificates whenever practical. Explain the mathematical reduction and what the check establishes. Disclose unfinished formalization.

### Example of a changed hypothesis

Suppose a lemma now requires a consecutive ordering of vertex groups. Check every invocation, including any corollary still claiming an arbitrary ordering. Inspect the orderings used by examples and verification scripts. Correct the current README if it describes the stronger claim. Leave the earlier review report tied to its original commit.

## 4. Build and verification

13. **Build from a clean copy of the proposed revision.** Use only repository files and documented dependencies. Run the required figure generators, TeX engine, and bibliography tool. Check missing assets, unresolved references and citations, duplicate labels, and layout warnings.
14. **Inspect the compiled PDF.** Review changed pages, affected page breaks, displays, captions, and figures at reading size. Check the title, abstract, theorem statements, and bibliography against the intended revision.
15. **Apply the project’s PDF policy.** When the PDF is tracked, regenerate it from the final sources and normally commit both together. If asked for a local PDF only, leave it out of the push. Exclude temporary build files.
16. **Run relevant checks.** Use the same documented build and verification commands locally and in GitHub Actions where practical. For a new project, consider `make pdf` and `make check`. Report compilation, computational verification, and mathematical review separately.

## 5. Commits and GitHub publication

17. **Review the staged diff.** Check substantive source edits, added assets, PDF updates, and deletions. Exclude credentials and private notes. Group changes by mathematical purpose unless a different commit plan was requested. Write commit messages that describe the mathematical change.
18. **Follow the requested workflow.** Treat pushing a branch, opening a pull request, and merging it as separate actions. If the remote advances, inspect incoming changes and revalidate the combined revision. Preserve shared history. Do not force-push or delete branches without explicit authorization.
19. **Verify publication independently.** Read the remote branch after pushing. Confirm the expected commit and substantive TeX changes. Compare the tracked PDF on GitHub with the validated local copy. Check CI for that revision and the pull request’s base, head, and status. After merging, inspect the target branch, allowing for a new merge or squash commit.
20. **Report the verified result.** Give the branch, commit link, pull request or merge status, mathematical changes, added or modified files and deletions, PDF location and page count where applicable, and checks completed. Identify failed, pending, or unrun checks. If publication failed, state exactly what remains local.

## 6. Mathematics in GitHub Markdown

Apply these conventions to Markdown files intended for GitHub, including the README, proof notes, and reports. Keep the manuscript’s LaTeX conventions in `.tex` files. These rules come from the [historical repository style guide](https://github.com/dylan0301/hexagon-cover-database/blob/ea98b90bfefff15b500b6172b6aa3679ec9bd2ac/AGENTS.md#L109-L134).

21. **Use dollar delimiters.** Write `$x\in S$` inline. For a display, put each `$$` on its own line. Avoid `\(...\)` and `\[...\]`. Keep the body of a simple display on one source line when practical.
22. **Use upright names for custom operators.** Write `\mathrm{conv}(S)` and `\mathrm{dist}(x,S)`. Avoid `\operatorname{...}`. Keep standard commands such as `\sin`, `\log`, `\sup`, and `\max`.
23. **Use bars for cardinality.** Write `\lvert S\rvert` for a named set. For a set given by a condition, use the form below. Avoid hash notation such as `\#S` or `#{...}`.
24. **Omit explicit thin spaces.** Avoid `\,`. Use ordinary source spaces where needed to separate tokens.
25. **Pair scalable delimiters correctly.** Write `\left\{ ... \right\}` or `\left\lbrace ... \right\rbrace`. A bare grouping brace in `\left{` or `\right}` cannot serve as the delimiter.
26. **Put conditions in subscripts.** Write `\max_{x\in S} f(x)`. Use `\substack{...}` with `\\` for several conditions under `\sup`, `\inf`, `\min`, or `\max`. Keep `&` out of the operator’s conditions. It can still align equations in an outer `aligned` environment.
27. **Keep research notes navigable.** Use concise prose and relative links to existing files. For a proof index, list each file or package in a Markdown table with a status column. Preserve the status recorded in the source.
28. **Check the rendered Markdown.** Review changed formulas in GitHub’s preview when available. Check for unmatched dollars, missing delimiters, obsolete syntax, broken links, and unintended changes to the mathematics. Exclude literal examples in code spans and code fences from mechanical replacements. Review the complete diff.

### Copyable Markdown examples

The fences below show the source. Omit them when inserting the formulas into a proof note.

```markdown
Let $H=\mathrm{conv}(S)$ and suppose $S$ is finite.

$$
N_+=\left\lvert \left\lbrace i\in I : A_i+B_i>1 \right\rbrace \right\rvert.
$$

$$
M=\sup_{\substack{0\le t\le 1\\ A(t)\ge a}} F(t).
$$
```

The [original rendering fixes](https://github.com/dylan0301/hexagon-cover-database/blob/main/prompts/archive/2026-06/20260612fixes.txt#L18-L56) illustrate why the conditions and braces matter. A [later display edit](https://github.com/dylan0301/hexagon-cover-database/commit/c29257b48325b01e214b6d497ca3035fd87dc535) illustrates the single-line convention for simple formulas.

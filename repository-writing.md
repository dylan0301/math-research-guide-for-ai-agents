# Rules for writing in a mathematics repository

## Before editing

Read the project instructions, check the branch and revision, and preserve local work. Identify the [active sources](repository-structure.md#find-the-active-sources). Keep the diff focused and use stable labels, existing macros, and relative links.

## README and research notes

- **README.** State the result and its scope. Link the paper and give the entry point, dependencies, build and verification commands, and output paths.
- **Proof notes.** Give the claim, hypotheses, proof status, and supporting argument or certificate. In an index, link to each source and preserve its status.
- **Research reports.** Record the date and starting revision, what changed, what failed and why, and the next open step. For computations, include inputs, commands, expected results, and the scope of the check.

## Mathematics in GitHub Markdown

Apply these defaults in Markdown. Keep the paper’s LaTeX conventions in TeX files. Exclude literal code examples from mechanical replacements.

| Purpose | Use | Avoid |
| --- | --- | --- |
| Inline math | `$x\in S$` | `\(...\)` |
| Display math | `$$` on separate lines around the formula | `\[...\]` |
| Named operators | `\mathrm{conv}(S)`, standard `\sin` and `\max` | `\operatorname{conv}` |
| Cardinality | `\lvert S\rvert` | `\#S` |
| Spacing | Normal math spacing | `\,` |
| Scalable braces | `\left\lbrace ... \right\rbrace` | `\left{ ... \right}` |
| Operator conditions | Subscripts and `\substack` under `\sup`, `\inf`, `\min`, or `\max` | An alignment marker `&` in the conditions |

Keep simple displays on one source line between the delimiters. Use `\\` to separate conditions in `\substack`. Check for unmatched dollars and missing delimiters. Inspect the GitHub preview when available.

```markdown
$$
N_+=\left\lvert \left\lbrace i\in I : A_i+B_i>1 \right\rbrace \right\rvert.
$$

$$
M=\sup_{\substack{0\le t\le 1\\ A(t)\ge a}} F(t).
$$
```

## Checks for each change

Follow the project’s requirements and combine the relevant rows.

| Change | Checks |
| --- | --- |
| Markdown only | Review the diff, relative links, and rendered formulas. |
| Manuscript or figures | Build each affected edition. Check logs, references, and citations. Inspect page breaks and figure labels at reading size. Check monochrome legibility, coordinates, and boundary styles. |
| Formula, construction, or verifier | Test the relevant identities, inequalities, and admissibility conditions. Distinguish proof certificates from regression tests. Provide an independent verifier when feasible. |
| Release or build system | Rebuild from a clean checkout using documented dependencies. Compare distributed files with the validated outputs. |

Test the mathematical conditions directly. Avoid checks tied to exact prose or theorem numbers.

## Commits and GitHub publication

- **Publish only as requested.** Inspect the staged diff. Exclude private material and temporary files. Group changes by purpose, describe the mathematical change, and follow the PDF policy. When tracking a PDF, regenerate it from the final sources and normally commit both together. If the remote advances, integrate and recheck. Never force-push or delete branches without explicit authorization.
- **Verify the destination.** Confirm the remote branch and commit. Compare changed files and any tracked PDF against the validated copies. Check CI for that revision. Report the commit link, actual pull request or merge state, and material checks still pending or failed. After merging, verify the target branch.

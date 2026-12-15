# Text transformations in LaTeX

Two standalone documents use LaTeX3 token lists to transform a sentence and typeset the intermediate results. One applies three edits in sequence. The other generates three alternatives at each step and chooses the longest. Both run entirely in pdfLaTeX without shell escape or external scripts.

## Build the examples

Use a current TeX Live installation with `latexmk`, `geometry`, `array`, `longtable` and `xcolor`. Run these commands from the repository root.

```sh
latexmk -pdf -halt-on-error self-evolving-latex-engine.tex
latexmk -pdf -halt-on-error emergent-latex-evolution-engine.tex
```

Each source produces a one-page PDF with the same base name. The [build workflow](.github/workflows/verify.yml) compiles both on every push and pull request. In Overleaf, select either source as the main document and use pdfLaTeX.

## Sequential edits

[Source · self-evolving-latex-engine.tex](self-evolving-latex-engine.tex)

The default input is `The system processes data efficiently`. Each row becomes the input to the next edit.

| Step | Result |
| --- | --- |
| Replace `system` and `data` | `The construct processes signal efficiently` |
| Capitalize lowercase `the` and append a marker | `The construct processes signal efficiently [expanded]` |
| Reverse the tokens and prepend a marker | `[CHAOS] ]dednapxe[ yltneiciffe langis sessecorp tcurtsnoc ehT` |

Change `\sample` to try another sentence. Matching is case-sensitive and can occur inside words. The initial `The` survives the second step because its first letter is already uppercase.

## Candidate selection

[Source · emergent-latex-evolution-engine.tex](emergent-latex-evolution-engine.tex)

Each sentence in `\EvolutionMatrix` starts a four-step run. At each step, all three rules operate on the same input.

| Candidate | Rule |
| --- | --- |
| A | Replace `system` with `construct` and `data` with `signal`. |
| B | Reverse the tokens and prepend `[ALT]` and a space. |
| C | Replace `the` with `THE` and append a space and `[exp]`. |

The longest token list advances. A tie goes to the rightmost candidate. B and C always add the same length, so B cannot win with these rules.

The second example, `A system models a system within a system`, shows why the winner can change. A gains nine letters across three replacements and wins the first step. No `system` remains, so C wins the next three steps.

Use plain text, escape LaTeX special characters and wrap any sentence containing commas in braces inside `\EvolutionMatrix`.

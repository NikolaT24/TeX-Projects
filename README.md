# Text transformations in LaTeX

Two standalone documents use LaTeX3 token lists to transform text and print each intermediate result. Both examples run in pdfLaTeX with no external scripts or shell escape.

## Build

Use a current TeX Live installation with `geometry`, `array`, `longtable` and `xcolor`. From the repository root, run

```sh
latexmk -pdf -halt-on-error self-evolving-latex-engine.tex
latexmk -pdf -halt-on-error emergent-latex-evolution-engine.tex
```

Each example produces a one-page PDF with the same base name. You can also compile either source twice with pdfLaTeX, or choose it as the main document in Overleaf.

## [Sequential transformations](self-evolving-latex-engine.tex)

Change `\sample` to try a different sentence. The three rows show the same text after successive edits. For the input `the system processes data` the output is

```text
the construct processes signal
THE construct processes signal [expanded]
[CHAOS] ]dednapxe[ langis sessecorp tcurtsnoc EHT
```

Substitutions match exact, case-sensitive token sequences, including inside words. The default example begins with `The`, which stays capitalized.

## [Candidate selection](emergent-latex-evolution-engine.tex)

Edit the comma-separated inputs to `\EvolutionMatrix`. Each input starts a separate four-step run. All three candidates receive the same input at each step.

| Candidate | Transformation |
| --- | --- |
| A | Replace `system` with `construct` and `data` with `signal`. |
| B | Reverse the tokens and prepend `[ALT]`. |
| C | Replace `the` with `THE` and append `[exp]`. |

The longest token list becomes the next input. Ties favor the rightmost candidate. B and C add equally long markers, so B cannot win under this rule. The second example uses `system` three times, giving A a nine-letter gain and a first-step win. C wins the next step.

Use plain text for the examples. Escape LaTeX special characters and enclose a sentence containing commas in braces inside the input list.

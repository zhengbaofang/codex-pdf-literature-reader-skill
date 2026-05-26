---
name: pdf-literature-reader
description: High-accuracy academic PDF literature reading and note generation. Use when Codex is asked to read, summarize, compare, translate, extract, audit, or create Markdown/Obsidian notes from academic papers, PDFs, preprints, journal articles, theses, technical reports, or folders of literature, especially when formulas, tables, figures, algorithms, implementation details, or no-information-loss accuracy matter.
---

# PDF Literature Reader

## Principle

Prioritize faithful literature understanding over speed. Aim for no major information loss, but never hide uncertainty: if parsing, OCR, formulas, tables, figures, page order, or captions are uncertain, record that explicitly and verify from the PDF when possible.

Match the user's language for the final notes unless they request otherwise.

## Parser Policy

Use OpenDataLoader PDF as the preferred parser for academic papers. Before parsing any paper, verify that it is available. If it is missing, install it when the current task allows dependency setup or after the user approves installation. Do not silently skip to a lower-quality parser before this check.

### 1. Detect

```powershell
opendataloader-pdf --help
conda run -n base opendataloader-pdf --help
python -m pip show opendataloader-pdf
```

If the Python package is installed but the `opendataloader-pdf` command is not on PATH, locate the Python or conda `Scripts` directory and run the executable directly, or use `conda run` for that environment.

Also check Java, because OpenDataLoader PDF uses a Java CLI internally:

```powershell
java -version
```

Java 11 or newer is required. If Java is missing or too old, report that before falling back.

### 2. Install If Missing

Use the current Python environment unless the user specified a conda environment:

```powershell
python -m pip install opendataloader-pdf
```

Conda example:

```powershell
conda run -n base python -m pip install opendataloader-pdf
```

After installation, rerun:

```powershell
opendataloader-pdf --help
```

If installation fails because Python, pip, network, permissions, or Java are unavailable, tell the user exactly which check failed and ask whether to use a fallback parser.

### 3. Parse

Preferred command:

```powershell
opendataloader-pdf <input-path> -o <output-dir> -f markdown,json --reading-order xycut --table-method cluster --image-output external --threads 1
```

Conda fallback:

```powershell
conda run -n base opendataloader-pdf <input-path> -o <output-dir> -f markdown,json --reading-order xycut --table-method cluster --image-output external --threads 1
```

If OpenDataLoader PDF remains unavailable or fails after the detection/install step, report the failure before switching to another parser. Use a second parser, OCR, or direct PDF inspection for damaged equations, tables, figures, appendices, or reading order. Use plain `pdftotext` only as a fallback, not as the primary parser for two-column, equation-heavy, table-heavy, or figure-heavy papers.

If parsing one paper takes more than 5 minutes or appears stuck, terminate it if possible and tell the user what failed.

## Before Reading

1. List the PDFs to be read.
2. Record filename, title, authors, year, venue, and page count when available.
3. If the user wants Markdown/Obsidian output and did not provide a vault path and target folder, ask before writing.
4. If the user provides an example note, inspect its structure and imitate headings, tables, depth, and style.
5. For many papers, process in batches and report progress after each paper.

## Per-Paper Workflow

For each paper, complete these steps before moving to the next paper.

### 1. Parse

Generate Markdown and JSON extraction artifacts in a per-paper output folder. Keep artifacts separate and do not overwrite previous papers.

Check for:

- missing pages
- broken reading order
- two-column text interleaving
- corrupted equations
- table damage
- figure caption loss
- algorithm block loss
- appendix omission

If extraction artifacts look damaged, use a second parser or inspect relevant PDF pages directly.

### 2. First Read

Build a structured inventory:

- research problem and motivation
- assumptions and scope
- notation and definitions
- governing equations and derivations
- algorithms, pseudocode, initialization, stopping criteria
- convergence or correctness claims
- numerical examples and datasets
- tables and figures with their main messages
- limitations, failure cases, caveats
- appendices and supplementary derivations
- implementation details and parameter choices

### 3. Immediate Feedback

After each paper, send a short progress update:

- parsing status
- main contribution
- key equations or algorithms found
- uncertain or damaged extraction regions
- whether a second verification pass is needed

### 4. Second Read

Reread the paper from start to finish using parsed Markdown/JSON and the PDF when needed. Compare the inventory against the paper section by section.

Use this coverage checklist:

- Abstract
- Introduction
- Related work
- Theory / formulation
- Methods / algorithms
- Results / examples
- Discussion
- Limitations
- Conclusion
- Appendices
- Tables
- Figures and captions
- References central to the method

Mark any missing or uncertain item before drafting final notes.

## Cross-Paper Workflow

After all individual papers are verified:

1. Align notation across papers and explicitly note incompatible notation.
2. Distinguish proven guarantees from empirical observations.
3. Compare assumptions, domains of validity, strengths, and failure modes.
4. Identify which equations and algorithms are implementation-ready.
5. Preserve differences between similar concepts such as positive flash, negative flash, negative phase fractions, and negative feed compositions.
6. Record unresolved disagreements or ambiguities rather than smoothing them away.

## Writing Notes

For implementation-oriented literature notes, include:

- title
- table of contents
- literature map
- paper-by-paper summary
- notation table
- theoretical derivation
- key formulas
- algorithm flow and pseudocode
- implementation checklist
- numerical examples and reported performance
- limitations and uncertainty log
- cross-paper comparison
- references

When writing Obsidian notes:

- use Markdown headings and internal table-of-contents links if matching the user's example
- preserve formulas in LaTeX blocks
- keep tables readable in Markdown
- include necessary images/figures when they explain algorithms, failure modes, or results
- save only after the user has provided the vault path and target folder, unless already explicit
- after saving, verify the file exists and image links resolve

## Accuracy Rules

- Do not silently repair unreadable formulas. If a formula is inferred, label it as inferred and explain the basis.
- Do not omit assumptions, limitations, negative results, failed cases, or edge cases.
- Do not merge distinct algorithms unless the papers explicitly show equivalence.
- Do not claim global convergence, robustness, or correctness unless the paper proves it under stated assumptions.
- Keep equation signs, denominators, indices, summation ranges, and reference phases explicit.
- Preserve algorithm inputs, outputs, initialization, loop variables, step-size rules, stopping criteria, and failure modes.
- Prefer exact equations and pseudocode over vague prose when the user wants implementation details.
- Use page or section references when feasible.
- Maintain an uncertainty log for damaged extraction, ambiguous formulas, missing tables, or unclear figure references.

## Final Audit

Before final delivery or saving:

1. Reread the final Markdown from top to bottom.
2. Compare it against the per-paper inventories.
3. Recheck formulas for signs, denominators, indices, summation ranges, and broken LaTeX.
4. Recheck algorithms for complete inputs, outputs, iteration steps, stopping criteria, and failure modes.
5. Confirm tables render and no major figure/table/appendix was omitted.
6. Confirm uncertainties are listed rather than hidden.
7. If saved to disk, verify the output file exists, is nonzero, and image links resolve.

If the audit reveals a serious gap, fix it before responding. If the gap cannot be fixed without manual inspection or more time, tell the user exactly what remains uncertain.

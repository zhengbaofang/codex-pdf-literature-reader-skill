# Codex PDF Literature Reader Skill

A reusable Codex skill for high-accuracy academic PDF reading, paper comparison, and Markdown/Obsidian literature notes.

It is designed for papers where formulas, tables, figures, algorithms, appendices, and implementation details matter. The skill makes Codex prefer OpenDataLoader PDF, perform a second verification pass, report damaged extraction regions, and keep an uncertainty log instead of hiding parsing problems.

## Install

Clone this repository, then copy the skill folder into your Codex skills directory.

PowerShell:

```powershell
git clone https://github.com/<owner>/codex-pdf-literature-reader-skill.git
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force ".\codex-pdf-literature-reader-skill\skills\pdf-literature-reader" "$env:USERPROFILE\.codex\skills\pdf-literature-reader"
```

macOS/Linux:

```bash
git clone https://github.com/<owner>/codex-pdf-literature-reader-skill.git
mkdir -p ~/.codex/skills
cp -R codex-pdf-literature-reader-skill/skills/pdf-literature-reader ~/.codex/skills/
```

Restart Codex after installation so the skill appears in the available skills list.

## Optional Parser Setup

The skill prefers OpenDataLoader PDF when available.

```bash
pip install opendataloader-pdf
opendataloader-pdf --help
```

OpenDataLoader PDF may require Java 11 or newer. If you use Anaconda, installing the package into a conda environment is also fine; the skill will try both `opendataloader-pdf` and `conda run -n base opendataloader-pdf`.

## Example Prompts

```text
Read the PDFs in this folder carefully. Extract formulas, algorithms, tables, figures, and implementation details. Save a verified Obsidian note to F:\obsidian-vault\01-文献调研.
```

```text
Compare these three papers. Preserve notation differences, convergence claims, limitations, and pseudocode. Tell me after each paper if extraction was damaged.
```

```text
Audit the Markdown note you generated against the original PDFs. Check formulas, figure coverage, missing appendices, and uncertain parser output.
```

More examples are in [examples/example-prompts.md](examples/example-prompts.md).

## What This Skill Enforces

- Parse with OpenDataLoader PDF when available.
- Stop and report if a parse appears stuck.
- Read each paper twice before final synthesis.
- Preserve formulas, algorithm flow, tables, figures, assumptions, limitations, and failure cases.
- Distinguish proven claims from empirical observations.
- Keep an uncertainty log for damaged extraction or ambiguous formulas.
- Verify the final Markdown and Obsidian image links before reporting completion.

## License

MIT

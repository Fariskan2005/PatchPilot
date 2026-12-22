# PatchPilot — Software Change Impact Analyzer

A local-first web app for comparing Git revisions, listing changed files, estimating downstream dependency impact, and exporting a JSON report.

## Requirements
- Python 3.9+
- Git installed and available on PATH
- A local Git repository to analyze

No third-party Python packages are needed.

## Run
1. Extract the ZIP.
2. Open a terminal in the `patchpilot` folder.
3. Run `python app.py`.
4. Open http://127.0.0.1:8000.
5. Enter the absolute path to a local Git repository.
6. Select base and target revisions (defaults: `HEAD~1` and `HEAD`).
7. Click **Analyze changes**. Use **Export JSON** to save the report.

For a repository with one commit, set the base revision to an earlier valid commit if available. If the revision comparison is empty, the app checks tracked working-tree changes against `HEAD`.

## Features
- Git revision comparison and working-tree fallback
- Changed-file and added/deleted-line summary
- Heuristic import dependency graph for Python, JavaScript/TypeScript, Java, Go, Ruby, PHP and C#
- Recursive downstream dependent-file discovery
- Low/Medium/High risk labels and impact score
- JSON report export
- Local-only server bound to 127.0.0.1

## Limitations
Dependency resolution is heuristic, not compiler-grade. Aliases, dynamic imports, generated code, package resolution and build-system details may be missed. The score is a prioritization aid, not a probability or proof. Review the diff and run the project's tests, linters and security checks before merging.

## Safety
The server binds only to localhost. Do not expose it to a public network without authentication and security controls.

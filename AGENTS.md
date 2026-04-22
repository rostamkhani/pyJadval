# AGENTS.md

This file provides guidance for coding agents working in this repository.

## Repository overview

- Project: `pyJadval`
- Language: Python
- Package: `pyjadval`
- Purpose: Display pandas DataFrame data in interactive table/grid views for notebooks.

## Key paths

- `pyjadval/AGGrid.py`: Main runtime implementation.
- `pyjadval/__init__.py`: Package exports.
- `setup.py`: Packaging metadata.
- `README.rst`: Usage and installation docs.
- `build/` and `dist/`: Generated artifacts (do not manually edit unless explicitly required).

## Local setup

Use a virtual environment and install editable dependencies when needed:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -e .
```

## Validation

There is no dedicated test suite currently in this repository. When making changes:

1. Run import smoke checks:
   - `python -c "import pyjadval; from pyjadval.AGGrid import print2"`
2. If docs or API behavior changed, update `README.rst` examples accordingly.
3. Avoid changing packaging metadata unless required by the task.

## Contribution notes for agents

- Prefer minimal, targeted edits.
- Keep public API compatibility unless the task explicitly calls for a breaking change.
- Do not edit files under `build/` as source-of-truth changes; update `pyjadval/` sources instead.
- If adding dependencies, use the latest stable version and justify why it is needed.

## User note

`سیب`

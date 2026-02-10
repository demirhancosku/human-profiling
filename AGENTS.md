# Repository Guidelines

## Project Structure & Module Organization

This repository is a Markdown-based “Human Profiling System” spec for an AI chatbot.

- `README.md`: high-level overview and directory map.
- `profile_schema.md`: canonical profile data model and fields.
- `conversation_strategy.md`: how the chatbot should ask/sequence questions.
- `signal_detection.md`: rules for detecting signals/keywords from conversation.
- `topics/`: the 16 main profiling dimensions, each in `topics/NN_topic_slug/_overview.md`.

When adding a new topic/dimension, follow the existing numbering + `snake_case` naming pattern and update `README.md` to keep the list and folder map accurate.

## Build, Test, and Development Commands

There is no build system in this repo (docs-only). Useful local checks:

- `rg "search term"`: search terminology across all docs.
- `find topics -name _overview.md | sort`: verify topic coverage/order.
- Optional (if installed): `markdownlint "**/*.md"` or `prettier --check .` to catch formatting issues.

## Coding Style & Naming Conventions

- Markdown: GitHub-flavored Markdown, ATX headings (`#`, `##`), fenced code blocks for formulas/examples.
- Filenames/dirs: `snake_case`; topic folders start with a two-digit prefix (e.g., `topics/04_baglanma/`).
- Terminology: keep domain terms consistent with existing docs (e.g., “Profile Score”, “Anahtar Kelimeler”).


# vcs-gen

> [!IMPORTANT]
> **This repository was archived on 2026-12-22.** It was an AI experiment. It has no maintenance.
>
> Do not install `vcs-gen` from PyPI. This project was not published there.

A tool with no runtime dependencies that composes `.gitignore` files from GitHub template repositories, local directories, archives, local files, and literal text. It processes the arguments from left to right.

The `gitattributes` domain reads only `*.gitignore` templates. Use it only with `--include-text` and `--include-local-file`.

## Use from a clone

```bash
uv run vcs-gen gitignore search python
uv run vcs-gen gitignore generate Python macOS --dry-run
uv run vcs-gen gitignore generate Python macOS --output .gitignore
```

Run `uv run vcs-gen gitignore generate --help` to see all options.

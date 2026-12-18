# AGENTS.md

Guidance for AI coding agents in this checkout.

## Formatting and linting

- **Format after editing.**
  Run `nix fmt` at the repository root after any edit.
  The root flake (`flake.nix`, treefmt-nix via flake-parts) runs every formatter in one pass and is the single source of truth for formatter scope and exclusions; see its comments before changing either.
  ESLint, Prettier and the sentences-per-line plugin come from the shared course flake (the `md-format` input in `flake.nix`), built hermetically in Nix.
  No `pnpm install` or workspace build is needed before `nix fmt`.
  The devShell provides Node 26, the treefmt wrapper and `inno-md-lint`.
  It also runs the shared `md-shell-hook` script from the course flake's md-format module, which maintains the editor-package symlinks in `.vscode/eslint/` (generated ESLint config, Prettier config and `node_modules` from the Nix store) so the VS Code ESLint extension finds the pinned tools for diagnostics.
  Tool versions are pinned centrally by the course flake's `md-tools/pnpm-lock.yaml`, so bump them there rather than in this repo.
  For Markdown the pipeline order is ESLint sentences-per-line fix, then Prettier, then ESLint check.
  Editor format-on-save runs the same treefmt pipeline through the treefmt VS Code extension (`.vscode/settings.json`).
  Run `nix develop --command lychee --offline .` after any Markdown edit.
  Prose is one sentence per line; Prettier with `proseWrap: "preserve"` owns tables, lists and emphasis (see `prettier.config.mjs`).
  Backlog files (`backlog/**`), `TODO.md` and `handoff.md` are excluded from formatting and link checking in `flake.nix` and `lychee.toml`.

<!-- BACKLOG.MD GUIDELINES START -->
<!-- backlog.md-instructions-version: 1.57.4 -->

## Backlog.md

This project tracks work, plans, documents, and decisions with Backlog.md.
Before searching, creating, planning, implementing, or finishing tracked work, run `backlog agent-instructions` and read only the guide for your current step.
Change Backlog records exclusively through the `backlog` CLI (`backlog <command> --help`), not by editing files under `backlog/` directly.
<!-- BACKLOG.MD GUIDELINES END -->

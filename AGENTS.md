# WidgetHub Project Guide

This repository stores local WidgetHub YAML definitions for Moodle TinyMCE, plus a tracked copy of upstream example widgets from `jmulet/moodle-tiny_widgethub`.

## Central Profile And Tolaria Connection

Read Greg’s [Working With Me profile](/Users/gbird/Dropbox/github/codex-common-core/profiles/working-with-me-profile.md) for collaboration defaults before substantive work.

Follow the [central connection procedure](/Users/gbird/Dropbox/github/codex-common-core/docs/tolaria-agent-connection.md) and [vault registry](/Users/gbird/Dropbox/github/codex-common-core/docs/vault-registry.md) for the task-relevant KB routes. This contract applies before any Tolaria fallback described elsewhere in this file.

- Discover deferred tools in the complete callable-tool registry using `tolaria` or `mcp__tolaria__`; initially hidden tools are not unavailable. Codex needs no shell warm-up.
- Call `mcp__tolaria__list_vaults`, verify required vaults, then `mcp__tolaria__get_vault_context` with explicit vaultPath values. Use focused `search_notes` and `get_note` calls rather than broad ingestion.
- Only after genuine native discovery/call or required-vault failure, use registered filesystem sources and state the exact failed step and fallback. Empty search results or missing shell adapters do not establish native MCP failure. Continue where fallback is sufficient; preserve any stricter project-specific safety holds.
- The central profile governs collaboration defaults. This project’s specific current documentation governs its implementation, configuration, constraints and verification; surface material contradictions.

## Authority Order

1. Read this file first.
2. Read `README.MD` for widget conventions, layout, and known housekeeping findings.
3. Read `docs/project-context.md`, `docs/setup.md`, `docs/decisions.md`, and `docs/kb-notes.md` when migration, onboarding, or durable context matters.
4. Inspect the actual widget YAML before making changes; existing inserted Moodle content may depend on stable keys and selectors.

## Repository Shape

- `repository/` contains tracked upstream/sample WidgetHub widgets.
- `GB/` contains tracked Greg Bird local widgets.
- `ACBC/` and `MP/` may exist locally, but are currently ignored by `.gitignore` and are not part of a fresh clone unless migrated separately.
- `README.MD` uses an uppercase `.MD` extension.

## Working Safely

- Treat widget `key` values as durable once content may have been inserted into Moodle.
- Avoid broad selector changes unless re-editing behaviour has been checked in Moodle TinyMCE with WidgetHub.
- Prefer Mustache for simple templates and EJS only when loops, conditionals, or computed values are needed.
- Keep Bootstrap 4 and Bootstrap 5 data attributes together for interactive components when relevant.
- Avoid adding remote JavaScript, live service URLs, credentials, or client-sensitive content to widgets or docs.
- Do not silently normalise ignored/local-only files into tracked project state; ask first.

## Verification

There is no build system in this repository. For low-risk checks, parse YAML and inspect Git state:

```sh
git status --short --branch
git status --short --ignored
ruby -e 'require "yaml"; ARGV.each { |f| YAML.load_file(f) }; puts "YAML OK: #{ARGV.length} files"' repository/*.yml GB/*.yml ACBC/*.yml MP/*.{yml,yaml}
```

The Ruby command assumes the local-only `ACBC/` and `MP/` directories exist. If they are absent, adjust the file list. Final validation for authoring and re-editing behaviour should happen in Moodle TinyMCE with WidgetHub.

## One-Line Thread Bootstrap

If Greg starts with `Prime yourself from this repo's AGENTS.md and use Tolaria for deeper KB discovery, then briefly confirm and wait for my task.`, read this file, README and the named start sources; read the central working profile and verify the relevant Tolaria routes using the connection contract above. Briefly confirm the project context, key safety/verification defaults and KBs actually consulted. Name any exact failed step and fallback. Make no changes, run no operational workflows, and wait for the task.

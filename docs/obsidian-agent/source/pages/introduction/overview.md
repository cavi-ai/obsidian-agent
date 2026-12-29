# Obsidian Agent overview

Obsidian Agent is a portable set of grounded Obsidian workflows for agent hosts.
It gives Claude, Codex, Agy, OpenCode, OpenClaw, Hermes Agent, and
AgentSkills-compatible hosts one
canonical capability registry — vault synthesis, connection finding, note
hygiene, drafting, project tracking, and evidence-backed advisor passes — so the
same workflow behaves the same way on every host.

## What it is

The installer selects the entries marked `portable: true` in
`capabilities.json`. The Claude adapter also provides cloud dispatch, HTML
artifacts, scheduled routines and the research workbench. Session capture
lives in the Claude adapter itself.

## How it talks to a vault

Portable workflows use the official `obsidian` CLI. Skills marked
`enhancedBy: companion-bridge` can also use tools the host already exposes.
Preview and confirm edits, then reread the note. See [Vault safety](../guides/vault-safety.md).

## Independent of Companion for Claude

Obsidian Agent and [Companion for Claude](https://cavi-ai.xyz/docs/companion-for-claude)
are separate products that can be used together or apart. Companion is an in-vault
Obsidian plugin with an optional local MCP bridge. The Claude adapter's
research workbench needs that bridge to manage typed records. The portable
source digest compares plain notes using the CLI.

## Where to go next

- [Installation](installation.md) — install for your host.
- [Quickstart](quickstart.md) — enable the CLI and run your first workflow.
- [Command catalog](../reference/command-catalog.md) — every workflow, grouped.
- [Capability registry](../guides/capability-registry.md) — how the registry works.

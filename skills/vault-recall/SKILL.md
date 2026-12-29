---
name: vault-recall
description: Use from any repo to recall relevant notes, research, or clips from the shared Obsidian vault and propose domain relevance curation without a global MCP server.
---

# Vault recall

Pull relevant notes, research, and enriched clips from the shared Obsidian vault
into any project repo on demand — no global MCP server required.

**REQUIRED SUB-SKILL:** obsidian-agent:vault-grounding

## Progressive discovery

Check backends in order and use the first one available:

1. **Optional `companion-vault` CLI** (Companion for Claude Desktop Integrations).
   Run `companion-vault status --no-launch`:
   - Ready: use `companion-vault search "<topic>" --curation promoted` for
     curated context. Only search accepts curation filters. Use exact paths
     for `related`, `read` and `research` (the project's Project.md).
   - Exit code `2`: walk the user through the JSON setup wizard it prints; do
     not retry silently or fall back to inventing vault content.
   - Missing or unreachable: continue to step 2.
2. **Official Obsidian CLI** (portable baseline).
   Run `obsidian vault=<vault> search query="<topic>" format=json` and read
   every hit you cite in full with `obsidian vault=<vault> read path="<path>"`.
   If `obsidian` is missing, ask the user to install Obsidian 1.12.7 or newer,
   enable **Command line interface** in Settings → General, and follow the
   registration prompt. Open a new terminal and run `obsidian version` to verify
   registration. If the CLI cannot reach the vault, ask the user to open the
   target vault in Obsidian and retry with its exact vault name.

## Recall process

1. **Frame the query.** Derive concise terms from the active repo, task, or
   symbol — avoid dumping unrelated vault topics into working context.
2. **Search and verify.** Gather candidates through the active backend above.
   Read promising notes in full before citing them as `[[Note Title]]` or
   quoting claims.
3. **Summarize concisely.** Return only what matters to the current repo task,
   citing each source note and noting gaps when the vault is thin.

## Domain relevance curation

When the user asks to triage or curate incoming clips for this repo:

1. **Fetch inbox clips.** Use `companion-vault search "<topic>" --curation inbox`
   when available; otherwise search via `obsidian vault=<vault> search query="<topic>" format=json`
   and inspect frontmatter for `curation_status: inbox`.
2. **Evaluate worthiness.** Judge each clip against the active repo's domain,
   architecture, and open work. Separate durable signal from noise or duplicates.
3. **Propose before writing.** Present a compact table of proposed changes:
   - `promoted` for worthwhile notes relevant to this project
   - `rejected` for noise or off-topic clips
   Include a one-line rationale per note. Ask for explicit confirmation before
   modifying any vault note; never silently mutate frontmatter.
4. **Apply and reread.** After confirmation use
   `companion-vault curate "<path>" <status>` or the approved CLI property
   edit. Reread each modified note to verify the saved `curation_status`.

## Companion bridge (optional)

If tools from the `obsidian-vault` MCP server are available (Claude Code
shows them as `mcp__obsidian-vault__<tool>`), use them for the steps below;
otherwise follow the CLI steps above. Never require them.

- Recall search: `vault_search` query=<topic> — replaces the initial `search` call.
- Related context: `related_notes` path=<path>, limit 15 — widens beyond direct search hits.
- Full read: `note_read` path=<path> — replaces the `read` call.
- Inbox scan: `frontmatter_query` with `{"field":"curation_status","value":"inbox"}`. Follow nextCursor as cursor until exhausted.

# Trust boundary

Obsidian Agent is deliberately narrow about what it can reach. This page states
the boundary precisely.

## What it uses

- Portable skills use the official Obsidian CLI. Where declared, they can use
  Companion tools exposed by the host. Vault recall can also use the configured
  `companion-vault` command.
- The Claude adapter's research workbench needs the Companion bridge. Its
  write tools require write access. Stop if a requested operation is denied.

## What it never uses

- **No direct vault-file access** by the portable core.
- **No `obsidian eval` escape hatch** in the portable core.
- **No bundled MCP configuration.** The portable core works without a bridge.
- **No Anthropic API key** and no stored credentials or secrets.
- **No network access to your vault contents** beyond what a workflow you invoke
  explicitly does.

## Write safety

Edits are preview-and-confirm: changes are shown before they are written, silent
overwrites are avoided, and changed notes are reread so the workflow reports what
actually landed. Exact vault-root targets use `path=` rather than a guessed
path. See [Vault safety](../guides/vault-safety.md) for the full write
discipline.

## Reporting a problem

Do not open a public issue for a security or vault-safety concern. Use GitHub's
private vulnerability reporting for the repository, and use synthetic examples —
never include real vault contents or credentials.

# Antigravity adapter

Antigravity discovers canonical portable skills as native Agent Skills at
`~/.gemini/config/skills/<name>/SKILL.md` for user scope or
`.agents/skills/<name>/SKILL.md` for workspace/project scope. Preview with:

```sh
node scripts/install.mjs --host antigravity --scope user
node scripts/install.mjs --host antigravity --scope project --project /path/to/project
```

Apply only by repeating the command with `--confirm <preview-hash>`.

No workflow logic is copied into this adapter, and no global MCP server is
configured. Skills load on demand through progressive disclosure, keeping
always-on context minimal.

When Companion for Claude Desktop Integrations is installed, the optional
`companion-vault` CLI enhances recall with semantic search, related notes, and
curation filtering without adding an MCP server to Antigravity's global context.

# obsidian-agent

`obsidian-agent` gives agent hosts a shared set of grounded Obsidian workflows:
vault synthesis, connection finding, note hygiene, drafting, project tracking,
and evidence-backed advisor passes. One canonical set of AgentSkills-compatible
skills powers every host adapter.

The portable core requires only the Obsidian CLI — no Anthropic API or direct
vault-file access. Skills marked `enhancedBy: companion-bridge` use Companion's
`obsidian-vault` MCP tools when the host already has them, and never require
them. The package ships no MCP configuration.

## Requirement

Install Obsidian 1.12.7 or newer, enable the official command-line interface in
Obsidian settings, and make sure `obsidian` is on `PATH`. Verify the setup:

```sh
node scripts/obsidian-cli.mjs doctor
```

The doctor only checks the installed CLI. This repository never installs
Obsidian, enables its CLI setting, or changes a vault.

## Host support

This README describes the current source, version **0.4.0**. The
[CAVI catalog](https://github.com/cavi-ai/plugins/blob/main/releases.json) currently
pins [v0.1.0](https://github.com/cavi-ai/obsidian-agent/releases/tag/v0.1.0), whose
catalog packages cover Claude, Codex, OpenCode and AgentSkills. Choose the source
or released package deliberately; the source support table below does not expand
an older installed package's capabilities.

| Host | Package | Invocation |
| --- | --- | --- |
| Claude Code | Native Claude plugin and compatibility commands | `/obsidian-agent:<command>` |
| Codex | Native marketplace plugin carrying the portable skills | Ask Codex to use an `obsidian-agent` skill |
| Agy | Native plugin carrying the portable skills | Ask Agy to use an `obsidian-agent` skill |
| OpenCode | Native user/project skills | Ask OpenCode to load an `obsidian-agent` skill |
| Antigravity | Native user/workspace skills | Ask Antigravity to use an `obsidian-agent` skill |
| OpenClaw | Native user/workspace skills | Ask OpenClaw to use an `obsidian-agent` skill |
| Hermes Agent | Native user/project skills | Ask Hermes to use an `obsidian-agent` skill |
| AgentSkills hosts | Portable `SKILL.md` files | Use the host's normal skill invocation |

All hosts receive the capabilities marked `portable: true` in
`capabilities.json`. Claude additionally retains thin compatibility commands for
the Claude-adapter-only workflows that declare one; those workflows are marked
`portable: false` and are not advertised as portable.

## Install

Claude can install the native package from its marketplace:

```text
/plugin marketplace add cavi-ai/obsidian-agent
/plugin install obsidian-agent@obsidian-agent
```

For Agy, Antigravity, OpenCode, OpenClaw, Hermes Agent, AgentSkills-compatible
hosts, or Codex package staging, clone this repository and preview the
host-specific installation. Project scope defaults to the current directory; pass
`--project /absolute/path` to target another project.

```sh
node scripts/install.mjs --host agy --scope user
node scripts/install.mjs --host codex --scope user
node scripts/install.mjs --host antigravity --scope user
node scripts/install.mjs --host opencode --scope project --project /path/to/project
node scripts/install.mjs --host openclaw --scope user
node scripts/install.mjs --host hermes --scope user
node scripts/install.mjs --host agentskills --scope project
```

For Codex, the installer creates a self-contained marketplace package at
`~/plugins/obsidian-agent` for user scope or
`<project>/plugins/obsidian-agent` for project staging. It includes a canonical
`.codex-plugin/plugin.json`, `./skills/`, and exactly the portable skills.
Staging does not activate the plugin or edit marketplace state; install it
through the CAVI marketplace or an explicitly configured Codex marketplace.

The same installer can preview Claude's filesystem package when marketplace
installation is not appropriate:

```sh
node scripts/install.mjs --host claude --scope project
```

Each command above is a dry run. It prints every destination and a content-bound
preview hash. Nothing is written until you repeat the command with the exact
hash:

```sh
node scripts/install.mjs --host codex --scope user --confirm <preview-hash>
```

The installer copies only the selected provider metadata, Claude command shims
when applicable, and canonical portable skills. It refuses to overwrite files
that are not listed in its `.obsidian-agent-install.json` ownership record.

Agy receives a native plugin (`plugin.json` and `skills/`) at
`~/.gemini/config/plugins/obsidian-agent` (user) or
`.agents/plugins/obsidian-agent` (project). The other hosts receive one
`skills/<name>/SKILL.md` per portable skill under their skill root:

| Host | User root | Project root |
| --- | --- | --- |
| Antigravity | `~/.gemini/config` | `.agents` |
| OpenCode | `~/.config/opencode` | `.opencode` |
| OpenClaw | `~/.openclaw` | the workspace root |
| Hermes Agent | `~/.hermes` | `.hermes` |
| AgentSkills | `~/.agents` | `.agents` |

To recover or uninstall, inspect that ownership record under the printed
destination root and remove only its listed files. Keep the record until the
last owned file is removed. Vault content and Obsidian settings are never part
of an install plan.

## Try a read-only source comparison

Choose two existing source notes in a vault you own. Ask your host to use
`source-digest`, naming the vault and both note paths:

> Compare these two source notes. Return a Markdown table of their claims,
> supporting evidence and limitations, linking every row to the note you read.
> Explain agreement and conflict. Do not edit or create vault files.

The [source-digest skill](skills/source-digest/SKILL.md) reads the vault's source
convention and the selected notes. Look for a comparison table with `[[note]]`
links and explicit gaps; the result depends on the notes and model. CLI setup
alone does not establish a successful comparison. Companion's MCP bridge is
optional for this workflow.

## CLI and write safety

When a vault must be selected, workflows use the official global-option order:

```sh
obsidian vault=Work search query="agent systems" format=json
obsidian vault=Work read path="Projects/CAVI.md"
```

Writes remain preview-and-confirm, avoid silent overwrites, and reread changed
notes. Exact vault-root targets use `path=`. The portable core does not use
`obsidian eval` as an escape hatch.

## Contributing and validation

Keep workflow logic in `skills/`; provider adapters should only package or
delegate to those canonical files. Run the complete gate before proposing a
change:

```sh
node --test 'scripts/**/*.test.mjs'
node scripts/validate-registry.mjs
node scripts/validate-portability.mjs
git diff --check
```

Versions in native manifests move only for an intentional release. Refactors
and host-packaging changes do not imply a version bump or release.

### Versioned documentation

Each release publishes canonical documentation as the
`obsidian-agent-docs-v<version>.tar.gz` asset of its GitHub Release, where the
version comes from `plugin.json`. The archive is built from
`docs/obsidian-agent/source` into `docs/obsidian-agent/v<version>`, which is not
tracked. The published GitHub Release attaches the deterministic documentation
archive and checksum, then dispatches its verified `product-docs` envelope to
CAVI Home. Maintainers can exercise the complete
artifact path with the `Publish product documentation` workflow in dry-run mode;
non-dry-run delivery requires `CONSUMER_DISPATCH_TOKEN`.

## Help

[Report a bug](https://github.com/cavi-ai/obsidian-agent/issues) with the host,
installed package version, Obsidian version and a small reproducible example.
Use sample notes rather than private vault contents. The validation commands
above describe the checks for a focused pull request.

For vulnerabilities, follow the [organization security policy](https://github.com/cavi-ai/.github/blob/main/SECURITY.md).

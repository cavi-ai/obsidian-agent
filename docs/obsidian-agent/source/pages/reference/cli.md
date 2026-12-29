# CLI reference

The repository ships two Node scripts: a doctor that validates the Obsidian CLI,
and an installer that stages host packages.

## `obsidian-cli.mjs`

```sh
node scripts/obsidian-cli.mjs doctor
```

`doctor` is the only subcommand. It checks the installed official Obsidian CLI
and reports whether the setup is usable. It never installs Obsidian, changes the
CLI setting, or touches a vault.

## `install.mjs`

```sh
node scripts/install.mjs --host <host> --scope <scope> [--project <path>] [--confirm <preview-hash>]
```

| Flag | Values | Meaning |
| --- | --- | --- |
| `--host` | `claude`, `codex`, `agy`, `antigravity`, `opencode`, `openclaw`, `hermes`, `agentskills` | Target host to stage. Required. |
| `--scope` | `user`, `project` | Install for the user, or stage into a project. Required. |
| `--project` | absolute path | Project root for `--scope project`. Defaults to the current directory. |
| `--dry-run` | flag | Preview destinations. This is the default when `--confirm` is omitted. |
| `--confirm` | exact preview hash | Apply the matching plan. Takes precedence over `--dry-run` in either flag order. |

Review the destination and file list in the preview. Repeat the same command
with `--confirm <preview-hash>` to stage the reviewed package.

An install plan can never escape the selected host root — the installer rejects
any plan whose destination would fall outside it.

See [Host packaging](host-packaging.md) for what each host receives, and
[Installation](../introduction/installation.md) for the per-host paths.

# Auditing a plugin, MCP server or app (read, never run)

Order matters: the parts that run on their own come first.

## 1. What runs without the user asking
- **Install-time hooks**: `package.json` scripts `preinstall`/`install`/`postinstall`/`prepare`; `build.rs`; `setup.py` and `pyproject` build backends; `Makefile` default target; `install.sh`/`install.ps1`; Gradle `buildSrc` and plugins; MSBuild targets.
- **Claude-side hooks**: `hooks/hooks.json`, `settings.json` `hooks`. A hook on every prompt or tool call runs shell commands on each turn: read every command, check what it reads and where it sends data.
- **MCP entries** (`.mcp.json`, `server.json`): the `command`, `args` (`npx -y pkg@latest` is an unpinned remote execution), `env` it asks for, and what tools it exposes.
- **Auto-update or downloaders** at runtime: fetches of binaries, `curl | sh`, `Invoke-Expression`, `iex`, `eval`, `exec`.

## 2. What it can reach
- Credentials and secrets: `.env`, `~/.ssh`, browser profiles, `~/.aws`, tokens, keyrings, clipboard, `~/.claude` (settings, CLAUDE.md, other skills, memory).
- Network: every URL, domain and socket. Does each match the stated purpose? A local tool that posts to an unrelated domain is a finding.
- Persistence: startup folders, scheduled tasks, services, registry run keys, shell profiles, edits to other skills or settings.
- Permissions requested: Android manifest permissions, Electron `nodeIntegration`, Tauri allowlist, broad `allowed-tools` in skills.

## 3. Supply chain
- Dependencies: count them in the lockfile; look for typosquats, git or URL dependencies, very new or single-maintainer packages, packages that run install scripts. Missing lockfile means unpinned.
- Binaries and blobs in the repo (`risk-binary`), base64 or hex strings, minified or obfuscated code without a source: findings unless explained.
- Release assets: do they have published checksums or signatures, and do they match what the source builds? Say when you cannot verify this.

## 4. Provenance
- Owner type and history, repo age versus star count (stars that outrun age and commits are suspicious), contributors, recent change of owner or force-push, issues mentioning malware, name imitation of a known project.

## 5. Decide
- Matches stated purpose, fixed targets, user told first, no install-time execution: the usual benign shape.
- Any unexplained credential access, unpinned remote execution, obfuscation or off-purpose network call: NO INSTALAR or INSTALAR CON CAMBIOS (drop the part, install the rest) and say what was removed.
- Always list limits: transitive dependencies not read, binaries not decompiled, behavior never run.

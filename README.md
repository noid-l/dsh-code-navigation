# dsh-code-navigation

A DeepSeek Harness **bundle** that adds one read-only `lsp` tool — go to definition, find references, find implementations, and hover — backed by the language servers already installed on the machine.

It is a thin composition: three shipped packages plus a server table.

```yaml
- '@deepseek-ai/dsh-lsp'        # capability seam
- '@deepseek-ai/dsh-lsp-stdio'  # spawns and pools language servers
- '@deepseek-ai/dsh-tool-lsp'   # the model-facing `lsp` tool
```

## DSH version requirement

Those three packages are published once per DSH release, and their `peerDependencies` pin
`@deepseek-ai/dsh-*` to that same release — they only load on the release they were built for.
This bundle depends on them at **0.3.0-rc.1** and declares `"engines": { "dsh": "^0.3.0-rc.1" }`.

Upgrading DSH therefore means bumping all three to the new release and reinstalling. A mismatch
is refused, never downgraded: the bundle is skipped, or each affected row is denied at startup
with `Plugin <name> is incompatible with dsh <version>`, and the `lsp` tool quietly does not exist.

```bash
# the release matching the installed app; `next` is the prerelease channel
npm view @deepseek-ai/dsh-lsp dist-tags --json
npm view @deepseek-ai/dsh-lsp-stdio dist-tags --json
npm view @deepseek-ai/dsh-tool-lsp dist-tags --json
```

## Two constraints that shape `cordis.patch.yml`

Both were found the hard way; both fail *silently* at install time or later, so they are worth knowing before editing.

### 1. `!!js` is not available in a bundle patch

Only patches that ship with the application are parsed with the js tag. An installed bundle's overlay goes through a stricter validator:

```
YAMLException: unknown tag !<tag:yaml.org,2002:js>
```

So every value here is a literal, and anything that would be computed (`$HOME`, `JAVA_HOME`) is delegated to a shell wrapper instead:

```yaml
rust:
  command: /bin/sh
  args: ['-c', 'exec "$HOME/.cargo/bin/rust-analyzer"']
```

`exec` replaces the shell and inherits its descriptors, so the process is still a plain stdio language server.

### 2. The app does not inherit a login shell's `PATH`

Launched from Finder, the DSH process runs with:

```
PATH=/usr/bin:/bin:/usr/sbin:/sbin
```

Homebrew (`/opt/homebrew/bin`) and cargo (`~/.cargo/bin`) are **not** on it. Every entry therefore sets `env.PATH` itself:

```yaml
env:
  PATH: /opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

Bare command names are resolved on that child `PATH` at load time. A single entry that fails to resolve prevents **every** provider from registering — the table is all-or-nothing, and the failure does not appear until you run a query.

`/usr/local/bin` is included for Intel Homebrew.

### JAVA_HOME

`jdtls` 1.63 requires **Java 25+** and refuses to start (exit 13, "Application could not be found in the registry") on older JDKs. Because a bundle patch cannot compute a path, the Java entry wraps the launch:

```sh
export JAVA_HOME="${JDTLS_JAVA_HOME:-/opt/homebrew/opt/openjdk@25/...}"; exec jdtls
```

The fallback is a Homebrew `opt` symlink — version-stable, unlike `Cellar/<version>`. Override without editing the file:

```bash
export JDTLS_JAVA_HOME=/path/to/jdk25
```

## Servers

| Language | Command | Extensions |
|---|---|---|
| Java | `jdtls` | `.java` |
| Python | `pyright-langserver --stdio` | `.py` `.pyi` |
| Go | `gopls` | `.go` |
| Rust | `rust-analyzer` | `.rs` |
| TypeScript / JavaScript | `vtsls --stdio` | `.ts` `.tsx` `.js` `.jsx` `.mjs` `.cjs` |
| Vue | `vue-language-server --stdio` | `.vue` |

Every server is lazy: a process starts on the first query matching its extension, is pooled per `(server, workspace)`, and is disposed with the service. Queries read the file fresh each time (`didOpen` → request → `didClose`), so stale buffers cannot answer.

## Install

This bundle is published at **https://github.com/noid-l/dsh-code-navigation**.

```bash
# from a pinned Git commit — the updatable form
plugin_manager: install_bundle  target=git+https://github.com/noid-l/dsh-code-navigation.git#<40-char-commit>

# read the commit to pin from the clone you just exported
git rev-parse HEAD
```

From the Plugin Manager UI: **Plugins → Add plugin**, paste that same `git+…` spec. An install via a Git spec is marked updatable, so **Discover** can offer newer commits of this repository.

```bash
# or from a local tarball, when hacking on it
npm pack --pack-destination ../dist
plugin_manager: install_bundle  target=<absolute path>/dsh-code-navigation-<version>.tgz
```

Installing from a **directory** does not work for this bundle: `pnpm add` of a linked directory creates a `link:` and does not install the package's own dependencies, which then fails with `ERR_MODULE_NOT_FOUND: Cannot find package '@deepseek-ai/dsh-lsp'`. A tarball or a Git spec is a real package, so its dependencies are installed.

A Git spec must pin a **full 40-character commit**. A branch, tag, or range installs but is not updatable, and reinstallation after a failed update could not restore the previous version.

## Verify after changing it

Change `cordis.patch.yml` or the three pinned versions → bump `version` → repack → remove → install → **query a real file**. Config edits are silent when they fail: the bundle still reports `applied`, the `lsp` tool is still registered, and only a query reveals that no provider registered. A version bump that the running DSH rejects is equally quiet at the tool level — confirm the `lsp`, `lsp-stdio` and `tool-lsp` rows are active before querying.

```bash
# Python and TypeScript are cheap to check; Java needs jdtls to index.
lsp goToDefinition  file_path=main.py  line=1  character=20
```

`lsp` uses the **Session working directory** as the workspace root. A file outside it fails with `LSP_FILE_OUTSIDE_WORKSPACE` — change the working directory first.

## Known limitations

- **No sandbox.** Language servers run with the user's filesystem and process authority; the provider trusts what it is configured to spawn.
- **Cold start returns empty results.** The first query after a server launches can answer `No results.` even though the position is valid — `vtsls` raced its project load and `rust-analyzer` its crate graph. Retry once; the second query answers.
- **Rust needs a Cargo project.** A lone `.rs` file with no `Cargo.toml` yields empty results: rust-analyzer has no crate to resolve against. It also needs a real binary — `~/.cargo/bin/rust-analyzer` is a rustup proxy that fails with `Unknown binary 'rust-analyzer' in official toolchain` until the component is installed:
  ```bash
  rustup component add rust-analyzer
  ```
- **Rust ignores mid-identifier offsets.** A position inside an identifier may return `No results.` where its first character resolves; aim at the symbol start.
- **Vue needs a real project.** With no `vue` dependency present, `vue-language-server` answers `initialize` in ~400 ms but never answers `textDocument/definition`; verify in a project that has `node_modules`.
- **UTF-16 coordinates.** Positions are one-based line/character; an off-symbol position returns an empty result, which is a normal no-result, not an error.
- **Indexing lag.** `jdtls` returns partial results while it builds a project index.
- **Orphaned servers.** A hard-killed harness leaves language servers running until they exit on their own; graceful shutdown only happens through service disposal.

## Verified

Measured against this machine (Python, Java, TypeScript, Rust). Each row is a real query, not an assumption:

| Language | Query | Result |
|---|---|---|
| Python | definition of an imported class | `lib.py:4:7` ✅ |
| Python | references of that class | 3 sites, declaration included ✅ |
| Java | definition of a method call | `Demo.java:6:19` ✅ |
| TypeScript | definition of a method call | `tslib.ts:4:3` ✅ |
| TypeScript | hover on an imported type | `(alias) class Point` ✅ |
| Rust | definition / references of a fn | `main.rs:1:4` / two sites ✅ |
| Vue | definition of a component import | timed out in a dependency-less project ⚠️ |

Go (`gopls`) is configured but was not exercised.

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)

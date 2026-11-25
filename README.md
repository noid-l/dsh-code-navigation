# dsh-code-navigation

A DeepSeek Harness **bundle** that adds one read-only `lsp` tool — go to definition, find references, find implementations, and hover — backed by the language servers already installed on the machine.

It is a thin composition: three shipped packages plus a server table.

```yaml
- '@deepseek-ai/dsh-lsp'        # capability seam
- '@deepseek-ai/dsh-lsp-stdio'  # spawns and pools language servers
- '@deepseek-ai/dsh-tool-lsp'   # the model-facing `lsp` tool
```

## Why `env.PATH` is set explicitly

The DSH app process does not inherit a login shell's `PATH`. Launched from Finder it runs with:

```
PATH=/usr/bin:/bin:/usr/sbin:/sbin
```

Homebrew (`/opt/homebrew/bin`) and cargo (`~/.cargo/bin`) are **not** on it. Since every `command` here is a bare name resolved on the child `PATH` at load time, each server entry sets `PATH` itself:

```yaml
PATH: !!js [process.env.HOME + '/.cargo/bin', '/opt/homebrew/bin', '/usr/local/bin', '/usr/bin', '/bin', '/usr/sbin', '/sbin'].join(':')
```

`HOME` is resolved at runtime, so no user name is baked in. `/usr/local/bin` is included for Intel Homebrew.

One intent was tried and rejected: dropping absolute paths in favour of bare names alone. The paths were not the problem — the missing `PATH` was. A single bad entry prevents *every* provider from registering, so this table fails all-or-nothing.

### JAVA_HOME

`jdtls` 1.63 requires **Java 25+** and refuses to start (exit 13, "Application could not be found in the registry") on older JDKs. `JAVA_HOME` is therefore pinned to a Homebrew `opt` symlink — version-stable, unlike the `Cellar/<version>` path — and overridable:

```bash
export JDTLS_JAVA_HOME=/path/to/jdk25
```

On Intel Homebrew, set it explicitly; the fallback path is Apple-Silicon-only.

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

```bash
# from a pinned Git commit (updatable through Discover)
plugin_manager: install_bundle  target=git+https://github.com/<you>/dsh-code-navigation.git#<40-char-commit>

# from a local tarball
npm pack --pack-destination ../dist
plugin_manager: install_bundle  target=<absolute path>/dsh-code-navigation-<version>.tgz
```

Installing from a **directory** does not work for this bundle: `pnpm add` of a linked directory creates a `link:` and does not install the package's own dependencies, which then fails with `ERR_MODULE_NOT_FOUND: Cannot find package '@deepseek-ai/dsh-lsp'`. A tarball or a Git spec is a real package, so its dependencies are installed.

A Git spec must pin a **full 40-character commit**. A branch, tag, or range installs but is not updatable, and reinstallation after a failed update could not restore the previous version.

## Verify after changing it

Change `cordis.patch.yml` → bump `version` → repack → remove → install → **query a real file**. Config edits are silent when they fail: the bundle still reports `applied`, the `lsp` tool is still registered, and only a query reveals that no provider registered.

```bash
# Python and TypeScript are cheap to check; Java needs jdtls to index.
lsp goToDefinition  file_path=main.py  line=1  character=20
```

`lsp` uses the **Session working directory** as the workspace root. A file outside it fails with `LSP_FILE_OUTSIDE_WORKSPACE` — change the working directory first.

## Known limitations

- **No sandbox.** Language servers run with the user's filesystem and process authority; the provider trusts what it is configured to spawn.
- **Vue needs a real project.** With no `vue` dependency present, `vue-language-server` answers `initialize` in ~400 ms but never answers `textDocument/definition`; verify in a project that has `node_modules`.
- **UTF-16 coordinates.** Positions are one-based line/character; an off-symbol position returns an empty result, which is a normal no-result, not an error.
- **Indexing lag.** `jdtls` returns partial results while it builds a project index.
- **Orphaned servers.** A hard-killed harness leaves language servers running until they exit on their own; graceful shutdown only happens through service disposal.
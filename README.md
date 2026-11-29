# Gram for Zed

[Gram](https://gram-lang.org) recipe DSL support in [Zed](https://zed.dev): syntax highlighting, section outline, diagnostics, completion, hover, formatting, and symbol rename.

[Website](https://gram-lang.org) · [Documentation](https://gram-lang.org/docs/) · [Editors guide](https://gram-lang.org/docs/reference/tooling/editors/)

> [!NOTE]
> Primary development happens on [Forgejo](https://git.gram-lang.org/gram-lang/zed-gram), with read-only automatic mirrors on [GitHub](https://github.com/gram-lang/zed-gram) and [Codeberg](https://codeberg.org/gram-lang/zed-gram). Issues and pull requests are handled on Forgejo.

## Installation

Open Zed's Extensions panel (`zed: extensions`) and install **Gram**.

- **Highlighting and outline** come from [`tree-sitter-gram`](https://git.gram-lang.org/gram-lang/tree-sitter-gram), at the rev pinned in `extension.toml`.
- **Language intelligence** comes from [`@gram-lang/language-server`](https://www.npmjs.com/package/@gram-lang/language-server) (requires version 1.6.0 or later). If `gram-language-server` is already in your `PATH`, Zed uses it directly; otherwise the extension installs the latest version from npm and runs it with Zed's bundled Node.
- The extension requests no webview panels (`views: false`): the side-by-side recipe preview and run sheet are currently available in VS Code / Open VSX and the CLI (`gram view`, `gram plan`).

## Development

```sh
scripts/queries.sh          # copy queries/zed/*.scm of tree-sitter-gram, at the pinned rev, into languages/gram/
scripts/queries.sh --check  # fail if languages/gram/ is out of date (CI)
cargo build --release --target wasm32-wasip2
```

Queries are generated in `tree-sitter-gram` from one role table: never edit them here. To move to a new grammar tag, update `rev` in `extension.toml` and run `scripts/queries.sh`. Keep `rev` aligned with the Helix and Neovim configurations in the [Gram monorepo](https://git.gram-lang.org/gram-lang/gram) (`editors/`).

To test a local checkout in Zed, run `zed: install dev extension` and select this folder.

## License

MIT

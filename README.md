# tree-sitter-wast

[![CI](https://github.com/grammar-grove/tree-sitter-wast/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-wast/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for the WebAssembly script format (WAST), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Extracted with its history from the `wast` directory of
[mkatychev/tree-sitter-wasm](https://github.com/mkatychev/tree-sitter-wasm) at commit
`ec42b8446502783edad7f34cbfd0d9051ea672ee`. Upstream changes are merged in by hand; the
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

`grammar/wat.js` is the WAT grammar that this one extends, vendored from
[grammar-grove/tree-sitter-wat](https://github.com/grammar-grove/tree-sitter-wat) by `mise run grammars:sync` in the
polyrepo so that generating needs no packages. Do not edit it; change `grammar.js`.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

Upstream's work is under the [Apache License 2.0 with the LLVM exception](LICENSE-Apache-2.0); our changes are under the
[MIT License](LICENSE). [NOTICE](NOTICE) lists the modified files.

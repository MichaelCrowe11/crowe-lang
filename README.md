# crowe-lang

A compiler that turns .crowe component files into React TSX, for people who write React components.

## Status

experimental

The React compiler in `packages/crowe-compiler` parses and compiles today, and its tests pass. The rest of the repository does not work yet. The quantitative trading language described in `CROWELANG_SPEC.md` has a lexer that throws on construction and a compiler that returns an empty program. The root `npm run build` reports 17 type errors. The `crowelang` package on PyPI installs but cannot compile anything. There is no `crowelang` package on npm.

## Install and first run

We ran these commands on 2026-09-10 in a fresh clone with Node v26.5.0 and npm 11.17.0. The root `package.json` declares no dependencies, so the compiler's dependencies are installed by hand.

```
git clone https://github.com/MichaelCrowe11/crowe-lang.git
cd crowe-lang
npm install --no-save typescript@5 ts-node ts-jest jest @types/jest @types/node commander chokidar chevrotain decimal.js source-map
npx ts-node --transpile-only packages/crowe-cli/src/index.ts --version
```

Output:

```
1.0.0
```

Compile the example component:

```
npx ts-node --transpile-only packages/crowe-cli/src/index.ts compile examples/hello.crowe --no-cache
```

Output (the first line printed is a status line that contains an emoji; it is omitted here):

```
import * as React from 'react';

export function hello(props: { initial?: number }) {
  const [count, setCount] = React.useState<number>(props.initial ?? 0);
  const doubled = (() => { return count * 2; })();
  const memoTripled = React.useMemo(() => { return count * 3; }, [count]);
  React.useEffect(() => { console.log('mounted'); }, []);
  function increment() { setCount(count + 1); }
  function add(delta: number) { setCount(count + delta); }
  return ( <div style={{ padding: 12 }}>
      <h1>Hello crowe‑lang</h1>
      <p>count: {count}</p>
      <p>doubled (IIFE): {doubled}</p>
      <p>tripled (memo): {memoTripled}</p>
      <button onClick={() => increment()}>+1</button>
      <button onClick={() => add(5)}>+5</button>
    </div> );
}
```

Syntax check only:

```
npx ts-node --transpile-only packages/crowe-cli/src/index.ts compile examples/hello.crowe --check --no-cache
```

Output (status line omitted as above):

```
Syntax check passed
```

Run the tests:

```
npx jest
```

Output (tail):

```
Test Suites: 1 failed, 2 passed, 3 total
Tests:       4 failed, 40 passed, 44 total
```

The two `packages/crowe-compiler` suites pass (30 tests). The four failures are in `packages/runtime/src/__tests__/indicators.test.ts`: SMA, EMA, Bollinger Bands, and StdDev.

Build with the root TypeScript config:

```
npx tsc
node dist/crowe-cli/src/index.js --version
```

`npx tsc` prints 17 type errors (in `codegen.python.ts`, `crowe-hmr`, `crowe-language-server`, and `crowe-runtime`) and still emits JavaScript into `dist/`. The second command prints `1.0.0`. The root `package.json` points its `bin` at `dist/cli.js`, which this build does not produce.

Other install paths we checked:

- `npm install -g crowelang` fails. The npm registry returned 404 for `crowelang` on 2026-09-10.
- `pip install crowelang` installs version 1.0.0 (uploaded to PyPI 2025-09-14). `crowelang --version` prints `crowelang, version 1.0.0` after a line that reads `CroweLang: Free tier active. Visit https://crowelang.com/pricing`. `crowelang compile` then fails with `RuntimeError: CroweLang compiler not found` because the package shells out to a Node build it does not ship.

Steps we did not run: `crowe init`, `crowe cache`, `crowe benchmark`, `crowe dev`, `--watch`, `--source-maps`, the VS Code extension, the `crowe-cloud` server, and the `.github/workflows` publish jobs.

## What runs today

- Parser for `component` and `store` blocks with `state`, `computed` (with optional `deps`), `effect onMount` and `effect` with dependencies, `action` (sync and `async`), `stream`, a model-loading declaration (AST type `AIDecl`), and a `render` block holding JSX. Source: `packages/crowe-compiler/src/parser.ts`. Tests: `packages/crowe-compiler/src/__tests__/parser.test.ts`.
- React TSX generation: `state` becomes `React.useState`, `computed` becomes an IIFE or `React.useMemo`, `effect` becomes `React.useEffect`, `store` becomes a Zustand `create` call, `stream` becomes an `EventSource`. Source: `packages/crowe-compiler/src/codegen.react.ts`. Tests: `packages/crowe-compiler/src/__tests__/codegen.test.ts`.
- Parse errors are collected with line and column and printed by `compile --check`. Source: `packages/crowe-compiler/src/errors.ts`.
- CLI `compile` with `--check`, `--watch`, `--source-maps`, `--profile`, `--no-cache`, and `--cache-dir`. The export name is rewritten to the input file's base name. Source: `packages/crowe-cli/src/index.ts`.
- A compile cache written to `.crowe-cache/` unless `--no-cache` is passed. Source: `packages/crowe-compiler/src/cache.ts`.
- Indicator functions SMA, EMA, RSI, Bollinger Bands, StdDev, MACD, ATR, VWAP in `packages/runtime/src/indicators.ts`. Four of their tests fail today (see above).
- A TextMate grammar for the `component` and `store` syntax in `vscode-extension/syntaxes/crowe.tmLanguage.json`. We did not install the extension or verify a marketplace listing.

## Roadmap (not built)

None of the following works today.

- The quantitative trading language in `CROWELANG_SPEC.md` (`strategy`, `params`, `indicators`, `signals`, `rules`, `risk`). `packages/compiler/src/lexer-trading.ts` throws `Errors detected in definition of Lexer` when loaded, and `packages/compiler/src/index.ts` builds an empty program regardless of input. `packages/cli/src/index.ts` prints "Compiled successfully" without compiling; its source carries the comment `TODO: Implement actual compilation`.
- Python, C++, and Rust targets. `codegen.python.ts` exists but is not reachable from the CLI and does not type-check. The Python CLI maps `cpp` and `rust` to the Python path with `TODO` comments. `Cargo.toml` points at `src/bin/crowe.rs`, which does not exist.
- The `backtest` command in the Python CLI. It checks for a license key and then prints that the feature is not available.
- The hot reload server (`packages/crowe-hmr`), the language server (`packages/crowe-language-server`), and the Vite plugin (`packages/crowe-vite-plugin`). They import packages that are not declared anywhere in the repository and do not build.
- The `crowe-cloud` directory: an Express server skeleton with a Stripe service and placeholder environment file. Not run.

## Limits

This repository holds two different languages under one name: a React component language that works from source, and a trading language that is a specification plus stubs. Nothing here has been used to trade, backtest, or manage money, and it must not be. The indicator functions have failing tests.

The model-loading declaration (`AIDecl` in `ast.ts`) compiles to an import from a scoped package named on line 25 of `codegen.react.ts`. That package does not exist on npm (404 on 2026-09-10), so generated code that uses the declaration will not run. Treat it as a placeholder.

The Python package on PyPI prints a license message on import and cannot compile. The website it points to, crowelang.com, did not respond when we checked on 2026-09-10. The root `package.json` `bin` entry is wrong. The `.crowe-cache/cache.json` file is committed. Committed `.vsix` and `.tgz` build artifacts sit at the repository root.

The previous README carried benchmark tables, customer quotes, install counts, revenue targets, and SOC 2, ISO 27001, MiFID II, and SEC claims. None of those had a source in this repository and all are removed.

## License and contact

The `LICENSE` file is the "CroweLang Proprietary Software License", copyright Michael Benjamin Crowe. `package.json` says `SEE LICENSE IN LICENSE` and `pyproject.toml` says `Proprietary`. The file lists annual fee tiers; we have not verified that a purchase path exists. An MIT text remains in `LICENSE.old` and the previous README called the project MIT; that was not correct.

Contact: michael@crowelogic.com

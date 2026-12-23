# plugin-stub

The smallest real weivel plugin, a GitHub template to start your own from.

It has one action, `greet`, which answers a text from its settings. So a new plugin begins from something that already
loads and passes its tests.

## Part of

- **weivel** is the plugin engine: it loads plugins of several languages and lets them use each other.
  [weivel/core](https://github.com/weivel/core) is its core.
- **spisor** installs and runs plugins for AI tools; its program `spisor-host` is in
  [spisor/library](https://github.com/spisor/library).
- **forebay** is the AI proxy built on both. To write a provider for it, start from
  [provider-stub](https://github.com/forebay/provider-stub) instead.

## State

Never released, and nothing to install: it is there to be copied.

## Build and test

You need Node.js 22 or newer, CMake, a C compiler and [naula](https://github.com/naula/naula), which checks out the
other repositories at the commits `repo.json` names.

```
naula siblings
npm ci --prefix siblings/typescript
npm run build --prefix siblings/typescript
npm ci
npm test
```

## Reference

The rest is for people who work on this repository or build on it.

## What it is not

It provides no capability and does nothing useful: `greet` answers a configured text. It is not a library to depend
on, and nothing should consume its `plugin-stub:actions` service. For a plugin that provides a forebay contract, start
from `forebay/provider-stub` instead.

## Structure

- `plugin.json`: the manifest. It consumes the standard services `weivel.config` and `weivel.log`, provides
  `plugin-stub:actions`, declares the `greet` action calling that service's `greet` method, and gives the defaults
  of the `logging` and `greeting` settings.
- `src/plugin.ts`: `activate` reaches both standard services and registers `plugin-stub:actions`.
- `src/actions.ts`: the service. `greet` reads the `greeting` setting afresh, writes it to the plugin's log and
  answers `{ greeting }`. The runtime honours `logging` itself, so the plugin never reads it.
- `src/contract.ts`: the binding's shapes of the two standard services, only the members this plugin calls.

## Testing

`npm test` builds `runtime` and the test-only `runtime_testing` from `siblings/library` (`scripts/native.ts`),
builds, type-checks and runs vitest. `test/stub.test.ts` bundles the plugin and starts the real `runtime` over a
temporary home, laid out by `runtime_testing` through runtime's own writers, with
`@weivel/typescript`'s host program: it calls the service, runs `greet` through the program's ACTION mode, reads the
log the run wrote, and checks the real home's places were left as they were.

## Start from this template

Create a repository from this template, then rename every identifier below:

- `plugin-stub`: `importName` and `id` in `plugin.json`, `importName` in `repo.json`, `name` and the repository
  URL in `package.json`, the plugin id in `test/stub.test.ts`, the error and log texts in `src/plugin.ts` and
  `src/actions.ts`, and `unscoped_name` in `.github/workflows/release.yml`.
- `plugin-stub:actions`: the service id in `plugin.json` (`services.provides` and every action's `call.service`),
  `ACTIONS_SERVICE` in `src/plugin.ts`, and the lookup in `test/stub.test.ts`.
- `greet` and `greeting`: the action, its method and its setting, in `plugin.json`, `src/actions.ts` and the tests.
- `StubActions` and `stubActions` in `src/actions.ts`, `displayName` and `repo` in `plugin.json`, `description`,
  `topics` and `keywords` in `repo.json` and `package.json`, and `description` in `.github/docs-config.yml`.
- `stub-home-` and `stub-bundles-`, the temporary folder prefixes in `test/fixtures/home.ts` and `test/stub.test.ts`.

Keep `repo.json`'s `dependencies`: they pin the `weivel/typescript` binding and `spisor/library`'s runtime the
tests run on. Add a service id to `services.consumes` for every service the plugin reaches.

## License

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

# Storybook DEP0205 reproduction (`module.register()` on Node.js 26)

Minimal reproduction for: **`[DEP0205] DeprecationWarning: `module.register()` is deprecated`** emitted by Storybook on **Node.js 26**.

- `storybook@10.4.6` + `@storybook/react-vite@10.4.6`
- Vite + React + TypeScript, with a TypeScript `.storybook/main.ts`

## ⚠️ This bug requires Node.js 26

`DEP0205` became a **runtime-visible** deprecation only in Node.js 26. On Node.js ≤ 25 the
exact same Storybook code path runs, but Node prints nothing — so **this cannot be
reproduced in a browser-based sandbox** (StackBlitz WebContainers / `storybook.new` /
CodeSandbox browser sandboxes), because those do not run real Node 26. Please run it
locally (or in a real VM) on Node 26.

## Steps to reproduce

```bash
# 1. Use Node.js 26
nvm install 26 && nvm use 26      # or: brew install node@26
node --version                    # -> v26.x

# 2. Install deps
npm install

# 3. Run Storybook (dev or build both trigger it)
npm run storybook                 # storybook dev
# or
npm run build-storybook           # storybook build
```

### Expected

Storybook starts without emitting a deprecation warning.

### Actual

A `DEP0205` warning is printed on startup, **before** the dev server URL:

```
(node:XXXXX) [DEP0205] DeprecationWarning: `module.register()` is deprecated. Use `module.registerHooks()` instead.
```

Run with `--trace-deprecation` (e.g. `NODE_OPTIONS=--trace-deprecation npm run storybook`)
and the warning points directly at Storybook's own TypeScript-config loader registration:

```
    at register (node:internal/modules/esm/loader:969:3)
    at importModule (…/node_modules/storybook/dist/_node-chunks/chunk-ZDS4FBCU.js:732:5)
    at loadMainConfig (…/node_modules/storybook/dist/_node-chunks/chunk-6U2XPXR7.js:10094:18)
    at async withTelemetry (…/node_modules/storybook/dist/_node-chunks/chunk-G7NXW2C2.js:650:12)
    at async dev (…/node_modules/storybook/dist/bin/core.js:2735:3)
```

The offending call is an unconditional `node:module.register()` in `importModule()`
(`code/core/src/shared/utils/module.ts`), used to register Storybook's esbuild-based
TypeScript loader for `.storybook/main.ts`.

## Verified matrix

Reproduced with `NODE_OPTIONS=--trace-deprecation` across the Node versions the warning
concerns:

| Node version | DEP0205 warning? |
| ------------ | ---------------- |
| 24.18.0      | No (silent)      |
| 25.9.0       | No (silent)      |
| 26.0.0       | **Yes**          |

Notes:
- Fires on **both** `storybook dev` and `storybook build`.
- Fires **even with telemetry disabled** (`STORYBOOK_DISABLE_TELEMETRY=1`) — the
  `loadMainConfig → importModule → register()` path runs regardless.

Captured Node 26 traces are included in [`out-node26-dev.log`](./out-node26-dev.log) and
[`out-node26-build.log`](./out-node26-build.log).

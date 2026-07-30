# Knip false positive: SCSS `url()` assets reported as unused

Minimal reproduction for a Knip false positive: a `.jpg` referenced from SCSS via `url(...)` is reported as an unused file, even though it is used and a JPG compiler is registered so the asset can enter the module graph.

Related docs: [Issue Reproduction](https://knip.dev/guides/issue-reproduction), [Compilers](https://knip.dev/features/compilers).

## Environment

- `knip@6.29.0`
- `sass@1.102.0`
- Vite + React + TypeScript (scaffold only; not required for the bug)

## Setup

`knip.js` enables the built-in SCSS compiler and a no-op JPG compiler (so `.jpg` files are tracked as project files, per [Tracking non-source files](https://knip.dev/features/compilers#tracking-non-source-files)):

```js
export default {
  compilers: {
    scss: true,
    jpg: () => "",
  },
};
```

`src/main.tsx` imports `src/index.scss`, which references the asset:

```scss
#root {
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.82), rgba(255, 255, 255, 0.82)),
    url('./assets/app-background.jpg');
}
```

The file exists at `src/assets/app-background.jpg`.

## Reproduce

```bash
npm install
npm run knip
```

## Actual behavior

Knip reports the referenced asset as unused:

```text
Unused files (1)
src/assets/app-background.jpg
```

## Expected behavior

`src/assets/app-background.jpg` should **not** be reported as unused. The built-in SCSS compiler (or equivalent resolution) should treat `url('./assets/app-background.jpg')` as a reference that keeps the asset in the module graph, the same way `@import` / `@use` / `@forward` already do for stylesheets.

## Notes

The built-in SCSS compiler only extracts `@use`, `@import`, and `@forward`. It early-returns when none of those appear, and never extracts `url(...)` paths, so CSS/SCSS asset references are invisible to Knip even when a matching asset compiler (`jpg: () => ""`) is configured.

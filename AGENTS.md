# AGENTS.md

Notes for coding agents working on `zod-factory`.

## Project map

- `src/`: the library. It wraps the TypeScript Compiler API to generate Zod 3 validator source. The exports are `zf` (fluent), `zfl` (builder), and `zfs` (array). The output is CommonJS.
- `src/**/*.test.ts`: Jest tests (ts-jest).
- `playground/`: example codegen scripts. They are not published.
- `dist/`: build output from `tsc`. Only `dist` is published (`files` in package.json).
- `.github/workflows/test.yml`: CI on push and pull requests to `main` (Node 22, 24, and 26).
- `.github/workflows/publish.yml`: npm trusted publishing (OIDC) when a `v*.*.*` tag is pushed.

## Checks

```bash
npm ci
npm test                          # jest --coverage; expect 11 suites / 75 tests
npx tsc -p tsconfig.json --noEmit
npm run build
```

## Standing rules

- Commit as Rexford Essilfie `<rexfordessilfie09@gmail.com>`. Do not add AI or Co-Authored-By trailers, and do not put chat or session links in commit messages.
- Never print, log, or commit secrets. Do not add `NODE_AUTH_TOKEN` or `NPM_TOKEN` to workflows; publishing uses OIDC.
- Do not force-push. Agents must not merge, tag, create releases, or run `npm publish`. A human does those.
- Do not change the Zod, Prettier, or TypeScript dependency ranges unless the maintainer asks.
- Reuse the existing scripts and helpers, and avoid adding new env vars.

## Release checklist (maintainer)

1. On npmjs.com, confirm the trusted publisher entry: this repo, workflow `publish.yml`, Environment blank, and allowed action `npm publish`.
2. Merge the workflow changes to `main`.
3. Push the tag `vX.Y.Z` so it matches the `package.json` version, or create a GitHub Release for that tag.
4. Wait for `publish.yml` to finish.
5. Check that `npm view zod-factory version` shows the new version and that provenance appears on npmjs.com.

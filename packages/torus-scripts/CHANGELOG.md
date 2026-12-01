# @toruslabs/torus-scripts

## 9.0.3

### Patch Changes

- 553f7ff: Ship a `torus-backend-upgrade` skill for the backend-only stack upgrade steps. Agents load it together with `torus-library-upgrade` or `consensys-vertical-apps-backend-upgrade`.
- bca93b1: Ship `torus-frontend-ci-upgrade` and `torus-backend-ci-upgrade` skills. Both move an app's CI to one `master` trunk with GitHub Environment approvals. Frontend apps release through Changesets release PRs; backends deploy every merge to LRC and then wait for approval before staging and production, with a changelog from changeset entries, a PR comment of unreleased changes, and a GitHub Release for each production deploy. Both require a changeset unless a PR changes only allowlisted files (docs, CI, tests).
- 477ccf9: Require `oxlint-plugin-vize` `^0.812.0` in the Vue lint preset. Update the migration skill for the `vitest` version that `vite-plus@1.8.0` pins and for the new `vite` override spec.
- 252de91: Ship a `consensys-vertical-apps-backend-upgrade` skill for the stack upgrade steps that are not Vite+ and not lint.
- 39d0caf: Rename the agent skills by where to use them, and add `torus-frontend-upgrade`. `migrating-to-torus-cli` is now `torus-library-upgrade`, `torus-repo-rules` is now `consensys-vertical-apps-backend-upgrade`, and `web3auth-backend-repo-upgrade` is now `torus-backend-upgrade`. Read the skill table in the README to pick a skill.
- a791810: Teach the CI-upgrade skills to put the changeset check in the main CI workflow instead of a standalone `changeset.yml`. GitHub runs `pull_request` workflows from the PR branch's workflow files, so a standalone workflow never runs on a PR branch forked before it existed, and nothing requires a check that never starts: auth-dashboard#83 merged with no changeset that way, and auth-dashboard#95 fixed it by carrying the `changeset` job in the Validate workflow. `torus-backend-ci-upgrade` and `torus-frontend-ci-upgrade` now add the job to `ci.yml`/`validate.yml` with the `labeled`/`unlabeled` trigger types, the `github.event_name == 'pull_request'` and base-ref conditions, and no standalone workflow running the check twice.
- 29a85bf: Ship the Web3Auth stack upgrade steps in the migration skill so one published skill covers both.

## 9.0.2

### Patch Changes

- 7291658: `libraryPreset` now leaves sourcemaps off unless the caller sets `sourcemap: true`. The migration example uses the same setting.

## 9.0.1

### Patch Changes

- 4ee08c8: Keep the migration skill out of consumer git history, and point Vite+ package `types` and `exports` types at the real CJS declaration path.

## 9.0.0

### Major Changes

- 8b9d5dc: Remove the `torus-scripts release` command. Record and publish package versions with Changesets at the repository root.
- d43d0d0: Move shared lint rules into `@toruslabs/oxlint-config-typescript`. Add React, Vue, and Node packages that extend it. Remove `@toruslabs/torus-scripts/lint` and `/vue-lint`; keep `/fmt`. Remove the `@toruslabs/eslint-config-*` packages. Keep Tailwind v4 checks as an independent opt-in `tailwindLintPreset` fragment. The React and Vue packages each export their own copy, so Vue consumers do not need the React package. The Vue preset uses Vize's `incremental` preset with eight template rules that fixture tests prove, exported as `vueTemplateRules`. `vp lint` can skip template-only `.vue` files, so those files need a separate task.

  Restore the custom rules from the old ESLint packages. The TypeScript preset blocks all `console` calls, reports unused arguments after the last used one, and runs `no-useless-constructor`, `tsdoc/syntax`, `simple-import-sort/exports`, and `import/no-extraneous-dependencies` (as `import-js/`). Local `torus/type-names` and `torus/member-ordering` rules replace the `@typescript-eslint` rules, which cannot load with TypeScript 7. Vue keeps its stricter unused-variable options. Node adds `n/no-unsupported-features/es-syntax` for Node >=24. Oxfmt still sorts imports. This does not close the other known ESLint rule gaps.

- 66df5a5: Replace the Rollup build commands with explicit Vite+ presets for libraries, React, Node, and formatting. `@toruslabs/config` now exports TypeScript profiles only. These packages require Node.js >=24.22.0 and npm >=12. `npm pack` and `npm publish` build `dist` before they create the archive.

  Breaking changes:

  - `strictNullChecks` is now `true` in `tsconfig.base.json`. The old profile set `strict` to `true` and `strictNullChecks` to `false`.
  - DOM libraries are removed. `tsconfig.library.json` and `tsconfig.node.json` use the ES2024 library only. Add DOM libraries in a browser package.
  - The `torus-scripts` command is removed. Babel configs and `torus.config.js` are removed.
  - `libraryPreset()` requires an `entry` option, for example `libraryPreset({ entry: "src/index.ts" })`. Library builds default to ESM. Pass `format: ["esm", "cjs"]` when a package must also ship CommonJS. The old defaults emitted both formats.

  Use independent package versions. `@toruslabs/torus-scripts` and `@toruslabs/config` have no consumer requirement for synchronized releases.

### Minor Changes

- 5638433: Add the read-only `torus-scripts-upgrade` command. It inspects an old project and does not change files.

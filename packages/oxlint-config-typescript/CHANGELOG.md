# @toruslabs/oxlint-config-typescript

## 1.1.1

### Patch Changes

- 31e4d8b: Drop `eslint-plugin-tsdoc` from the TypeScript lint preset. That plugin depends on `@typescript-eslint/utils`, which forces TypeScript 5 into the install tree and cannot load with TypeScript 7. The `tsdoc/syntax` rule stays, now backed by a local Oxlint JS plugin that wraps `@microsoft/tsdoc` and still loads `tsdoc.json` through `@microsoft/tsdoc-config`. The loaded config is reused, and reloaded when that file changes or appears during a long-running lint. A tsdoc.json that cannot be read is reported instead of crashing the rule. That failure is not cached, so the next file retries, including when the error came from an extends file that was later fixed.

## 1.1.0

### Minor Changes

- 873478c: Drop `eslint-plugin-import` from the TypeScript lint preset. That plugin accepts ESLint only through version 9, so installs pulled in ESLint 9.39.5. The native Oxlint `import` plugin stays. The preset no longer runs `import-js/no-extraneous-dependencies`. `eslint-plugin-tsdoc` moves to 0.5.4.

## 1.0.0

### Major Changes

- d43d0d0: Move shared lint rules into `@toruslabs/oxlint-config-typescript`. Add React, Vue, and Node packages that extend it. Remove `@toruslabs/torus-scripts/lint` and `/vue-lint`; keep `/fmt`. Remove the `@toruslabs/eslint-config-*` packages. Keep Tailwind v4 checks as an independent opt-in `tailwindLintPreset` fragment. The React and Vue packages each export their own copy, so Vue consumers do not need the React package. The Vue preset uses Vize's `incremental` preset with eight template rules that fixture tests prove, exported as `vueTemplateRules`. `vp lint` can skip template-only `.vue` files, so those files need a separate task.

  Restore the custom rules from the old ESLint packages. The TypeScript preset blocks all `console` calls, reports unused arguments after the last used one, and runs `no-useless-constructor`, `tsdoc/syntax`, `simple-import-sort/exports`, and `import/no-extraneous-dependencies` (as `import-js/`). Local `torus/type-names` and `torus/member-ordering` rules replace the `@typescript-eslint` rules, which cannot load with TypeScript 7. Vue keeps its stricter unused-variable options. Node adds `n/no-unsupported-features/es-syntax` for Node >=24. Oxfmt still sorts imports. This does not close the other known ESLint rule gaps.

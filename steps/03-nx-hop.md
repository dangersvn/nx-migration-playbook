# Step 3: Execute Nx Version Hop

## Purpose

Migrate from one Nx major version to the next. Repeat this step for each hop in the migration path.

## Pre-Check: Verify Target Package Exists

For Nx 19 and below, verify `@nrwl/*` packages exist for the target version:

```bash
npm view @nrwl/angular@<target-version> version 2>&1
```

If the version doesn't exist, use the previous patch. Example: `19.8.15` → use `19.8.14`.

For Nx 20+, `@nrwl/*` packages are removed entirely — skip this check.

## Commands

### 1. Run nx migrate

```bash
npx nx migrate nx@<target-version>
```

This updates `package.json` and generates `migrations.json`.

### 2. Fix Version Mismatches (if needed)

If the target version has `@nrwl/*` issues:

```bash
sed -i 's/<broken-version>/<working-version>/g' package.json
```

### 3. Install Dependencies

```bash
npm install --legacy-peer-deps
```

If `npm install` fails with `ETARGET` errors, try a clean install:

```bash
rm -rf node_modules package-lock.json
npm install --legacy-peer-deps
```

### 4. Run Migrations

```bash
npx nx migrate --run-migrations
```

This applies all code transformations (Angular schematics, Nx workspace migrations, ESLint config updates, etc.).

### 5. Clean Up

```bash
rm -f migrations.json
```

### 6. Commit the Hop

After verification passes (Step 4), commit all changes from this hop:

```bash
git add -A
git commit -m "chore: migrate nx <from-version> → <to-version> (hop <N>)"
```

This creates a checkpoint for each hop so you can:
- See exactly what changed per hop in git history
- Roll back to a specific hop if a later one fails
- Review changes incrementally in PRs

## Known Issues Per Hop

### Nx 18.x → 18.3.5 (patch hop)

- Minimal changes. Angular CLI version updated to ~17.3.
- Peer dependency conflicts may occur — use `--legacy-peer-deps`.

### Nx 18.3.5 → 19.8.14

- `@nrwl/*` packages may not exist for all 19.x patch versions.
- ESLint `no-extra-semi` rules migrated out of Nx config into user config.
- Workspace data directory moves to `.nx/workspace-data`.
- `@typescript-eslint/utils` may be added as a dependency.
- Angular updated to 18.x with HTTP provider migration.

### Nx 19.8.14 → 20.8.4

- `@nrwl/*` packages completely removed from the ecosystem.
- Angular standalone flag becomes explicit (`standalone: true` removed from standalone components, `standalone: false` added to non-standalone ones).
- Module Federation imports change from `@nx/angular` to `@nx/module-federation`.
- `useLegacyCache: true` set in `nx.json` (legacy cache deprecated, removed in Nx 21).
- Component style budgets may need adjustment (nx-welcome component exceeds 4KB default).
- Angular CLI updated through 19.0 → 19.1 → 19.2.
- `@angular-eslint` prefer-standalone rule may be disabled.

### Nx 20.8.4 → 21.3.12

- Legacy cache (`useLegacyCache`) removed — Nx 21 uses the new cache only.
- Angular 20: signal-based components, new control flow (`@if`, `@for`) is the default.
- Angular 20 may migrate `NgModule`-based code toward standalone APIs.
- TypeScript updated to 5.8+.
- ESLint flat config may become the default.
- Zone.js may become optional (zoneless change detection).
- `jest-preset-angular` v15 removes `setup-jest` import. Must update `test-setup.ts` to use `setupZoneTestEnv()` from `jest-preset-angular/setup-env/zone`. The `globalThis.ngJest` pattern is also deprecated — pass options directly to `setupZoneTestEnv()`.
- `moduleResolution` in `tsconfig.app.json` updated to `bundler`.
- `continuous` option added to serve target in `project.json`.
- Generator defaults added to `nx.json` to maintain previous Angular style guide behavior.
- `.gitignore` updated with entries for `nx-rules.mdc` and `nx.instructions.md`.
- Angular CLI updated through 20.0 → 20.1.
- `control-flow-migration` runs automatically converting `*ngIf`/`*ngFor` to `@if`/`@for` block syntax.

## Output

Update `migration-state.json` for each hop:

```json
{
  "hops": [
    {
      "hopNumber": 1,
      "fromNx": "18.1.1",
      "toNx": "18.3.5",
      "migrationsRun": ["update-angular-cli-version-17-3-0"],
      "manualFixes": [],
      "status": "complete"
    }
  ]
}
```

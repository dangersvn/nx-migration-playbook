# Skill: Troubleshooting Migration Issues

## Error: ETARGET — No matching version found for @nrwl/*

**Symptom:**
```
npm error code ETARGET
npm error notarget No matching version found for @nrwl/angular@19.8.15
```

**Cause:** `@nrwl/*` packages are compatibility wrappers. Not every Nx patch version has a corresponding `@nrwl/*` release.

**Fix:**
1. Find the latest available version: `npm view @nrwl/angular@19 version 2>&1 | tail -1`
2. Replace the broken version in package.json: `sed -i 's/19.8.15/19.8.14/g' package.json`
3. If node_modules exists from a previous attempt: `rm -rf node_modules package-lock.json`
4. Re-run: `npm install --legacy-peer-deps`

---

## Error: ERESOLVE — Peer dependency conflict

**Symptom:**
```
npm error code ERESOLVE
npm error ERESOLVE could not resolve
npm error Conflicting peer dependency: @angular/compiler@17.3.9
```

**Cause:** During migration, Angular packages are temporarily at different versions. This is expected.

**Fix:** Use `--legacy-peer-deps`:
```bash
npm install --legacy-peer-deps
```

---

## Error: Budget exceeded (anyComponentStyle)

**Symptom:**
```
angular:styles/component:css exceeded maximum budget. Budget 4.00 kB was not met by 3.00 kB with a total of 7.00 kB.
```

**Cause:** The `nx-welcome.component.ts` has ~7KB of inline CSS. The default `anyComponentStyle` budget is 4KB error / 2KB warning.

**Fix (option A — increase budget):**
In `project.json`, update the production budgets:
```json
{
  "type": "anyComponentStyle",
  "maximumWarning": "8kb",
  "maximumError": "10kb"
}
```

**Fix (option B — remove nx-welcome, recommended for real apps):**
Remove the `nx-welcome.component.ts` and its reference from `app.component.ts`.

---

## Error: Cannot find module / Module not found

**Symptom:** Build fails with missing module errors after migration.

**Cause:** Stale node_modules from previous version.

**Fix:**
```bash
rm -rf node_modules package-lock.json
npm install --legacy-peer-deps
```

---

## Error: TypeScript version mismatch

**Symptom:** Build fails with TypeScript compilation errors about unsupported syntax or types.

**Cause:** TypeScript version not aligned with Angular version requirements.

**Fix:** Check what TypeScript version the target Angular version requires:
```bash
npm view @angular/compiler-cli@<version> peerDependencies
```
Then update `typescript` in `package.json` accordingly.

---

## Warning: Nx legacy cache deprecated

**Symptom:**
```
Nx is configured to use the legacy cache. This cache will be removed in Nx 21.
```

**Cause:** Migration to Nx 20 sets `useLegacyCache: true` in `nx.json` for backward compatibility.

**Fix:** This is informational. To use the new cache, remove `useLegacyCache` from `nx.json`. Not required for migration to succeed.

---

## Error: Cannot find module 'jest-preset-angular/setup-jest'

**Symptom:**
```
Cannot find module 'jest-preset-angular/setup-jest' from 'src/test-setup.ts'
```

**Cause:** `jest-preset-angular` v15 (Nx 21 / Angular 20) removed the `setup-jest` entry point. The `globalThis.ngJest` pattern is also deprecated.

**Fix:** Replace `src/test-setup.ts` contents with:

```typescript
import { setupZoneTestEnv } from 'jest-preset-angular/setup-env/zone';

setupZoneTestEnv({
  errorOnUnknownElements: true,
  errorOnUnknownProperties: true,
});
```

---

## General: Migration seems stuck or produces unexpected results

1. Verify you're on the correct Node version: `node --version`
2. Verify the Nx version: `npx nx --version`
3. Try a clean state: `rm -rf node_modules package-lock.json .nx`
4. Re-install: `npm install --legacy-peer-deps`
5. If migrations.json exists from a failed run, you can re-run: `npx nx migrate --run-migrations`

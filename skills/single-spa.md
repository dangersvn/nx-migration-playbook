# Skill: single-spa Migration

## Overview

If your micro frontend uses single-spa (via `single-spa-angular`), there are specific migration concerns at each Angular major version hop.

## Key Packages

- `single-spa` — core orchestrator
- `single-spa-angular` — Angular adapter (lifecycle hooks: bootstrap, mount, unmount)
- `single-spa-layout` — optional layout engine

## Version Compatibility

Check compatibility before each hop:

```bash
npm view single-spa-angular versions --json
npm view single-spa-angular peerDependencies
```

| single-spa-angular | Angular |
|-------------------|---------|
| 6.x               | 14-16   |
| 7.x               | 17      |
| 8.x               | 18      |
| 9.x               | 19-20   |

> **Update this table** as you discover actual version requirements. Run `npm view single-spa-angular@<version> peerDependencies` to verify.

## What to Check After Each Hop

### 1. Webpack Config

single-spa wraps Angular's webpack config. After migration, verify:
- `extra-webpack.config.js` or `webpack.config.ts` still works
- The custom builder (`@angular-builders/custom-webpack` or similar) is compatible with the new Angular CLI version

### 2. main.single-spa.ts

The entry point that registers the Angular app with single-spa. Check for:
- Deprecated Angular bootstrap APIs
- Changes to `platformBrowserDynamic` or `ApplicationRef`
- Zone.js configuration changes (Angular 20+ may affect zoneless setup)

### 3. Asset and Style Loading

single-spa apps load CSS differently than standalone Angular apps. Verify:
- Styles are still bundled correctly
- No duplicate style injection

### 4. Routing

single-spa routing adapters may need updates:
- `APP_BASE_HREF` configuration
- `EmptyRouteComponent` for unmatched routes
- Angular Router version compatibility

## Common Issues

### Build Fails After Angular Update

**Cause:** `@angular-builders/custom-webpack` version not compatible with new `@angular-devkit/build-angular`.

**Fix:** Update `@angular-builders/custom-webpack` to the version matching your Angular major:
```bash
npm view @angular-builders/custom-webpack versions --json | grep <angular-major>
```

### App Doesn't Mount

**Cause:** Lifecycle hooks changed or zone.js configuration mismatch.

**Fix:** Check `main.single-spa.ts` matches the pattern for your `single-spa-angular` version. Refer to the [single-spa-angular docs](https://single-spa.js.org/docs/ecosystem-angular/).

### Multiple Apps Conflict

**Cause:** Shared singleton versions mismatch between host and micros.

**Fix:** All micro frontends in the single-spa root config should be migrated together, or use import maps with strict version pinning.

## Migration Checklist

After each hop, verify:
- [ ] `single-spa-angular` version compatible with new Angular version
- [ ] `@angular-builders/custom-webpack` version compatible (if used)
- [ ] `npm start` serves the app standalone
- [ ] App mounts correctly in the single-spa root config
- [ ] Routing works (navigation between micros)
- [ ] No console errors related to zone.js or lifecycle hooks

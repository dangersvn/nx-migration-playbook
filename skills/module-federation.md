# Skill: Module Federation Migration

## Overview

If your micro frontend uses Nx Module Federation (via `@nx/angular` or webpack Module Federation), there are specific migration concerns at each hop.

## Nx 18 → 19: Minimal MFE Changes

- Module Federation config remains in `@nx/angular`.
- No breaking changes to MFE setup.
- Verify `webpack.config.ts` / `module-federation.config.ts` still works after migration.

## Nx 19 → 20: Major MFE Changes

### Import Path Changes

Module Federation utilities move from `@nx/angular` to `@nx/module-federation`:

**Before (Nx 19):**
```typescript
import { ModuleFederationConfig } from '@nx/angular/module-federation';
import { withModuleFederation } from '@nx/angular/module-federation';
```

**After (Nx 20):**
```typescript
import { ModuleFederationConfig } from '@nx/module-federation';
import { withModuleFederation } from '@nx/module-federation/angular';
```

The Nx migration (`update-20-2-0-update-module-federation-config-import` and `update-20-2-0-update-with-module-federation-import`) handles this automatically.

### New Package

`@nx/module-federation` is added as a dependency. The migration `ensure-nx-module-federation-package` handles this.

### DTS (Declaration Type Sharing)

Module Federation DTS is turned off by default in Nx 20 (`update-19-6-0`). If you rely on type sharing between remotes and host, you may need to re-enable it.

### Target Defaults

Module Federation target defaults are updated (`update-19-6-1-ensure-module-federation-target-defaults`).

## Verification for MFE Workspaces

After migration, verify:

1. **Host app builds:** `npx nx build <host-app>`
2. **Remote apps build:** `npx nx build <remote-app>`
3. **Host serves with remotes:** `npx nx serve <host-app> --devRemotes=<remote1>,<remote2>`
4. **Module Federation config is valid:** Check `module-federation.config.ts` for correct imports.
5. **Shared dependencies are aligned:** All remotes and host should share the same Angular version.

## Common MFE Issues

### Shared Singleton Mismatch

If host and remotes have different Angular versions, you'll get runtime errors. Ensure all micro frontends in the federation are migrated together or use strict version pinning in shared config.

### Remote Entry Not Found

After migration, the remote entry file name or path may change. Verify the host's `module-federation.config.ts` points to the correct remote URLs.

### Webpack vs Rspack

Nx 20 introduces `@nx/rspack` as an option. The migration does NOT switch you from webpack to rspack automatically. This is a separate decision.

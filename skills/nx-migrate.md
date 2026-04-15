# Skill: nx migrate

## What It Does

`nx migrate` is a two-phase process:

1. **Phase 1: `npx nx migrate nx@<version>`** — Updates `package.json` with new versions and generates `migrations.json` containing code transformations to run.
2. **Phase 2: `npx nx migrate --run-migrations`** — Executes the code transformations listed in `migrations.json`.

## Key Flags

| Flag | Purpose |
|------|---------|
| `nx@<version>` | Target Nx version |
| `--run-migrations` | Execute migrations from migrations.json |
| `--run-migrations=<file>` | Run migrations from a specific file |
| `--interactive=false` | Skip interactive prompts (Nx Cloud, etc.) |
| `--from=<package>@<version>` | Override the "from" version for a package |

## Important Rules

1. **One major version at a time.** Never skip major versions (e.g., don't go from 18 directly to 20).
2. **Always run `npm install` between Phase 1 and Phase 2.** The migrations need the new packages installed to run.
3. **Always use `--legacy-peer-deps`** during migration because Angular packages may be temporarily misaligned.
4. **Always delete `migrations.json` after successful Phase 2.** It should not be committed.
5. **Always verify (build + test + serve) after Phase 2** before proceeding to the next hop.

## How nx migrate Determines Versions

When you run `npx nx migrate nx@19.8.14`, Nx:
- Fetches metadata for `nx@19.8.14`
- Looks at its `nx-migrations` field to find compatible versions of all `@nx/*` packages
- Looks at `@nx/angular`'s metadata to find the compatible Angular version
- Updates all of these in your `package.json`

## What migrations.json Contains

```json
{
  "migrations": [
    {
      "cli": "nx",
      "version": "19.2.0-beta.2",
      "description": "Updates the default workspace data directory",
      "implementation": "./src/migrations/update-19-2-0/move-graph-cache-directory",
      "package": "nx",
      "name": "19-2-0-move-graph-cache-directory"
    }
  ]
}
```

Each entry is a code transformation that modifies files in your workspace.

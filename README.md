# Nx Angular Migration Playbook

An AI-executable playbook for migrating Angular Nx workspaces from Nx 18+/Angular 17+ to Nx 20+/Angular 19+.

## Quick Start

Point an AI agent at this playbook:

> "Read the playbook at `nx-migration-playbook/playbook.json` and migrate the workspace at `<path-to-workspace>`."

The agent will:
1. Assess the workspace's current state
2. Determine the migration path (which hops are needed)
3. Execute each hop: `nx migrate` → `npm install` → `run-migrations` → verify
4. Create a PR with the changes

## Structure

```
nx-migration-playbook/
├── playbook.json              # Master plan — the agent reads this first
├── steps/
│   ├── 01-assess.md           # Audit current versions and health
│   ├── 02-pre-migration.md    # Branch, baseline, safety checks
│   ├── 03-nx-hop.md           # Execute one version hop (repeated per hop)
│   ├── 04-verify.md           # Build + test + serve verification
│   └── 05-post-migration.md   # Cleanup, commit, PR
├── skills/
│   ├── nx-migrate.md          # How nx migrate works
│   ├── troubleshooting.md     # Common errors and fixes
│   └── module-federation.md   # MFE-specific migration notes
├── templates/
│   └── migration-state.json   # Per-repo state tracking template
└── README.md
```

## Migration Paths

| Starting Version | Hops | Target |
|-----------------|------|--------|
| Nx 18 / Angular 17 | 18→18.3.5→19.8.14→20.8.4→21.3.12 | Nx 21 / Angular 20 |
| Nx 17 / Angular 16 | 17→18.3.5→19.8.14→20.8.4→21.3.12 | Nx 21 / Angular 20 |
| Nx 20 / Angular 19 | 20→21.3.12 | Nx 21 / Angular 20 |

## Tested On

- Nx 18.1.1 → 20.8.4 (Angular 17.2 → 19.2) ✅
- Node 24.12.0, npm 11.6.2

## Known Issues

See `playbook.json` → `knownIssues` for documented issues and their resolutions:
- `@nrwl/*` packages missing for certain Nx 19 patch versions
- Component style budget exceeded after Angular 19 migration
- npm peer dependency conflicts during transient states
- Stale node_modules causing ETARGET errors

## For Teams

With ~20 teams and 40-60 micro frontends:

1. **Test on one repo first** using this playbook
2. **Validate the playbook** works for your specific setup (custom webpack configs, shared libs, etc.)
3. **Roll out in waves** — migrate 2-3 repos, fix any new issues, update the playbook, repeat
4. **MFE coordination** — all micro frontends in a federation should be migrated together to avoid Angular version mismatches in shared singletons

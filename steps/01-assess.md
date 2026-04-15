# Step 1: Assess Current Workspace

## Purpose

Audit the current state of the workspace before migration. This determines which migration path to follow and ensures the workspace is healthy enough to migrate.

## Commands

### 1. Get Nx Report

```bash
npx nx report
```

Capture: Nx version, all `@nx/*` package versions, TypeScript version, Node version.

### 2. List All Projects

```bash
npx nx show projects
```

Capture: number of projects, project names.

### 3. Get Key Dependencies

```bash
cat package.json | python3 -c "import sys,json; d=json.load(sys.stdin); [print(f'{k}: {v}') for k,v in {**d.get('dependencies',{}), **d.get('devDependencies',{})}.items() if 'angular' in k.lower() or 'nx' in k.lower() or k in ['typescript','rxjs','zone.js']]"
```

### 4. Verify Current Health

```bash
npx nx run-many --target=build --all
npx nx run-many --target=test --all
```

All builds and tests MUST pass before starting migration. If they don't, fix them first.

## Output

Record results in `migration-state.json` under the `assessment` key:

```json
{
  "assessment": {
    "currentNxVersion": "",
    "currentAngularVersion": "",
    "currentTypescriptVersion": "",
    "nodeVersion": "",
    "projectCount": 0,
    "projectNames": [],
    "buildStatus": "pass|fail",
    "testStatus": "pass|fail",
    "migrationPath": "nx-18-to-20"
  }
}
```

## Decision Gate

If build or test fails → STOP. Fix issues before proceeding to migration.

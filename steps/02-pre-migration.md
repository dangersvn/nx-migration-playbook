# Step 2: Pre-Migration Setup

## Purpose

Prepare the workspace for migration with safety measures and rollback capability.

## Actions

### 1. Create Migration Branch

```bash
git checkout -b migrate/nx-<target-nx-version>
```

### 2. Ensure Clean Working Directory

```bash
git status
```

Must be clean. Commit or stash any uncommitted changes.

### 3. Record Baseline

```bash
git rev-parse HEAD > .migration-baseline-sha
```

### 4. Verify Node Version Compatibility

| Nx Version | Minimum Node |
|-----------|-------------|
| 18.x      | 18+         |
| 19.x      | 18+         |
| 20.x      | 18+         |

```bash
node --version
```

If Node version is too old, upgrade Node first.

## Rollback Plan

If migration fails at any point:

```bash
git checkout main
git branch -D migrate/nx-<target-nx-version>
```

## Output

Update `migration-state.json`:

```json
{
  "preMigration": {
    "branch": "migrate/nx-20.8.4",
    "baselineCommit": "<sha>",
    "nodeVersion": "",
    "status": "complete"
  }
}
```

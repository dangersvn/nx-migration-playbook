# Step 4: Verify Workspace Health

## Purpose

Confirm the workspace is fully functional after each migration hop. Run after EVERY hop — never skip this step.

## Commands

### 1. Build All Projects

```bash
npx nx run-many --target=build --all
```

Must succeed with zero errors. Warnings are acceptable but should be noted.

### 2. Run All Tests

```bash
npx nx run-many --target=test --all
```

All tests must pass.

### 3. Serve the Application

```bash
timeout 30 npx nx serve <app-name> 2>&1 | grep -E "(Local|bundle generation complete|Error)"
```

Must show "Application bundle generation complete" and a `Local: http://localhost:` URL.

### 4. Lint (optional but recommended)

```bash
npx nx run-many --target=lint --all
```

Lint failures are non-blocking but should be recorded.

## Failure Handling

If **build** fails:
1. Check the error output carefully.
2. Consult `skills/troubleshooting.md` for known fixes.
3. Common causes: budget exceeded, missing dependencies, TypeScript errors from breaking changes.

If **tests** fail:
1. Check if test framework dependencies are aligned (jest-preset-angular version vs Angular version).
2. Check for breaking API changes in Angular (e.g., `TestBed` API changes).

If **serve** fails:
1. Usually the same root cause as build failures.
2. Check port conflicts (another process on 4200).

## Decision Gate

- All 3 checks pass → proceed to next hop or post-migration.
- Any check fails → fix before proceeding. Do NOT continue to the next hop with a broken workspace.

## Output

Update `migration-state.json`:

```json
{
  "hops": [
    {
      "verification": {
        "buildStatus": "pass",
        "testStatus": "pass",
        "serveStatus": "pass",
        "lintStatus": "pass|skip",
        "issues": []
      }
    }
  ]
}
```

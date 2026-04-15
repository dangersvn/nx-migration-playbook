# Step 5: Post-Migration

## Purpose

Finalize the migration, clean up, and create a PR for review.

## Actions

### 1. Final Verification

Run the full verification suite one more time (Step 4).

### 2. Check Final Versions

```bash
npx nx report
```

Confirm Nx, Angular, and TypeScript versions match the target.

### 3. Clean Up Artifacts

```bash
rm -f migrations.json
rm -f .migration-baseline-sha
```

### 4. Review Changed Files

```bash
git diff --stat
```

Review the changes. Key files that should have changed:
- `package.json` — updated dependency versions
- `package-lock.json` — updated lock file
- `nx.json` — possible config changes (e.g., `useLegacyCache`)
- `project.json` — possible target/executor changes
- `.eslintrc.json` — ESLint rule migrations
- `.gitignore` / `.prettierignore` — workspace data directory changes
- `src/**/*.ts` — Angular schematic migrations (standalone flags, API changes)

### 5. Commit and Push

```bash
git add -A
git commit -m "chore: migrate nx <from-version> → <to-version>, angular <from-angular> → <to-angular>"
git push -u origin migrate/nx-<target-version>
```

### 6. Create Pull Request

```bash
gh pr create --title "chore: migrate to Nx <target-version> / Angular <target-angular>" --body "## Migration Summary

- **Nx**: <from> → <to>
- **Angular**: <from> → <to>
- **TypeScript**: <from> → <to>
- **Hops**: <number of hops>

## Verification
- [x] Build passes
- [x] Tests pass
- [x] Serve works (localhost:4200)

## Known Changes
- <list key changes from migration-state.json>

## Manual Fixes Applied
- <list any manual fixes from migration-state.json>
"
```

## Output

Final `migration-state.json`:

```json
{
  "status": "complete",
  "completedAt": "<timestamp>",
  "pr": "<pr-url>",
  "summary": {
    "fromNx": "",
    "toNx": "",
    "fromAngular": "",
    "toAngular": "",
    "hopsCompleted": 0,
    "manualFixesApplied": 0
  }
}
```

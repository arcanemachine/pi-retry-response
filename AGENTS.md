# Agent Instructions

## Workflow

Commit when a task is completed.

## Verification

Run before completion:

```bash
npm run format:check
npm run typecheck
npm run test
npm run build
npm pack --dry-run
```

## Release checklist

Before each release:

1. Update `CHANGELOG.md` with the release notes.
2. Run the sanity checks above.
3. Verify the package contents with `npm pack --dry-run`.
4. Commit the release changes before publishing.

## Commit Style

Use Conventional Commits:

- `feat: add in-progress response retry shortcut`
- `fix: strip retry trigger from provider context`
- `docs: update README shortcut configuration`
- `test: add retry regression coverage`
- `chore: format code with prettier`

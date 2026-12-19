# Commit Message Guidelines

Proper, simple commit messages for all my repositories.

## Format

```text
type: short imperative summary
```

- Keep the summary under 72 characters.
- Use imperative mood: "Add", "Fix", "Update", "Remove" — not "Added" or "Fixing".
- One logical change per commit.
- No vague messages like "update", "final", "test", or "first commit" after the initial commit.

## Types

| Type | Use for |
| --- | --- |
| `feat` | New feature or screen |
| `fix` | Bug fix |
| `docs` | README or documentation |
| `style` | UI, formatting, colors (no logic change) |
| `refactor` | Code cleanup without behavior change |
| `chore` | Config, dependencies, housekeeping |

## Examples

```text
feat: add wishlist screen to Glowora app
fix: correct checkout total calculation
docs: update README with setup instructions
style: improve profile banner colors
refactor: simplify task list widget
chore: update Flutter dependencies
```

## Before committing

1. Check `git status` and `git diff`.
2. Make sure no passwords, tokens, or demo credentials are included.
3. Write the message so another person understands the change without opening the diff.

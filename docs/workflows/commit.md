# Commit Workflow

1. Review what will be committed:

```bash
git status
git diff HEAD
```

2. Stage only the intended changes:

```bash
git add -p
# or: git add <paths>
```

3. Commit using Conventional Commits:

Format:

```
<type>[(scope)]: <description>
```

Types:
`feat:` `fix:` `docs:` `refactor:` `test:` `chore:`

Examples:

```
feat(auth): add login endpoint
fix(api): handle missing user id
docs: update commit workflow
refactor(db): extract query builder
test(auth): add login endpoint tests
chore(ci): bump node version
```

4. Confirm working tree is clean:

```bash
git status
```

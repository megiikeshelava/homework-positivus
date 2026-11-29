# Team GitHub Workflow

## Branch strategy

Use a simple GitHub Flow:

```text
main
 ├── feature/header-navigation
 ├── feature/hero
 ├── feature/services
 ├── feature/case-studies
 ├── feature/working-process
 ├── feature/team-testimonials
 └── feature/contact-footer
```

Create branches from the latest `main`. Never work directly on `main`.

## Start work

```bash
git switch main
git pull origin main
git switch -c feature/your-task-name
```

## Commit regularly

```bash
git add .
git commit -m "feat: add responsive hero section"
git push -u origin feature/your-task-name
```

Suggested commit prefixes:
- `feat:` new component or behavior
- `style:` visual styling change
- `fix:` correction
- `refactor:` restructure without changing intended appearance
- `docs:` documentation change

## Open a Pull Request

1. Open a PR from your feature branch into `main`.
2. Link the GitHub Issue (for example: `Closes #3`).
3. Explain what changed.
4. Include screenshots at the target viewport when useful.
5. Request one student reviewer.
6. Wait for feedback and address requested changes.
7. Merge only after approval and checks pass.

## Review checklist

Reviewer checks:
- Does the implementation match the assigned Figma section?
- Is HTML semantic and valid?
- Does the SCSS use the shared tokens?
- Are BEM names consistent?
- Is the SCSS in the correct partial?
- Does the component work at desktop and mobile widths?
- Are there duplicated rules or unnecessary nesting?
- Does the change break another section?
- Is the PR small and understandable?

## Merge conflicts

If `main` has changed since your branch was created:

```bash
git switch main
git pull origin main
git switch feature/your-task-name
git merge main
```

Resolve conflicts carefully, test the page, then commit the resolution and push.

Do not blindly choose "ours" or "theirs". Read both versions and agree with the relevant owner if a shared file is involved.

## Shared-file rules

- `index.html`: integration coordinator owns final section ordering. Students should edit only their assigned section and communicate before changing shared markup.
- `scss/abstracts/_tokens.scss`: changes require team agreement.
- `scss/main.scss`: integration coordinator adds module forwards/imports after confirming the partial exists.
- Component partials: each student owns their assigned partial.

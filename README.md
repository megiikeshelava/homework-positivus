# Positivus — SCSS Teamwork Assignment

A starter repository for a 5–8 person frontend team recreating the Positivus Figma landing page with HTML and SCSS.

## Quick start

Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev
```

Open `http://localhost:5173`.

In a second terminal, run Sass in watch mode:

```bash
npm run sass
```

The compiled stylesheet is `css/main.css`. Commit SCSS source files, not generated CSS unless your instructor asks otherwise.

## Before coding

1. Read [`docs/ASSIGNMENT.md`](docs/ASSIGNMENT.md).
2. Read [`docs/TEAM_WORKFLOW.md`](docs/TEAM_WORKFLOW.md).
3. Check the task backlog in [`docs/ISSUES.md`](docs/ISSUES.md).
4. Inspect the supplied Figma design and agree on shared measurements and tokens.
5. Create your own feature branch from `main`.

## Rules

- Do not push directly to `main`.
- One task = one branch = one Pull Request (small related tasks may be grouped with instructor approval).
- Every PR must be reviewed by another student.
- Do not edit another student's component without discussing it first.
- Shared tokens belong in `scss/abstracts/`.
- Component styles belong in the appropriate partial.
- Use BEM class naming.
- Avoid hardcoded colors, repeated spacing values and duplicated component styles.
- Match the reference desktop frame first, then implement the mobile frame.

## Project scripts

- `npm run dev` — run the local development server.
- `npm run sass` — compile SCSS continuously.
- `npm run build` — compile a compressed production stylesheet.

## Suggested team size

Use the role allocation in `docs/ASSIGNMENT.md`. For 5–8 students, combine or split the listed ownership areas. The integration lead is a coordination role, not permission to bypass reviews.

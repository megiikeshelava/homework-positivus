# GitHub Issue Backlog

Create one GitHub Issue per task. Assign each issue to one student and add the suggested labels. Link the resulting PR to its issue.

---

## Issue 1 — Project setup and shared design tokens

**Labels:** `setup`, `SCSS`, `team`

**Goal:** Agree and implement the shared project foundation before parallel component work.

**Tasks**
- Inspect Figma typography, colors, content width, spacing and breakpoints.
- Add agreed values to `scss/abstracts/_tokens.scss`.
- Confirm font files and image assets are available and permitted.
- Add global container and basic page styles.
- Document decisions in the project README.

**Acceptance criteria**
- [ ] Shared colors, font families, spacing and breakpoints are defined as tokens.
- [ ] No component defines its own competing global color palette.
- [ ] Font assets load correctly.
- [ ] Team has agreed on desktop and mobile reference widths.
- [ ] Token changes are reviewed by the team.

---

## Issue 2 — Header and navigation

**Labels:** `HTML`, `SCSS`, `responsive`, `pixel-perfect`

**Goal:** Recreate the Figma header.

**Tasks**
- Add logo/brand mark.
- Add navigation links in the correct order.
- Add the header CTA.
- Match alignment, spacing, typography and dimensions.
- Implement the mobile arrangement if a mobile Figma frame exists.

**Acceptance criteria**
- [ ] Header structure is semantic.
- [ ] BEM naming is used.
- [ ] Shared button and typography tokens are reused.
- [ ] Desktop spacing and alignment match Figma.
- [ ] Mobile layout matches the supplied frame or documented team decision.
- [ ] No horizontal overflow.

---

## Issue 3 — Hero section

**Labels:** `HTML`, `SCSS`, `responsive`, `pixel-perfect`

**Goal:** Recreate the hero text, CTA and illustration.

**Tasks**
- Implement heading and supporting paragraph.
- Implement CTA.
- Add the supplied illustration/image.
- Match text width and line wrapping.
- Match image size and position.
- Implement responsive stacking or layout changes.

**Acceptance criteria**
- [ ] Heading line breaks closely match Figma at the target width.
- [ ] Correct font, weight, line height and text color are used.
- [ ] Image is not stretched or distorted.
- [ ] CTA dimensions and spacing match.
- [ ] Mobile layout is usable and matches the supplied design where available.

---

## Issue 4 — Client / partner logo strip

**Labels:** `HTML`, `SCSS`, `responsive`

**Goal:** Recreate the row or strip of client logos shown in Figma.

**Tasks**
- Add each supplied logo asset.
- Match logo size and spacing.
- Implement wrapping, scrolling or alternate mobile arrangement only as supported by the design.

**Acceptance criteria**
- [ ] Correct assets are used.
- [ ] Logos preserve aspect ratio.
- [ ] Spacing and alignment match Figma.
- [ ] Mobile behavior is deliberate and has no overflow.

---

## Issue 5 — Services section and reusable service card

**Labels:** `HTML`, `SCSS`, `component`, `responsive`

**Goal:** Build the services heading and card grid.

**Tasks**
- Implement section heading and description.
- Build a reusable service-card structure.
- Support the different visual card variants in Figma.
- Match grid columns, gaps, card dimensions and internal spacing.
- Reuse shared styles instead of copying full rules.

**Acceptance criteria**
- [ ] Cards share one consistent HTML structure where practical.
- [ ] Visual variants use modifier classes.
- [ ] Grid matches Figma at desktop width.
- [ ] Mobile card layout follows the supplied frame or agreed responsive behavior.
- [ ] No duplicated styles for identical card behavior.

---

## Issue 6 — CTA banner

**Labels:** `HTML`, `SCSS`, `component`, `responsive`

**Goal:** Recreate the promotional CTA banner between major sections.

**Tasks**
- Implement heading, supporting text and CTA.
- Add the illustration if present.
- Match background, shape, padding and proportions.

**Acceptance criteria**
- [ ] Content hierarchy matches Figma.
- [ ] Button uses the shared button component.
- [ ] Image proportions are preserved.
- [ ] Banner does not cause overflow at mobile width.

---

## Issue 7 — Case studies section

**Labels:** `HTML`, `SCSS`, `responsive`, `pixel-perfect`

**Goal:** Recreate the case studies layout and cards.

**Tasks**
- Implement section heading.
- Build the case-study items.
- Match background, dividers, card spacing and typography.
- Implement responsive behavior.

**Acceptance criteria**
- [ ] Content and order match Figma.
- [ ] Card borders/dividers and spacing match.
- [ ] Repeated styles are shared.
- [ ] Text remains readable at mobile width.
- [ ] No horizontal overflow.

---

## Issue 8 — Working process section

**Labels:** `HTML`, `SCSS`, `component`, `responsive`

**Goal:** Recreate the numbered process/accordion-style section.

**Tasks**
- Implement each process item.
- Match number, title, description and icon placement.
- Reproduce expanded/collapsed appearance shown in the design.
- If interaction is required by the instructor, implement a simple accessible toggle; otherwise reproduce the static visual state.

**Acceptance criteria**
- [ ] Repeated items use consistent markup.
- [ ] Number and heading alignment match Figma.
- [ ] Borders, backgrounds and spacing match.
- [ ] Any interactive control is keyboard accessible and has an accessible name.
- [ ] Mobile layout is checked.

---

## Issue 9 — Team section

**Labels:** `HTML`, `SCSS`, `component`, `responsive`

**Goal:** Recreate the team heading and member cards.

**Tasks**
- Implement team member card structure.
- Add portraits and supplied text.
- Match card dimensions, borders, spacing and image crop.
- Implement responsive grid.

**Acceptance criteria**
- [ ] Correct images and text are used.
- [ ] Portraits use consistent aspect ratio/cropping.
- [ ] Cards align to the same grid.
- [ ] Mobile layout matches supplied design or agreed behavior.

---

## Issue 10 — Testimonials section

**Labels:** `HTML`, `SCSS`, `component`, `responsive`

**Goal:** Recreate the testimonial panel and repeated quote content.

**Tasks**
- Implement testimonial content and attribution.
- Match panel background, border, shape and spacing.
- Recreate visible pagination/navigation indicators if present.
- Do not add a nonfunctional carousel and claim it works.

**Acceptance criteria**
- [ ] Quote and attribution hierarchy match.
- [ ] Text is readable and correctly spaced.
- [ ] Panel dimensions and styling match.
- [ ] Any controls are either functional or clearly treated as decorative design elements.

---

## Issue 11 — Contact section

**Labels:** `HTML`, `SCSS`, `forms`, `responsive`

**Goal:** Recreate the contact form and accompanying illustration/content.

**Tasks**
- Use semantic `form`, `label`, `input` and `textarea` elements.
- Match radio/checkbox controls if present.
- Match field dimensions, borders, spacing and button.
- Implement mobile layout.

**Acceptance criteria**
- [ ] Every input has a programmatically associated label.
- [ ] Correct input types are used.
- [ ] Focus states are visible.
- [ ] Form does not imply backend submission if none exists.
- [ ] Desktop and mobile layouts are checked.

---

## Issue 12 — Footer

**Labels:** `HTML`, `SCSS`, `responsive`

**Goal:** Recreate the footer.

**Tasks**
- Implement logo and footer navigation.
- Add contact details and social links from the design.
- Match background, spacing, typography and divider.
- Implement mobile arrangement.

**Acceptance criteria**
- [ ] Footer content order matches Figma.
- [ ] Links are meaningful and keyboard accessible.
- [ ] Spacing and typography match.
- [ ] No horizontal overflow.

---

## Issue 13 — Integration and responsive QA

**Labels:** `QA`, `responsive`, `pixel-perfect`, `team`

**Goal:** Verify the integrated page and resolve cross-section issues.

**Tasks**
- Confirm every section is in the correct order.
- Test at 1440px and 375px.
- Compare screenshots with Figma.
- Check font loading and asset paths.
- Fix horizontal overflow and inconsistent section spacing.
- Check console and Sass compilation output.

**Acceptance criteria**
- [ ] All assigned sections are integrated.
- [ ] No Sass compilation errors.
- [ ] No missing assets.
- [ ] No horizontal overflow at target widths.
- [ ] Desktop screenshot has been compared with Figma.
- [ ] Mobile screenshot has been compared with Figma if a mobile frame exists.
- [ ] Remaining deviations are documented.

---

## Issue 14 — Final code review and cleanup

**Labels:** `review`, `SCSS`, `team`

**Goal:** Improve maintainability before final submission.

**Tasks**
- Review partial organization and module usage.
- Remove obsolete/duplicate declarations.
- Check BEM naming.
- Check shared tokens and reusable mixins/functions.
- Confirm no direct pushes to `main` bypassed the PR workflow.

**Acceptance criteria**
- [ ] SCSS modules are organized by responsibility.
- [ ] `@use`/`@forward` are used appropriately.
- [ ] BEM naming is consistent.
- [ ] No unnecessary deep nesting.
- [ ] PRs have reviewer approval.
- [ ] README explains how to install and run the project.

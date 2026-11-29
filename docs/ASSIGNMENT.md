# Assignment: Rebuild Positivus with HTML + SCSS

## Scenario

A digital marketing agency has supplied a Figma landing-page design. Your team must reproduce the page as closely as possible using semantic HTML and modular SCSS.

**Design reference:** https://www.figma.com/community/file/1230604708032389430

Check the Figma file's current availability, desktop/mobile frames, assets and license before beginning. Use the supplied design as the source of truth. Do not invent missing measurements or assets.

## Deliverable

One responsive landing page that:
- reproduces the selected Figma desktop frame at 1440px viewport width;
- reproduces the supplied mobile frame at 375px viewport width, if available;
- uses semantic HTML;
- uses modular SCSS with `@use` and `@forward`;
- uses BEM naming;
- has no horizontal overflow at the target widths;
- is integrated into the shared `main` branch through reviewed Pull Requests.

If the community file does not contain a mobile design, the team must agree on a reasonable responsive interpretation and document the decisions in the README.

## Required sections

Use the sections that actually appear in the chosen Figma page. The expected Positivus page structure is:

1. Header / navigation
2. Hero
3. Client or partner logo strip
4. Services
5. Call-to-action banner
6. Case studies
7. Working process
8. Team
9. Testimonials
10. Contact
11. Footer

The Figma design is authoritative. If its exact section names or order differ, follow Figma.

## Team allocation

### For 5 students
- Student 1: Header + navigation + shared buttons
- Student 2: Hero + client logo strip
- Student 3: Services + reusable service cards
- Student 4: CTA + case studies + working process
- Student 5: Team + testimonials + contact + footer

### For 6 students
- Student 1: Header + navigation + shared buttons
- Student 2: Hero + client logo strip
- Student 3: Services
- Student 4: CTA + case studies
- Student 5: Working process + team
- Student 6: Testimonials + contact + footer

### For 7 students
- Student 1: Header + navigation
- Student 2: Hero + client logo strip
- Student 3: Services
- Student 4: CTA + case studies
- Student 5: Working process
- Student 6: Team + testimonials
- Student 7: Contact + footer

### For 8 students
- Student 1: Header + navigation
- Student 2: Hero
- Student 3: Client logo strip + services
- Student 4: CTA + case studies
- Student 5: Working process
- Student 6: Team
- Student 7: Testimonials
- Student 8: Contact + footer

The instructor should assign one student as **integration coordinator**. This role can rotate. The coordinator checks that component branches are ready, watches for shared-file conflicts and helps maintain integration order. They do not merge their own PR without review.

## Individual responsibilities

Every student must:
1. Inspect their assigned Figma section before coding.
2. Record key measurements: width, height, spacing, typography, colors, border radius and image dimensions.
3. Create or update the relevant HTML section.
4. Write styles in the assigned SCSS partial.
5. Use shared design tokens from `abstracts`.
6. Use BEM naming.
7. Test at desktop and mobile widths.
8. Commit with meaningful messages.
9. Open a Pull Request linked to a GitHub Issue.
10. Review at least one other student's PR.

## SCSS requirements

The completed project must demonstrate:
- variables for colors, typography, spacing and breakpoints;
- at least two useful mixins;
- at least one useful SCSS function;
- `@use` and `@forward`;
- partials organized by responsibility;
- BEM class naming;
- responsive media queries;
- reusable button and card styles where appropriate;
- no unnecessary deep nesting;
- no repeated magic values where a shared token is appropriate.

Do not add a loop, function or mixin just to satisfy a count. It must solve a real repetition or consistency problem.

## Pixel-perfect acceptance

Compare the implementation with the same Figma frame and browser viewport.

Desktop reference: 1440px wide, browser zoom 100%.
Mobile reference: 375px wide, browser zoom 100%, if a mobile frame is supplied.

Check:
- overall content width and alignment;
- section order and vertical spacing;
- font family, weight, size and line height;
- text wrapping;
- image choice, crop, size and position;
- card dimensions, gaps, borders and corner radii;
- button dimensions and alignment;
- responsive behavior and overflow.

A page is not considered pixel-perfect merely because the colors look similar. Text wrapping, spacing and proportions matter.

## Out of scope

Unless the instructor explicitly adds these requirements:
- backend/API integration;
- authentication;
- real form submission;
- complex animations;
- CMS integration;
- production deployment.

Forms and navigation can be visual/demo-only, but their controls should still be semantic and usable.

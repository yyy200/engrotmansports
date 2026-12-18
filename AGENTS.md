# Agent instructions

## Project context

Eng vs Rotman Sports is a University of Toronto faculty hockey fundraiser supporting the Canadian Cancer Society. Production: https://engrotmansports.vercel.app/. Read `STYLE_GUIDELINES.md` before frontend work.

This is a static website, not a framework application:

- `public/index.html`: all page content, semantic structure, metadata, and outbound links.
- `public/styles.css`: design tokens, components, layout, and responsive styles.
- `public/img/`: existing logos, social preview image, avatars, favicons, and T leaf artwork.
- `public/fonts/`: self-hosted Alfa Slab One and DM Sans WOFF2 fonts.
- `vercel.json`: serves `public` as the output directory with clean URLs.

There is currently no package manifest, build step, JavaScript application, or automated test suite. Do not invent npm commands. Prefer small HTML/CSS changes and avoid adding frameworks, dependencies, or tooling without a concrete need.

## Frontend and UI skills to apply

- **Visual design:** preserve the collegiate hockey identity, existing palette, type hierarchy, restrained rink decoration, and donation-first hierarchy. Reuse existing tokens and component classes before adding variants.
- **Responsive CSS:** use Grid/Flexbox, fluid sizing, wrapping, and content-driven layouts. All changes must work on phones, tablets, and desktops; a desktop-only implementation is incomplete.
- **Semantic HTML and accessibility:** maintain logical heading levels and landmarks, descriptive link names, meaningful image alternatives, decorative `aria-hidden` elements, visible keyboard focus, sufficient contrast, and usable touch targets. Keep reduced-motion support.
- **Performance:** keep assets local and appropriately sized; preserve image dimensions/aspect ratios, font fallbacks, `font-display: swap`, and purposeful preloads. Avoid unnecessary scripts or third-party requests.
- **Content and SEO:** preserve canonical/social metadata and approved donation/social destinations. Update metadata when relevant content changes. Do not invent confirmed dates, venues, rosters, ticket availability, charity claims, or permissions.
- **Browser verification:** inspect rendered pages, not just source. Exercise the affected interactions, keyboard focus, and responsive layouts; capture screenshots as evidence for visual changes.

These are repository working practices, not claims that any particular external skill or plugin is installed. If relevant frontend/UI skills are available in the agent's environment, read and apply them within this project's scope.

## Local preview

Run from the repository root:

```sh
python3 -m http.server 4173 --directory public
```

Open http://localhost:4173/. Serve `public`, since asset URLs start at `/`. No production deployment is needed to preview a change. Stop your preview server when finished unless the user wants it left running.

## Verification and screenshot evidence

For every change, check the affected result and run `git diff --check`. For documentation-only changes, verify paths, commands, links, and consistency with the actual source; record that the website output is unchanged.

For any change affecting the website, also:

1. Preview locally and inspect the entire page at 320px and 390px phone widths, 768px tablet width, and 1440px desktop width. Check both 760px and 761px around the existing breakpoint. Use representative heights such as 844px for phones, 1024px for tablets, and 900px for desktops.
2. Check for horizontal scrolling, clipped or overlapping text, image distortion, awkward wrapping, and reachable donation/social links. Check the sticky nav, wrapped CTAs, matchup cards/VS badge, social cards, and footer.
3. Exercise changed controls and keyboard focus. Check reduced-motion behavior when modifying animation or scrolling. Verify local fonts/images load and inspect browser errors.
4. Save readable screenshots of affected areas at phone, tablet, and desktop sizes. For a visual change, include before/after views at comparable sizes. Attach evidence or durable links to the PR and share relevant screenshots with the user; temporary local paths alone are not accessible to GitHub reviewers.
5. Report exactly which checks passed, any existing issues, and anything that could not be verified. Do not claim screenshot or responsive validation that was not performed.

## Git, pull requests, and deployment coordination

- Inspect the working tree first and preserve unrelated user changes. Use a focused `codex/<description>` branch and commit the requested work.
- Every repository change must be submitted as a GitHub PR using `gh`. The intended PR base is **`master`**. Never push changes directly to the deployment branch or merge a PR unless explicitly asked.
- Refresh/check remote branches before selecting the base. Youssef is setting up `master` and Vercel deployment from it; do not create `master` or change Vercel settings on his behalf.
- Until `master` exists, open a **draft PR** against the existing default branch as a temporary review target. Clearly state in its description and the user handoff that it must be retargeted to `master` before merge. Once `master` exists, use it as the base for new PRs and retarget pending PRs when appropriate.
- Include the purpose, changed files/behavior, validation, and screenshot evidence when relevant in the PR description. Verify the PR URL and base after creation.
- After every change, tell the user to **text Youssef**, include the actual PR link, and explain any pending `master`/deployment setup. Do not send that text yourself.
- If authentication, network access, permissions, or another blocker prevents creating the PR, report the concrete blocker and completed local work. Never fabricate a PR URL or claim a PR was created.

## Handoff checklist

State what changed, what was tested, and any limitations. Include the PR link, its actual base if temporarily different from `master`, and the reminder to text Youssef. For UI work, include the local preview URL if still running and screenshots showing the change at relevant screen sizes.

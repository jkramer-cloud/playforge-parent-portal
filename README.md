# PlayForge Parent Resource Center — v1.0 (Phase 9 review release)

All nine development phases are implemented. This is a standalone static website for local preview and educator review, not an official school records portal. No GitHub repository or existing PlayForge files have been modified.

## Open and test

Extract the ZIP, then open `index.html` in a browser. `blade-preview.html` demonstrates the lightweight Parent Blade concept and links locally to the portal. It is not a replacement for the main PlayForge homepage. The portal works without external script libraries or a build command; the main content is embedded in `index.html`. Game artwork, games and external resources need internet access. The optional Hide remote game artwork preference stops new game-card image requests while enabled; it cannot undo earlier requests. The main PlayForge site does not load portal resources unless users follow a link to the separate portal.

## Phase 9 changes

- Eight new original learning guides: decimals/percentages, ratios/rates, coordinates, science graphs, feedback revision, shared reading, estimation and transfer from learning games. 23 homework and 11 study guides total.
- Four additional guided help questions (38 total); 225 unique searchable resources.
- Search directly from the home page, section jump menu, larger-text and high-contrast preferences, optional game-art suppression, improved focus and touch targets, and print stylesheet refinements.
- Spanish quick-start page at `#espanol`, explicitly partial; the remaining guides and search are predominantly English. Bilingual review is recommended before public release.
- 49 family-oriented catalog activities, 105 instructional guides, 28 family challenges, 16 interactive decision/practice scenarios, 22 external safety/esports directory entries, 23 esports glossary terms.
- PlayForge source catalog rechecked read-only: version 32.2, 99 total listings / 54 available, blob `b460484679323630de1d8fbefcb633dcf810f9f0`. No new available listings since the earlier snapshot. The five staff/classroom-management exclusions remain. Live deployment and individual game functionality were not verified.

## Files

- `index.html` — complete runtime, no other local file required.
- `blade-preview.html` — local concept only; optional, not required for hosting.
- `catalog.tsv` and `*-content.json` — teacher-reviewable editable snapshots, not runtime dependencies. Changes must also be incorporated in the embedded HTML before release.
- `QA-report.json` — Phase 9 automated check results.
- `RELEASE-HISTORY.md` — previous development notes; historical counts and roadmaps are superseded by this README.

## Manual deployment (only when authorized)

Suggested separate repository: `playforge-parent-portal`, owner `jkramer-cloud`. Upload extracted files to the repository root, then configure GitHub Pages from the main branch/root. The expected URL is `https://jkramer-cloud.github.io/playforge-parent-portal/` **if** the repository is created and Pages enabled; it has not been verified as live. No code changes are needed to the portal for the suggested location. Test the deployed URL before adding links to PlayForge. `blade-preview.html` is optional and can be left out of the published repository.

The main PlayForge Parent Blade should use ordinary direct links to the standalone site, with these fragments: `#home`, `#game-guide`, `#technology-academy`, `#homework-help`, `#study-skills`, `#digital-safety`, `#help-navigator`, `#family-challenges`, `#esports`, `#espanol`. Do not iframe, preload or copy the complete portal into the main site. Back to PlayForge already targets `https://jkramer-cloud.github.io/`. A production Parent Blade update is a separate future task, not included here; the approved PlayForge branding and current main-site files should be used at integration.

## Release checklist / remaining limitations

- [x] JavaScript syntax, 162 internal route smoke checks, 225 unique resource keys, all 38 issue reference sets resolve, home search, reading controls, game filters/favorites, Spanish quick start, print-media CSS, no page-level overflow on 11 routes at 320/390/768/1280 px. Prior primary content verified unchanged except additive learning/navigator updates.
- [ ] Test on real Chromebook and phone; verify keyboard and screen reader operation, browser zoom, contrast and touch targets. Not a formal WCAG audit.
- [ ] Test real local storage, reloads, printing on paper, live game/artwork links, school-managed browser restrictions and all external references. Browser sandbox blocked real navigation; QA used isolated Chromium with simulated local storage and blocked external requests. Print-media style check is not a physical print test.
- [ ] Review instructional content, safety advice, accessibility and Spanish language with appropriate school staff and bilingual reviewers. Grades are suggestions, not certified standards alignment. The portal is not medical, emergency, or official district guidance. No personal student data should be entered.
- [ ] Confirm branding, upload the standalone repository yourself and test before integrating the Parent Blade. No repository has been created, published or changed by this work.

Browser-local favorites, completion marks and preferences may be lost if storage is cleared; no account, cross-device sync or telemetry. Search is local keyword matching, not AI. External sites and games have their own privacy behavior. Links open only when selected, except optional game card artwork requests when browsing the game guide.

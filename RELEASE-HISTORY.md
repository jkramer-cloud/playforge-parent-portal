# PlayForge Parent Portal v0.8 — cumulative Phases 1–8

**Status: standalone development preview.** All eight resource sections are functional; Phase 9 release review remains. Open `index.html` locally, or open `blade-preview.html` to explore the lightweight Parent Blade concept. No changes have been made to GitHub or the live PlayForge site. No installation, login or server required for the portal itself. External links and optional game artwork require internet access.

## Phase 8: Understanding Esports

- 23 original parent guides: fundamentals, eligibility, equipment, matches, standings, brackets, forfeits, team roles, communication, sportsmanship, fair play, practice, family support, healthy habits and spectator guides for Super Smash Bros. Ultimate, Splatoon 3 and Pokémon UNITE.
- 23 searchable glossary definitions; best-of-three / best-of-five fictional match series simulator with early termination, undo and reset; four fictional decision scenarios; eight-item printable family checklist; eight external reference links.
- 217 indexed Help Navigator resources and 34 curated question paths (six new esports paths plus the prior 28). Search is local keyword/phrase matching. Navigator JSON now contains all 34 paths, including the two previous family questions.
- The school/league rules are examples, not official Naches Valley or any other school's policy. Verify current requirements and title availability with the coach. No roster data, actual scores, grades, logins, or personal details are requested. Checklist storage is optional/browser-local, without sync.
- External sources are linked, not copied: PlayVS parent introduction and middle school rulebook, AAP/HealthyChildren family media plan and multiplayer safety, ESRB ratings guide, official Nintendo and Pokémon game documentation. No partnership implied.
- `esports-content.json` is the editable content reference; the standalone HTML embeds the same data. JSON is not dynamically loaded. The separate `blade-preview.html` is a preview, not the production homepage.

## Phase 8 test record

Chromium isolated DOM rendering passed: 23 guide cards and routes, search/category filters, best-of-three early stop, best-of-five final 3–2, undo/reset, glossary search, all four scenario choices and feedback, in-session checklist/clear, eight reference links rendered, 217 indexed resources, all 34 question-path reference keys resolved, four representative esports search questions, all nine top-level routes, and mobile viewport overflow checks at 390px. No page JavaScript errors in those checks. Local-file navigation was blocked in the test environment, so actual persistent storage, print output, physical Chromebooks/phones and live external navigation were not verified. Editorial, accessibility, local-policy and branding review remain necessary before public release. English only.

## Earlier development notes (historical)

# PlayForge Parent Resource Center — v0.7 (Phases 1–7)

## Phase 7: Family Learning Challenges

Open `index.html#family-challenges`, or choose Family Challenges in `blade-preview.html`. This is a cumulative standalone preview, not an update to the live PlayForge home page.

- 28 original activities, four in each of seven categories: everyday math, STEM, words, outdoors, logic, PlayForge together, and life skills. 23 are screen-free, four require a game/device, and one has a screen-optional format. Suggested grades span 1–12 and suggested active practice time spans 10–20 minutes; some observations require a later check.
- Every activity includes materials, three instructions, a discussion question, a follow-up variation, and relevant existing PlayForge links when available. Print controls open the browser print dialog.
- Search and combined category, grade, time, format and incomplete-only filters. The featured activity rotates each local Monday across the catalog or grade-filtered subset; repeats after a cycle. Other filters apply to the activity grid, not the weekly recommendation. No penalties or enforced schedule.
- Optional local progress counts distinct completed challenges and activities marked completed during the current week. Completion may be undone for the current week. No accounts, grades, identifying information, online leaderboard, or synchronization. Data may disappear when browser storage is cleared; unavailable storage falls back to session state.
- The Help Navigator now indexes 181 resources across eight types, including 28 family challenges and the weekly challenge directory; 28 curated paths include two new family learning paths.
- `family-content.json` is the review/editable content snapshot, embedded into `index.html` at build time; editing the JSON alone does not modify runtime content. Prior content snapshots are preserved. The lightweight local Blade preview links directly to the new section. No external dependency is required for the new content itself.

## Phase 7 verification and limitations

JavaScript syntax and isolated Chromium checks passed: all 28 activity routes and three-step content, all related catalog IDs, 181 indexed resources and 28 curated paths with valid references, weekly boundary calculation, filter and completion/undo behavior using simulated storage, representative family search, all eight resource routes, existing 49 activity and 74 instructional guide counts, and 390px mobile overflow checks. External requests were blocked. Actual devices, print output, real persistent storage, external game functionality and accessibility/educator review remain outstanding. Grade ranges are editorial suggestions; outdoor and physical activities require appropriate adult supervision and age-appropriate materials. The portal remains English-only and branding is provisional. No GitHub changes or live integration. Remaining: Phase 8 Understanding Esports and Phase 9 content expansion/accessibility/usability.

---

## Prior release notes (v0.6 and earlier)

# PlayForge Parent Resource Center — v0.6 (Phases 1–6)

## Phase 6: Parent Help Navigator

Open `index.html#help-navigator`, or open the Parent Blade preview and choose Help Navigator. All previous sections are included. No GitHub or live site changes have been made.

- 26 curated problem-to-resource paths in four topics, including school technology, homework/study habits, subject learning and online safety.
- 152 indexed resources: 74 original guides, 49 existing PlayForge activities, 12 practice labs, 14 external resources, two printable planning tools and one game-guide directory. Seven resource-type filters, live search, pagination, empty-state recovery and direct links.
- Local keyword and phrase matching with basic normalization and stemming. It is not an AI assistant, does not diagnose a problem and does not guarantee relevance. Search queries are held only in page memory; no URL query strings, search-history storage or external search requests. External links are opened only on selection. No accounts or student records requested.
- `navigator-content.json` contains the editable source for curated paths embedded in `index.html`. Editing JSON alone does not update the HTML. Existing guide and game content was retained unchanged.
- Updated home shortcut and lightweight Blade preview; both link directly to the Navigator. No additional PlayForge loading dependencies.

## Phase 6 verification and limitations

Isolated headless Chromium with external requests blocked: 152 unique indexed resource keys, all curated references resolved, all 26 question paths rendered, 15 representative search queries (including no match), type filtering, clear and pagination, 89 internal navigation route smoke checks, home tile and catalog/academy regression checks, and 390-pixel mobile overflow checks passed without JavaScript page errors. Keyword search can miss synonyms and ambiguous questions. English-only. Actual Chromebook/phone use, real local storage, printing, external links, full accessibility and educator review still need testing. Phase 7 (Family Learning Challenges), Phase 8 (Understanding Esports) and Phase 9 (expansion and usability) remain to be built. No publication until explicitly authorized.

---

## Prior release notes (v0.5 and earlier)

# PlayForge Parent Resource Center — v0.5 (Phases 1–5)

## Phase 5 update: Digital Citizenship & Safety

Open `index.html#digital-safety` in a browser, or open `blade-preview.html` and select Digital Safety. The complete earlier portal is included. No repository or live PlayForge files have been changed.

- 22 original guides across six categories, with 88 practical steps, conversation prompts and references.
- Four fictional decision labs (12 decisions) with feedback and restart controls.
- Eight-topic printable family safety checklist; checks are session-only.
- 14 external resource links, featuring Common Sense Education, alongside Google, FTC, AAP, NCMEC, StopBullying.gov and Apple. Publisher pages were located through web search on December 5, 2026; external access, link stability and publisher terms may change. No external curriculum was copied or embedded.
- Guide and lab completion stored in browser-local storage where available; no student records or actual account data requested.
- `digital-safety-content.json` is the editable source copy of the content embedded in the HTML. Editing JSON alone does not update the embedded app. No external script libraries or additional runtime files required for the new section.

## Verification and limitations

Isolated Chromium rendering with simulated local storage: all 22 guide routes and completion toggles, six topic filters, search/no-results/reset, 12 lab decisions (wrong and correct options, restart), eight-item checklist and reset, 14 directory entries, mobile width checks, and earlier section route smoke tests passed with no JavaScript page errors. Earlier activity/guide counts remain 49, 26 and 26. Actual file navigation was blocked by the test environment; device testing, real persistent storage, printing, live external navigation, accessibility and educator/safety review remain outstanding. English only. Guidance is US-oriented; call 911 for immediate danger in the US. The portal is not an emergency service, official school portal, or device management tool.

## Next phase

Phase 6: Parent Help Navigator. Index the existing guides and link parents directly to relevant help using everyday problem descriptions. Keep the remaining Phase 7–8 sections as planned placeholders until built. No publishing until explicitly requested.

---

## Prior release notes (v0.4 and earlier)

# PlayForge Parent Resource Center — v0.4

Standalone Phase 1–4 preview. No changes have been made to the existing PlayForge website or any GitHub repository.

## Open

Open `index.html` in a browser, or serve this directory as a static site. No build steps, account, analytics, server, or third-party libraries. The catalog is embedded so the guide works locally without a server; game artwork and actual games require internet access. If artwork fails to load, themed icons remain visible.

## Completed

- Phase 1: responsive parent dashboard, eight navigable resource sections, direct hash links, accessible navigation, Back to PlayForge link.
- Phase 2: 49 family-oriented games, simulations and tools; grades 1–12, search, subject/type/time filters, browser-local favorites, learning skills, unique at-home discussion or practice prompts, direct links.
- Four future sections are clearly marked as roadmap previews, not finished help resources. Existing TechGuide and Class Compass are linked where relevant.
- Phase 3: 26 searchable four-step guides in six technology topics, four fictional step-by-step simulations (19 total stages), printable guide pages, local completion marks, reset and incomplete-only filtering, and direct lesson links. All guides and simulations are embedded in index.html; academy-content.json is a teacher-reviewable content snapshot, not a runtime dependency.

- Phase 4: 16 homework guides and 10 study/organization guides with three action steps, examples, parent prompts, pitfalls, progress indicators, related catalog links, print controls and local completion tracking; four fictional coaching scenarios (12 steps); a printable study routine builder with three goals and three durations. The `learning-content.json` file is an editable review snapshot; the same content is embedded in `index.html`.

## Catalog and limitations

Read-only source: https://github.com/jkramer-cloud/jkramer-cloud.github.io/blob/main/activities.json (v32.2, last updated 2026-12-03, blob b460484679323630de1d8fbefcb633dcf810f9f0). Source has 99 total listings, 54 marked available. Excluded Team Scorekeeper, Emergency Ready, Classroom Architect, ClassTempo, and Bracket Forge because they are staff/review or classroom-management oriented. Planned listings are excluded. Grade labels and approximate session lengths are based on catalog metadata; ambiguous grade bands are explicitly labeled, and some subjects are reorganized for family browsing. Individual games have not been independently play-tested; live availability and remote card artwork have not been verified. No student records, names or grades are collected. Favorites are local to the browser and may be lost if browser storage is cleared; no cross-device sync. External apps have their own storage and privacy behavior.

## Future deployment (only when authorized)

Proposed separate repository: `playforge-parent-portal`. Publish the root `index.html` via GitHub Pages manually. Expected URL if configured: `https://jkramer-cloud.github.io/playforge-parent-portal/`. Link the Parent Blade to `#home`, `#game-guide`, `#technology-academy`, `#homework-help`, `#study-skills`, `#digital-safety`, `#help-navigator`, `#family-challenges`, or `#esports` on that URL. Do not embed the portal or preload the catalog in PlayForge. The separate `blade-preview.html` (included only in the local preview package) demonstrates the lightweight dashboard and links to the local index. It is not a replacement for the PlayForge home page. Its typography and emblem are provisional, not the approved production logo.

## Remaining phase

9. Content expansion, accessibility and usability testing

Before public release, verify links, content accuracy, Chromebook and phone accessibility, and branding. School-specific guidance should be owned by the district rather than presented as official policy here.

## Phase 3 review and QA

Official Google help references are linked in each guide; key Classroom submission, guardian summary, Drive sharing, offline work, screenshots, accessibility and Chromebook troubleshooting documentation was checked during development. General guides may link to a broader help center; local school procedures and permissions are not verified. Guardian email summaries do not include grades. The four fictional practice activities use simplified original interfaces, not exact Google screenshots or live accounts. English only in this release. No credentials, uploads or student records are collected. Completion marks are self-reported and browser-local, not synced or graded.

Headless Chromium rendered the HTML using set_content because local file and localhost navigation were blocked by the test environment. Tests passed: eight home tiles, 26 lesson routes and four steps each, all 19 simulation stages and incorrect-choice feedback, guide search/category and incomplete filters, simulated storage round-trip, 49-game catalog and grade filtering regression, mobile-width overflow check, simulation restart and Blade link target. External requests were blocked during tests. Actual persistence in normal browser profiles, deployed link availability, printing output, school-managed Chromebooks and real phones require manual verification.

## Phase 4 review and QA

- Grade ranges are editorial suggestions rather than verified curricular alignment. The original game catalog and Phase 3 technology content remain unchanged. All new resource links reference IDs in that catalog; game behavior and deployed availability remain unverified.
- Further reading for study strategies: https://ies.ed.gov/ncee/wwc/PracticeGuide/1 ; secondary writing: https://ies.ed.gov/ncee/WWC/PracticeGuide/22 . These educator-facing IES practice guides inform selected topics, not every original parent example.
- Completion marks are separate from Academy completion and game favorites; reset is section-specific. Routine checkmarks are session-only. No real assignments or student identifiers are requested, and no integration with school grades or Class Compass data is implemented.
- Headless Chromium passed 26 lesson routes, all 12 scenario steps with incorrect-choice feedback, nine goal/duration combinations with correct time totals and checkbox/reset behavior, search/topic/grade filters, a simulated completion write, all 49 catalog cards and 26 technology guides, eight home tiles and mobile-width overflow checks. JavaScript syntax check passed. Test used set_content and simulated storage; external requests blocked. Physical device, print output, real persistence, live links, accessibility and educator review remain outstanding.
- English-only preview; branding remains provisional. No GitHub changes or PlayForge integration.

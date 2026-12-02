# Focused visual readability refinement

2 December 2026 · `codex/editorial-integration`

This is one presentation pass on the accepted integration version 3. The only application source changed is `client/editorial-system.css`. No JavaScript, form markup, manuscript, control type, exercise data, scoring, persistence/recovery, synthesis, export code, authentication, payment setting, schema or migration changed.

## Colour and type roles

| Role | Treatment |
| --- | --- |
| Primary text and customer answers | Deep charcoal `#30332f` |
| Instructions and secondary information | Warm grey `#68665f` |
| Brand, action and focus accent | Brown `#80634f` |
| Saved status and progress | Dark muted sage `#49634e` |
| Surfaces | Soft white `#fffdf9`, ivory `#f7f5f0` and a restrained neutral selection surface |
| Input boundaries | Neutral `#8d8c82`, distinct from the lighter decorative rules |

Existing editorial title typography remains. Section headings use 24px on mobile and 26px on desktop; questions use 17px medium/semibold charcoal; instructions and saved answers use 16px; supporting text and regular control labels use at least 14px. The approved compact One-Glance statement and expressive Master typography remain intact.

## Focused changes

- Actual manuscript paragraphs and headings receive a consistent hierarchy, reading width and paragraph rhythm. Matrix row labels no longer compete with the page title.
- Duplicate response, gallery and Blueprint publication borders are removed. Information uses quiet neutral surfaces; inputs, selected states, focus rings and required review prompts retain clear boundaries.
- Questions, recorded answers, captions, provenance and actions have distinct colour/weight roles. Brown no longer supplies the general text colour.
- Mobile chapter links form a compact, horizontally scrollable row; every existing link remains available. Important action buttons retain full mobile width and generous touch height.
- Mobile gallery titles/counts wrap into a clear grid. All existing photos, reference drawers, annotations and evidence collections remain available.
- No instructional text was removed or newly hidden, and no new accordions or interaction stages were introduced.

## Verification

[Computed-style QA](VISUAL-READABILITY-QA.json) covers journey overview, discovery steps 12/38, One-Glance step 68, full Blueprint, focused editing and independent Compass at 360, 390, 430, 768 and 1280px: **35 cases, zero errors; 865 typography checks and 3,387 inspected text-contrast checks passed**. The lowest tested palette contrast was **4.63:1**. The QA stylesheet hash matches the final application stylesheet.

This uses the actual client and CSS with synthetic in-memory responses. A temporary inspection copy normalizes equivalent `@media(` syntax to `@media (` for HappyDOM's parser. Product CSS and markup are not altered by the inspection. Native layout geometry, clipping, actual font rasterization, screenshots, touch targets in a physical browser and on-screen keyboards are not established by these checks.

Browser control is unavailable in this chat. The [Sites workflow](skill://plugin_connector_1p_689987207de08191979cf68eca2941c6/sites/SKILL.md) says, “If `cua_repl.js` is unavailable, skip browser QA: do not start a preview server, install a browser, or improvise another browser-control path.” Native visual acceptance therefore remains with the owner on the existing private preview. No screenshot or native-browser pass is claimed.

Production build passed. The existing complete regression suite passed **137 tests, zero failures and zero skips**, including upgrade compatibility, encrypted recovery, the full 68-step journey, selection controls, photo handling, confirmation/inheritance and PDF exports. The compiled client was compared with the accepted version 3 client: its only byte-level difference is the embedded release identifier.

## Publication boundary

The existing owner-private integration preview was updated successfully:

**https://inherfashion-integration-review.fabulousloon.chatgpt.site**

- Integration preview version: **4**, separate from the original version 4 Site.
- Application source: `f4fa8bb87b14a18490309ca930dc78f5dcb140e5`.
- Published source: `dc6ff1034500872491d4c24ad2b95d492a2470e6`.
- Deployment: `appgdep_6b100ffcd6e881918c858e997510c748`, `succeeded`.
- Release ID: `cbd8544a229504e96ba5465a4b4a4b7945ef2c7026694f6664ce844cefaafd80`.
- Actual hosted CSS SHA-256: `6726a49e847737c6bdb6eeff20e4e97ba3d017327e63533a7fa429b052450435`, matching the tested CSS.
- Actual hosted HTML, release metadata, JavaScript and CSS agree. Hashed assets retain immutable private caching; fixed aliases remain `no-store`; previous-hash redirects still work.
- Both access policies match their pre-publication values: revision 1, one allowed owner and zero external visitors. The original Site remains on its unchanged version 4.

No customer-record or photograph writes were performed. Authentication/payment settings and database structures were unchanged. Save existing work and use the existing safe update action or reload normally to load the stylesheet. Final native mobile/desktop visual approval remains with the owner; the browser-verification limit above still applies.

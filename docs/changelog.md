# Changelog: blood-managment-admin

Newest first. One line per change: date, what changed, and the doc or code it touches.

| Date | Change |
| --- | --- |
| 2026-11-15 | The company has no title any more (Business Central removed it): the sidebar, login screen, footer and tab title show the company name. The tab icon is the company favicon when it has one, otherwise the logo (`faviconUrl` in the site info; `SiteContext`, `lib/favicon.ts`); `Site.company` is `{ name, logoUrl, faviconUrl }`. Files: `api/schemas.ts`, `context/SiteContext.tsx`, `components/layout/Sidebar.tsx`, `features/auth/AuthLayout.tsx`; 1 new test. |
| 2026-11-13 | Docs moved into this repository (`docs/`) and a `SUMMARY.md` added. |
| 2026-11-13 | Added feature, flow, guide and base-theme design docs. |
| 2026-11-14 | MUI removed: in-house form inputs (decision 0001); SUMMARY, design tokens and shell docs updated. |
| 2026-11-14 | Font changed to Inter for everything (was Hanken Grotesk and JetBrains Mono); theme file, index.html, design tokens and SUMMARY updated. |

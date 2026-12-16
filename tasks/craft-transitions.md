# Craft transitions across ERP, CMS and website

Branch `claude/craft-transitions`, from `origin/main` at 6881562.

## Rules
- Build once in `packages/shared`, adopt everywhere. CSS first; no new dependency.
- Motion never delays work. Marks grids, attendance pills, fee grids, row
  selection and wrapped filter chips stay instant.
- Reduced motion is respected by every piece.
- A progress bar shows a number only when the number is real.

## Shared pieces
- [x] `ui/switch` — toggle squash (`SettingsSwitch` now uses it)
- [x] `ui/hold-button`, `ui/confirm-action` — hold to confirm, replaces `confirm()`
- [x] `hooks/useMagnetic` — magnetic button
- [x] `ui/glide-indicator`, `ui/tabs` — tab pill glide
- [x] `ui/skeleton-handoff` — skeleton handoff
- [x] `ui/progress-button` — button to progress
- [x] `ui/search-input` — search expand (widens on focus, never hides)
- [x] `VelocityTilt` — velocity tilt
- Origin-aware menu: `dropdown-menu` and `select` already did this

## Rollout (one subagent each, no shared files)
- [x] ERP exams
- [x] ERP people, administration, reports, calendar
- [x] ERP academics, transport, timetable
- [x] ERP fees and Ask
- [x] ERP teacher, student and parent portals
- [x] CMS
- [x] Website and shared components

## Left for `feat/website-redesign`
Hero, navbar, footer and home-page cards: that branch replaces these layouts.

## Verification
- [x] typecheck, lint (0 errors), all `check:*`, production build of all three apps
- [x] browser: shared pieces, website gallery, curriculum, contact, assistant
- [x] browser: ERP exam setup, houses, students, dues, change requests; CMS
  site media, contact, gallery (admin sign-in)
- [ ] browser: parent, student and teacher portals (need those logins; code
  reviewed only)

Found and fixed in the browser: the glide mark slid in on page load when tabs
arrived late; Site Media card titles were squeezed to one letter on a phone.

## Also changed
- `apps/website` React 19.2.0 -> 19.2.4, matching the other apps. Two copies of
  framer-motion were being bundled, and `MotionConfig` reached only one.
- Site Media "Reset Default" now confirms; it deletes the custom image.
- Holds are only for what cannot be undone. Unpublish, discard changes, grant
  and approve stay a normal click.

## Second round (user feedback)
- [x] Search expand: every page-level search now uses `SearchInput` (208px at
  rest, 352px in use), last in its toolbar so nothing beside it moves. Full
  width on a phone. Searches inside dialogs, sidebars and menus keep filling
  their panel.
- [x] Password reset is a normal click.
- [x] ERP and CMS browser-tab icon: setting `metadata.icons` had been hiding
  `app/icon.png`.
- The list had nine transitions; there is no tenth.

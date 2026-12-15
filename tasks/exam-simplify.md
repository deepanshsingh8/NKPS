# Exam module simplification

Branch `claude/exam-simplify` (worktree). Goal: fewer places to go, one class +
exam choice, and a hub that says what is left to do — without changing what any
screen saves.

## What was wrong

- 17 sidebar links in 5 nested groups for what is really 5 jobs.
- 11 copies of "load classes + exams, show two dropdowns". Seven of them forget
  the choice when you leave, so one exam cycle means picking the same class and
  exam again and again.
- `/exams` is 17 tiles that repeat the sidebar and report nothing.
- Publish fires on one click with no confirmation, and asks for a re-finalize
  reason through `window.prompt`.

## Guard rails

- Every URL stays. Bookmarks, guide links and redirects keep working.
- No change to who may open what (`permissions.ts` mappings are only added to,
  never loosened). The first stage also had "no migration, no change to an
  existing API route"; the database audit below replaced that.
- Screens that only ever worked on the current session stay that way: their
  APIs read `student_enrollments.status = 'active'`, so a past year would come
  back silently empty.

## Plan

- [x] `lib/exam-nav.ts` — the five jobs and their tabs, one source for sidebar,
      tab strip and hub
- [x] Sidebar links can own `tabs`: permission-filtered, searchable by name,
      and landing on the first tab the user may open
- [x] `exams/layout.tsx` — tab strip + one shared session / class / exam bar
- [x] Move each screen onto the shared bar and delete its own copy
- [x] `/exams` — progress board: every class for one exam, what is done, what
      is next (new read-only route `/api/exams/progress`)
- [x] Publish: confirm by name, re-finalize reason in a dialog
- [x] Admit Cards opens on Generate once a template exists
- [x] Edit marks: previous / next student
- [x] Guide entries updated; guide check reads the tab registry too
- [x] typecheck, lint, check:guide, check:mobile, check:colors, check:pwa
- [x] Browser pass as admin and as a limited editor, against a local fake
      database (the dev env points at production)

## Stage 2 — database audit

- [x] Trace every exam read and write, per role (read-only)
- [x] Saves: one shared set of checks (`lib/marks-entry.ts`), published marks
      protected, replace = add first and then remove
- [x] Calculations: class maximum, best-of per subject, promoted students kept,
      reads past 1,000 rows, a failed read stops instead of scoring zero
- [x] Grids do not open blank when loading fails, and send only what changed
- [x] Teacher screens offer only the exams their class sits
- [x] Migration 142 written and mirrored; tested on a throwaway Postgres
- [ ] Deploy the code, THEN apply migration 142 to both databases

## Review

- All repo checks and the ERP production build pass. About 55 API checks as
  admin, editor and teacher pass against a fake database. The changed screens
  were opened in a browser as admin and teacher.
- Migration 142: 18 read and 12 write checks, by role, behave as intended on
  Postgres 14. Not run on Supabase itself.
- Not tested: the database functions that store a finalized marksheet (the fake
  database has none), and real data volumes.
- Policy questions for the school, and the audit's findings, are kept outside
  the repository.
- Known leftovers: the teacher grid cannot clear a saved mark; portals say "No
  results" when loading fails; `supabase-schema.sql` has statements that refer
  to objects created later in the file, so a fresh install reports errors.

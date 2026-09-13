---
phase: quick-mobile-optim
plan: '01'
type: execute
wave: '1'
depends_on: []
files_modified:
  - app/javascript/dashboard/routes/dashboard/leads/pages/LeadsIndex.vue
  - app/javascript/dashboard/components/kanban/KanbanBoard.vue
  - app/javascript/dashboard/components/kanban/StageColumn.vue
autonomous: true
requirements: []
must_haves:
  truths:
    - Leads page header actions collapse gracefully on mobile
    - Kanban columns scroll horizontally on mobile without overflow
    - List view table columns collapse to priority data on mobile
  artifacts:
    - LeadsIndex header responsive (buttons collapse/hide on small screens)
    - KanbanBoard has mobile-aware column sizing
    - List table uses responsive column visibility
---

<objective>
Optimize the leads page and its components for mobile by applying the same responsive patterns used in other well-optimized Chatwoot pages (InboxList, ContactsIndex, settings pages).
</objective>

<execution_context>
@C:/Users/max/Documents/GitHub/chatwoot/app/javascript/dashboard/routes/dashboard/leads/pages/LeadsIndex.vue
@C:/Users/max/Documents/GitHub/chatwoot/app/javascript/dashboard/components/kanban/KanbanBoard.vue
@C:/Users/max/Documents/GitHub/chatwoot/app/javascript/dashboard/components/kanban/StageColumn.vue
</execution_context>

<tasks>

<task type="auto">
  <name>Task 1: Optimize LeadsIndex header for mobile</name>
  <files>app/javascript/dashboard/routes/dashboard/leads/pages/LeadsIndex.vue</files>
  <action>
    Study how InboxListHeader.vue and ContactsBulkActionBar.vue handle mobile header actions.
    In LeadsIndex header (lines 744-808):
    - The "Manage Stages" button (lines 798-806) should be hidden on mobile: add `hidden md:inline-flex` class.
    - The stage filter button (lines 750-767) should remain visible but could use a more compact label on mobile — keep as-is since the Button component already handles size.
    - The view toggle button group (lines 769-795) — apply `hidden sm:flex` to the entire group and add a mobile icon-only toggle that switches views.
    Pattern to follow from ContactsBulkActionBar.vue line 130: `[&>span:nth-child(2)]:hidden sm:[&>span:nth-child(2)]:inline` — hide secondary labels on mobile.
  </action>
  <verify>pnpm eslint --quiet app/javascript/dashboard/routes/dashboard/leads/pages/LeadsIndex.vue</verify>
  <done>Header "Manage Stages" button hidden on mobile; view toggle hidden on small screens; no horizontal overflow in header</done>
</task>

<task type="auto">
  <name>Task 2: Add mobile column sizing to StageColumn</name>
  <files>app/javascript/dashboard/components/kanban/StageColumn.vue</files>
  <action>
    StageColumn has fixed `w-70` (280px) defined in both the class attribute (line 92) and the scoped style (line 187).
    On mobile, columns should be narrower or allow full horizontal scroll within the KanbanBoard wrapper.
    Change the class attribute (line 92) from `w-70` to `w-70 md:w-70` (unchanged on md+) but add a mobile-only narrow card mode:
    - Update StageColumn to accept a `compact` prop (Boolean, default false).
    - When `compact=true` (for mobile), use `w-60` instead of `w-70`.
    - In KanbanBoard.vue, pass `:compact="true"` when viewport is mobile (use CSS media query or a computed from window.innerWidth via useBreakpoint or similar pattern).
    Alternatively, follow the simpler pattern: keep `w-70` as base and add `lg:w-70` — the `overflow-x-auto` on KanbanBoard already handles scroll. Ensure the board container has `max-w-full` and the StageColumn uses `flex-shrink-0` (already set) so it compresses correctly.
    The key fix: ensure the kanban-board-wrapper in KanbanBoard.vue has `max-w-full` and the board itself uses `min-w-full md:w-auto` to prevent overflow.
  </action>
  <verify>pnpm eslint --quiet app/javascript/dashboard/components/kanban/StageColumn.vue app/javascript/dashboard/components/kanban/KanbanBoard.vue</verify>
  <done>Kanban columns respect container width on mobile with horizontal scroll; StageColumn accepts compact prop</done>
</task>

<task type="auto">
  <name>Task 3: Make LeadsIndex list table mobile-responsive</name>
  <files>app/javascript/dashboard/routes/dashboard/leads/pages/LeadsIndex.vue</files>
  <action>
    The list view table (lines 917-1132) shows 8 columns: checkbox, Name, Email, Company, Phone, Stage, Last Activity, Created.
    On mobile, many of these overflow. Follow the pattern from InboxItemHeader.vue lines 137 and 146: `[&>.truncate]:hidden md:[&>.truncate]:block`.
    Apply responsive column hiding:
    - Email column (line 947-962): add `hidden md:table-cell` — hide on mobile.
    - Company column (line 964-968): add `hidden md:table-cell` — hide on mobile.
    - Phone column (line 970-974): add `hidden lg:table-cell` — hide on smaller screens.
    - Last Activity column (line 993-1008): add `hidden lg:table-cell` — hide on smaller screens.
    - Created column (line 1010-1025): add `hidden md:table-cell` — hide on mobile.
    Keep Name, Stage as visible on all sizes. Checkbox and the row click handler remain functional.
    The table wrapper (line 918): ensure `overflow-x-auto` is present (it has `overflow-auto` which should be `overflow-x-auto` — fix this too).
  </action>
  <verify>pnpm eslint --quiet app/javascript/dashboard/routes/dashboard/leads/pages/LeadsIndex.vue</verify>
  <done>List table columns collapse responsively on mobile; only Name, Stage, and essential columns visible on small screens</done>
</task>

</tasks>

<verification>
Open the leads page in Chrome DevTools mobile view (375px width). Verify: (1) header has no horizontal scroll, (2) kanban board scrolls horizontally with readable narrow columns, (3) list view shows only Name, Stage, checkbox columns.
</verification>

<success_criteria>
- No horizontal overflow in leads page header on mobile
- Kanban board horizontally scrollable on mobile with readable column widths
- List view table collapses to priority columns (Name, Stage) on mobile
- All ESLint checks pass
</success_criteria>

<output>
Create `.planning/quick/260913-qba-the-leads-page-and-its-components-are-no/SUMMARY.md` when done
</output>

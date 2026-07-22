## QA Validation Checklist

Scope: Validate `index.html`, `style.css`, `script.js` — CRUD, Search, Filters, Dashboard, CSV Export, and Local Storage.

### CRUD
- [ ] Create - Valid: Fill form (`Test Case ID`, `Title`, `Priority`, `Status`, `Description`) → Save. Expected: New row appears in table, dashboard counts update, record stored in localStorage.
- [ ] Create - Duplicate ID: Create using existing `Test Case ID`. Expected: Validation prevents save and shows alert/error.
- [ ] Read/List: Load page. Expected: All saved cases from localStorage are listed and match stored data (IDs, titles, chips).
- [ ] Edit: Click Edit on a row → change fields → Update. Expected: Table updated, dashboard counts reflect new status/priority, localStorage updated.
- [ ] Delete: Click Delete → confirm. Expected: Row removed, dashboard counts update, localStorage no longer contains record.
- [ ] Form Validation: Attempt save without `ID` or `Title`. Expected: Prevent save and show appropriate message.

### Search
- [ ] Search by ID (exact): Enter full `TC-###` → search. Expected: Only matching item(s) visible.
- [ ] Search by Title (partial, case-insensitive): Enter partial title (mixed case) → search. Expected: Matches shown, case-insensitive.
- [ ] No Results: Search for non-existing string. Expected: Table shows friendly 'No test cases found.' message.
- [ ] Live Update: While search active, add/edit data. Expected: Results update correctly when table re-renders.

### Filters
- [ ] Filter Priority: Select `High/Medium/Low`. Expected: Only cases with selected priority show.
- [ ] Filter Status: Select status. Expected: Only matching status rows show.
- [ ] Combined Filters + Search: Set priority + status + search term. Expected: Only rows matching all criteria display.
- [ ] Reset Filters: Choose `All` for priority/status and clear search. Expected: All cases visible.

### Dashboard
- [ ] Counts Accuracy: Inspect dashboard on load. Expected: `Total`, `Passed`, `Failed`, `Blocked` counts equal the dataset in table/localStorage.
- [ ] Dynamic Updates: Change a case status to `Passed`/`Failed`/`Blocked` or delete/add cases. Expected: Dashboard numbers update immediately.
- [ ] Seed Data Presence: Clear localStorage, reload app. Expected: 10 sample cases auto-seeded and dashboard reflects them.

### CSV Export
- [ ] Export Generates File: Click `Export CSV`. Expected: Download starts with filename `test-cases-YYYY-MM-DD.csv`.
- [ ] CSV Content: Open exported CSV. Expected: Header row present, each record contains `Test Case ID, Title, Description, Priority, Status`.
- [ ] CSV Escaping: Add a case with commas/quotes/newlines in description → Export. Expected: CSV fields properly quoted/escaped.
- [ ] Export with No Data: Clear localStorage (for testing) → Export. Expected: Friendly alert stating no test cases to export.

### Local Storage
- [ ] Persistence: Add/edit/delete cases → Reload page. Expected: Changes persist per localStorage.
- [ ] Seed-on-empty: Clear localStorage then reload. Expected: App seeds 10 sample test cases automatically.
- [ ] Data Format: Inspect localStorage key `testCaseManager.records`. Expected: Valid JSON array of objects with fields `{id,title,description,priority,status,updatedAt}`.
- [ ] Data Consistency After Export/Delete: Export CSV then delete some records. Expected: CSV file reflects the exported snapshot (unchanged), and localStorage correctly reflects deletions.

### UI / Responsive / Accessibility
- [ ] Responsive Layout: Resize viewport to mobile/tablet/desktop. Expected: Form stacks, table remains scrollable, dashboard cards reflow.
- [ ] Action Buttons & Icons: Inspect Edit/Delete buttons on rows and buttons in header/form. Expected: Icons visible, tooltips/titles readable, clickable area adequate.
- [ ] Form Focus States: Tab through form fields. Expected: Focus styles visible and usable.
- [ ] Keyboard Actions: Use keyboard to submit form (Enter) and navigate. Expected: Form submits, interactive controls reachable.

### Regression / Sanity
- [ ] Initial Load Smoke Test: Fresh browser → open `index.html`. Expected: App loads, seeded data present, no console errors.
- [ ] Console Errors: Perform full CRUD + export flows. Expected: No uncaught exceptions in console.
- [ ] Cross-Browser: Verify in Chrome, Edge, Firefox. Expected: UI and functionality consistent.

Notes:
- Test Data: Use seeded cases plus custom cases to exercise priority/status permutations.
- Edge Cases: Long titles/descriptions, same title different ID, special characters in fields.
- Severity Tags: Mark failures against core functional checks (CRUD, persistence, CSV) as High; UI/visual mismatches as Medium.

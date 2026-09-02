# AI Decision Log

**Sprint:** 1 — Write Your First React Component Using JSX  
**Spec file referenced:** `scvhs/Spec_S01_KeepNote_Task_Page.md`  
**Files reviewed:** `src/App.jsx`, `src/main.jsx`, `src/dev/components/Header.jsx`, `src/dev/components/NoteCard.jsx`, `src/dev/components/Footer.jsx`, `src/ai/components/App.jsx`, `src/ai/components/Header.jsx`, `src/ai/components/NoteCard.jsx`, `src/ai/components/Footer.jsx`, and `index.html`

---

## Constraint Entries

### Constraint-Entry 1: Create separate `Header`, `NoteCard`, and `Footer` functional components and compose them through `App`
**Match with spec:** Yes  
**Issue:** None  
**Check:** Traced imports from `src/main.jsx` to `src/App.jsx`.  
**Fix:** No change

---

### Constraint-Entry 2: Keep the supplied task information directly in the `NoteCard` component
**Match with spec:** Yes  
**Issue:** None  
**Check:** Reviewed the component imported by `src/App.jsx`.  
**Fix:** No change

---

### Constraint-Entry 3: Use Tailwind CSS utility classes, loaded through the Tailwind CDN
**Match with spec:** Yes  
**Issue:** None  
**Check:** `index.html` loads `https://cdn.tailwindcss.com`, and the active components use Tailwind utility classes.  
**Fix:** No change

---

### Constraint-Entry 4: Use `className`, not `class`, in JSX
**Match with spec:** Yes  
**Issue:** None  
**Check:** Reviewed JSX attributes in the active components.  
**Fix:** No change

---

### Constraint-Entry 5: Use JSX inline-style object syntax for the task priority indicator
**Match with spec:** Yes  
**Issue:** None  
**Check:** `NoteCard` applies `style={{ ...priorityStyle }}` to the priority dot.  
**Fix:** No change

---

### Constraint-Entry 6: Return one root JSX element from each functional component
**Match with spec:** Yes  
**Issue:** None  
**Check:** Reviewed return statements in the active `Header`, `NoteCard`, `Footer`, and `App` components.  
**Fix:** No change

---

### Constraint-Entry 7: Keep the page static and do not add functionality beyond the exercise
**Match with spec:** Yes  
**Issue:** None  
**Check:** The active components render static content only.  
**Fix:** No change

---

## Acceptance Criterion Entries

### Acceptance-Criterion-Entry 1: The header displays the KeepNote name
**Match with spec:** Yes  
**Issue:** None  
**Check:** `src/dev/components/Header.jsx` renders `KeepNote`.  
**Fix:** No change

---

### Acceptance-Criterion-Entry 2: The page displays “Checklist Chronicles: Conquering Tasks One Tick at a Time”
**Match with spec:** No  
**Issue:** The active `App` and `NoteCard` do not render the required page heading. The unused AI `NoteCard` does contain it.  
**Check:** Reviewed the component tree rendered from `src/main.jsx`.  
**Fix:** Add the heading to the active page, preferably inside the active `NoteCard` or its containing `main` element.

---

### Acceptance-Criterion-Entry 3: One task card displays the specified title, description, category, priority, and status
**Match with spec:** No  
**Issue:** One card renders the required title, description, category, status, and a yellow priority dot, but it does not display the priority value `Medium`.  
**Check:** Compared the literals and priority indicator in `NoteCard` with the supplied task data.  
**Fix:** Add a visible `Priority: Medium` label if the priority must be textual as well as visually indicated.

---

### Acceptance-Criterion-Entry 4: The task priority indicator uses the reference visual treatment
**Match with spec:** Not reviewed  
**Issue:** The specification refers to a screenshot, but no reference screenshot is available in the project for an exact visual comparison.  
**Check:** Confirmed that the active card includes a yellow circular indicator.  
**Fix:** Compare the rendered page with the provided screenshot and adjust its size, colour, and placement if needed.

---

### Acceptance-Criterion-Entry 5: The page uses the colours and overall visual appearance shown in the reference screenshot
**Match with spec:** Not reviewed  
**Issue:** The screenshot is not included with the supplied specification or repository, so exact visual conformance cannot be assessed.  
**Check:** Reviewed the active dark-theme Tailwind colour classes.  
**Fix:** Validate the rendered page against the reference screenshot when it is available.

---

### Acceptance-Criterion-Entry 6: Header, NoteCard, and Footer are displayed together as the complete KeepNote page
**Match with spec:** Yes  
**Issue:** None  
**Check:** Reviewed `src/App.jsx` imports and rendered JSX.  
**Fix:** No change

---

### Acceptance-Criterion-Entry 7: The footer displays the copyright text and Facebook, Instagram, and LinkedIn icons
**Match with spec:** No  
**Issue:** The copyright text is correct, but the social-media marks are plain text (`f`, `◎`, and `in`) rather than Facebook, Instagram, and LinkedIn icons.  
**Check:** Reviewed `src/dev/components/Footer.jsx`.  
**Fix:** Use SVG icon elements or an approved icon library for the three social platforms.

---

### Acceptance-Criterion-Entry 8: The complete page renders successfully in the browser without console errors
**Match with spec:** Yes  
**Issue:** The production build succeeds. `npm run lint` reports four unused-`React` errors in the unused `src/ai/components` files, but these do not prevent the active page from building.  
**Check:** Ran `npm run build` successfully; also ran `npm run lint`.  
**Fix:** Remove the unused `React` imports from the AI component files to make lint pass.

---

## Summary

**Total checked:** 15  
**Issues found:** 4  
**Not reviewed:** 2

**Correct:**
- Tailwind CSS CDN setup and JSX `className` usage
- Static page scope and single-root component returns
- KeepNote header and copyright text
- Inline priority-indicator style
- Successful production build

**Main issues:**
- The required page heading is absent from the rendered page.
- The active card does not show the `Medium` priority value as text.
- Footer social icons are text stand-ins rather than icons.
- The unused AI component files cause lint errors.

---

## Reflection

The repository contains two competing component sets. The AI set includes the missing heading, but the application entry point uses the dev set. Consolidating to one `Header`/`NoteCard`/`Footer` implementation and removing the unused duplicate components would bring the solution closer to the specification and make it easier to maintain.

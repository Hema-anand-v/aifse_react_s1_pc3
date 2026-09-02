# Spec_S01_KeepNote_Task_Page.md

**Sprint:** 1 — Write Your First React Component Using JSX  
**SCVHS Mode:** Mode 1 — Hand-First + Validate AI (Foil)

---

## 1. Purpose

Build a static KeepNote task page in React using separate functional components for the Header, NoteCard, and Footer.

---

## 2. What to Build

### Header

Create a Header component that displays the KeepNote name.

### NoteCard

Create a NoteCard component that displays one task with:

- Priority: Medium
- Task: Group Project Discussion
- Description: Schedule a meeting with team members to discuss the science project.
- Category: Project
- Status: yet-to-start

The task card should follow the layout, colors, and visual style shown in the  reference screenshot.

### Footer

Create a Footer component that displays:

- © 2024 KeepNote. All rights reserved.
- Facebook, Instagram, and LinkedIn icons

### App

Create the App component to assemble the Header, NoteCard, and Footer into the KeepNote page.

---

## 3. Constraints

- Use separate functional components for `Header`, `NoteCard`, and `Footer`, and compose them through `App`.
- Keep the given task information directly in the `NoteCard` component.
- Use Tailwind CSS utility classes for styling, loaded through the Tailwind CSS CDN.
- Use `className`, not `class`, for JSX styling attributes.
- Use the inline style object syntax `style={{ ... }}` for the task priority indicator.
- Each component must return a single root element.
- Keep the implementation limited to the static page described in this specification.

---

## 4. Acceptance Criteria

- The KeepNote name is displayed in the header.
- The heading `Checklist Chronicles: Conquering Tasks One Tick at a Time` is displayed.
- One task card is displayed with the specified task title, description, category, priority, and status.
- The task card follows the colors and visual appearance shown in the reference screenshot.
- The footer displays the specified copyright text and the Facebook, Instagram, and LinkedIn icons.
- The Header, NoteCard, and Footer are displayed together as the complete KeepNote page.
- The page renders successfully in the browser without console errors.

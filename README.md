# Exercise 1: Build a KeepNote Task Page

**Sprint:** S1 — Write Your First Component Using React JSX  
**SCVHS Mode:** Mode 1 — Hand-First + Validate AI

# What This Practice Is About

KeepNote is a simple task-management application.

Build a React version of the KeepNote task page shown in the provided reference screenshot.

The page should be created using separate React functional components and assembled into a single page through the `App` component.

---

# Given Data

Use the provided **KeepNote reference screenshot** as the visual reference for the page.

Use the following task information for the task card:

- **Priority:** Medium
- **Task:** Group Project Discussion
- **Description:** Schedule a meeting with team members to discuss the science project.
- **Category:** Project
- **Status:** yet-to-start

The page contains one task card for this practice.

---

# Writing Your Spec

You write the spec yourself using any AI tool.

Before using any AI tool, your spec must include the points below. Add each one as its own **Constraint** or **Acceptance Criterion**, in your own words.

## Constraints your spec must include

- Create separate functional components for **Header**, **NoteCard**, and **Footer**, and compose them through `App`.
- Keep the given task information directly in the `NoteCard` component.
- Use Tailwind CSS utility classes for styling, with Tailwind CSS loaded through the CDN in the HTML file.
- Use `className`, not `class`, for Tailwind CSS classes in JSX.
- Use the JSX inline style object syntax `style={{ ... }}` for the task priority indicator.
- Each functional component must return a single root JSX element.
- Use the task content and visual elements shown in the reference screenshot without adding functionality beyond the requirements of this exercise.

## Acceptance criteria your spec must include

- The **KeepNote** name is displayed in the header as shown in the reference screenshot.
- The page heading **“Checklist Chronicles: Conquering Tasks One Tick at a Time”** is displayed.
- One task card is displayed with the specified task title, description, category, priority, and status.
- The task card's priority indicator is displayed with the visual treatment shown in the reference screenshot.
- The page uses the colors and overall visual appearance shown in the reference screenshot.
- The Header, NoteCard, and Footer are displayed together as the complete KeepNote page.
- The footer displays the copyright text and social-media icons shown in the reference screenshot.
- The complete page renders successfully in the browser without console errors.

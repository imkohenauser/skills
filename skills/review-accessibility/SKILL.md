---
name: review-accessibility
description: Use as baseline accessibility constraints when building, updating, or reviewing interfaces and interactions. Read when working on controls, focus, forms, or dynamic UI updates, or when asked to check accessibility, a11y, screen readers, keyboard use, or contrast. Do not use for work unrelated to interfaces or interactions.
license: MIT
---

# Review Accessibility

Use these constraints to prevent barriers that stop users from completing a task. Do not treat accessibility as an end in itself, and do not add attributes or roles to make code look compliant. When building or updating UI, apply them only to the changed scope and do not expand into unrelated audits or rewrites. In reviews, do not ask for changes when there is no barrier, and edit files only when fixes are requested.

## Precedence

Check the project's behavioral requirements and definitions first. Follow any defined terminology, interaction, focus, or error behavior; do not change defined behavior for accessibility conventions.

If a constraint conflicts with a definition, ask instead of changing it. When you cannot ask and must proceed, make only the minimum change needed to avoid blocking the task, and note what was deferred.

If the project sets no standard such as WCAG, do not aim for conformance; address only barriers that block task completion. If it sets a standard, stay within that scope. When used as part of another request, follow that request's scope and output format.

## Baseline Constraints

Check only the items relevant to the task. For dynamically assembled interfaces, check not only component definitions but also how accessibility properties pass through to the rendered output. Separate what you learned from source inspection from what you observed by operating the interface, and mark unchecked items as `Not verified`. Keep screen-reader announcements `Not verified` unless actually heard. When inspecting in a browser, check the accessibility tree for names, roles, and states, and verify they match what is shown on screen.

### Semantics and Names

- Express structure—such as headings, page title, and tables—in markup, and do not drop essential visible information or controls from the accessibility tree.
- Use links for navigation and buttons for actions; preserve native browser link behavior.
- Interactive elements have an accessible name that matches visible text. When controls share the same name, distinguish what each acts on. Roles and states match actual behavior.
- Do not add ARIA when the element already conveys its role, name, or grouping. Do not duplicate an implicit `role` or repeat visible text in `aria-label`; `aria-label` replaces the element's text as its name.
- Do not put descriptions or instructions meant for search or AI agents into ARIA attributes or visually hidden text.
- Name a landmark only when multiple regions of the same kind need to be distinguished; do not label a single `nav` or `main`.
- Match image alt text to purpose: empty for decoration, meaning for information, and action or destination for functional images.
- Do not place focusable elements inside `aria-hidden="true"`. Ensure `aria-labelledby` and `aria-describedby` targets exist.

### Keyboard and Focus

- Users can complete the task with the keyboard alone; verify focus order and visible focus.
- Keep hidden and disabled elements out of the tab order.
- For modals, check entry focus, background isolation, focus containment, Escape behavior, and focus restoration.
- After navigation, the page title and focus target are clear.
- When elements are dynamically added, updated, or removed, do not lose active focus or move it unexpectedly.

### Forms and Updates

- Inputs have associated labels and types matching the expected data. Errors are visible, linked to the input, and reachable.
- Announce only urgent changes immediately. For incremental updates, avoid fragmented announcements that interrupt operation or reading. Give users enough time to read essential messages.
- Convey loading, completion, and failure as states, not only visually.

### Visual Access

- Do not rely on color or motion alone.
- Judge contrast from the rendered result.
- Keep hit areas unobstructed by overlap or overlays. Do not require hover or a specific gesture alone to complete an action.
- Preserve function when text is enlarged or the viewport is narrowed.

### Motion and Media

- Provide a way to pause or reach content that moves automatically, updates or generates continuously, flashes, or disappears after a timeout.
- Apply reduced-motion behavior only when requested by the project, keeping necessary state cues.
- Provide captions for prerecorded video with speech and text alternatives for audio-only content.

## Output

When building or updating UI, proceed minimally only on parts not blocked by questions, and avoid unrelated findings or extra attributes. Report open questions or deferred points concisely. Keep surfacing unresolved items in related work or summary updates until they are settled.

In reviews, report only the reviewed scope, unverified items, and barriers that block the task, stating whether each is based on code inspection or observed behavior. Do not include out-of-scope recommendations or attribute-adding suggestions. If no barrier is found, say only that.

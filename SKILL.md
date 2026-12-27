---
name: goetiaui
description: Use /goetiaui to design or refine websites, apps and workflows for readable hierarchy, interaction feedback, and consistent responsive design. Use for overlapping search results, unclear controls, missing UI states, or keeping the same design usable in English and Arabic and in light and dark themes.
---

# GoetiaUI

Start with the task people came to do. For an invoice, can the cashier find the right variant, check its quantity and total, and issue the correct copy? For supplier sync, can staff tell when a check finished, which items changed and what needs review? Follow the workflow named by the user. If they ask for a review, report what you can verify and leave their site as you found it.

## Inspect the screen

- Walk the normal entry point with realistic content. Identify the first control or piece of information that gets in the user's way and the action it prevents.
- Start from the site's existing palette and components. Check the actual foreground and background colors in each theme, including muted text, badges and keyboard focus. Aim for at least 4.5:1 for ordinary text and 3:1 for large text and essential interface graphics. Preserve brand accents and make payment, stock and invoice type identifiable in words.
- Give each row a clear reading order. Keep the product name visible, place its SKU below it when the two compete, and align quantities and three-decimal KWD amounts so a cashier can compare rows. At phone width, try wrapping the longest real name before reducing type size. Use logical alignment and isolate codes and amounts in Arabic text.
- Group labels with their controls. Use the project's type and spacing scales. On a touch layout, aim for a 44px hit area around small icons and label infrequent actions such as removing a product. Check the focus indicator with the keyboard.

## Exercise the interaction

- For search, type rapidly, clear it, try an absent SKU, and pick a long result with the keyboard. Check that focus stays in the expected place, results occupy distinct lines, and a slow response cannot replace newer matches. If the screen jumps, measure the field and footer positions before and after typing.
- For a supplier log, distinguish a completed run with zero changes from a failed or partial run. Show when the run finished, include its product counts and keep changed items available for inspection. Labels and retry controls should reflect the operations the service supports.
- Preserve entered data on errors. Show confirmation near the action. For money or stock, describe when records change and expose only supported recovery actions. Use disposable data for tests that would issue an invoice, remove stock or change an order.
- Check desktop and phone layouts for the edited flow. Exercise English/LTR and Arabic/RTL when supported. In light and dark modes, verify each control stays recognizable. For animated transitions, try reduced motion and check that all information remains available.

## Deliver evidence

For a review, lead with the most consequential observed problem, the steps that expose it and a small correction. For an implementation, report the changes, interactions and viewports exercised. Identify assumptions and untested paths. Keep page redesigns and system-wide token changes within the requested scope.

## Design and interaction

Start with the primary task. Read the project DESIGN.md and existing components before introducing tokens. If no system exists, define type scale, spacing, color roles and focus states. Use references such as Awesome Design.md for principles while preserving the product identity. For generated interfaces such as OpenUI, allow only approved components, validate data and actions, and provide an accessible fallback.

Exercise rapid double activation, cancellation and return, and interrupted submissions with synthetic data. Verify uploads show limits, progress, failure and retry. Check booking dates across time zones and midnight. Verify Arabic shaping, mixed-direction numbers, keyboard focus and narrow screens. Hand server-side duplicate prevention to goetiasec and measured delays to goetiaspeed.

For a requested circular theme switch use reveal.html as a reference. Keep the existing theme storage and accessible label, respect reduced motion and test both directions.

## Source

Adapted independently from designmotionhq's *The Design System Blueprint*. Pages 2–5 cover foundations, color roles, typography and spacing. Pages 6–9 cover components, interface states, icons and motion. Page 10 provides an audit checklist. The bilingual commerce scenarios and verification steps above are Goetia adaptations. [Publisher](https://designmotionhq.com/)

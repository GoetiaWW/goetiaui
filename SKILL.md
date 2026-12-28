---
name: goetiaui
description: Use /goetiaui to design or refine websites, apps and workflows. Show all five picture examples and get the user's choice before design work. Covers responsive layouts, accessible controls, RTL/LTR and light or dark themes.
---

# GoetiaUI

## Show the choices first

Every time GoetiaUI is invoked, show the [numbered picture sheet](assets/website-details.webp) inline before proposing or applying a design. Resolve it from this skill's folder. If local images cannot be displayed, use the [public image](https://raw.githubusercontent.com/GoetiaWW/goetiaui/main/assets/website-details.webp). Also offer [playable examples](website-details.html). Keep the pictures together and use this order.

1. Morphing menu
2. Glowing edge
3. Minimal bento grid
4. Revealing footer
5. Stacking panels

Ask **Which would you like for this page? Choose one or more numbers, or “none” to keep the current style.** Then stop and wait. Do not write a design prompt, edit the site or apply an effect until the user chooses. Never preselect an option based on favorites, earlier projects or silence.

An explicit choice for this design in the current request counts. Show the sheet, acknowledge the choice and continue without asking twice. On a follow-up, keep the choice for that same design. Use only the selected effects. For a review-only request, show the sheet and give the review without making changes.

## Understand the task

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

## Website details

Use these notes after the user chooses. For a glowing edge, leave space below the image subject. Keep dense workflows quiet. A design reference never authorizes changes to a live site.

1. **Morphing menu.** Keep one panel open while switching between categories. Resize the panel to the new content and bring the incoming items in from the logical inline direction. Support keyboard navigation, touch, Escape and focus return.
2. **Glowing edge.** Let the next section rise into the photo in a broad, softly blurred curve. Pick a tint from the image and fade into the next section's actual background. Use [glowing-edge.html](glowing-edge.html) to tune the curve, glow and tint. Copy only the CSS and apply `.glowing-edge` to the following section. Keep the glow on a decorative layer with pointer events disabled. Leave text, controls and faces clear of the overlap. Check the crop at phone and desktop widths.
3. **Minimal bento grid.** Give each tile a title, one short description and a small visual. Let the visual respond to hover and keyboard focus. Keep the content and action visible on touch screens.
4. **Revealing footer.** Let the final section lift as the footer comes into view. Keep links in document order and visible on focus. Use a normal footer when it is taller than the available space.
5. **Stacking panels.** For a short sequence of services, alternate slide-in directions and stack the panels in reading order. Preserve ordinary scrolling. Use a simple vertical list on narrow screens or when content is taller than the viewport.

For reduced motion, remove sliding, resizing animations and scroll pinning. The static curve can stay. Test zoom, keyboard focus and RTL before delivery.

## Source

Adapted independently from designmotionhq's *The Design System Blueprint*. Pages 2–5 cover foundations, color roles, typography and spacing. Pages 6–9 cover components, interface states, icons and motion. Page 10 provides an audit checklist. The bilingual commerce scenarios and verification steps above are Goetia adaptations. [Publisher](https://designmotionhq.com/)

The five website details draw on [Kopp's design examples](https://www.instagram.com/reel/DheC41MNLh_/). The CSS and interactive demo are original to GoetiaUI.

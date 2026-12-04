---
name: deblomper-ui-design
description: Use when building any UI - buttons, cards, tabs, menus, forms, checkboxes, breadcrumbs, tooltips. Applies Ariakit rules for concentric radius, optical padding, pill buttons, hover menus, tabs, accessibility.
---

# deblomper UI design

## Diagnose the UI first

- Ask the user for the component, a screenshot, a link, or the code before you judge it.

- Name the exact problem in one sentence, such as a menu that closes too early or a corner that looks off.

- Check the geometry before you blame taste, because most of the faults in this method come from measurements, not style.

- Compare the rendered result with the intended spacing, radius, and alignment, and record the numbers you see.

- Keep a short list of every fault you find, then fix the highest impact fault first.

## Fix geometry with math

- Fix nested corners by geometry, not by subtracting padding alone, and test the inner and outer radius together.

- Use the same radius inside and out only when the design calls for it, and say when concentric radius should not be used.

- Fix button padding in three parts, the sides, the size, and the icon, and measure each part instead of guessing.

- Fix pill buttons by accounting for the round ends, because they steal space and push the icon off center, and use pi in the calculation when the width depends on the end shape.

- Center icons with a flexible box that aligns the icon, the text, and the box itself at any size, and do not rely on align-items center alone.

- Fix a button with explicit font size, line height, and padding, and show the numbers in the result.

- Use CSS subgrid to fix form alignment, and check the form by squinting at it to see whether labels and fields still line up.

- Use CSS only external link icons, and check the arrow at the rendered width.

- Use the corner shape property and CSS anchors for tab indicators and shaped corners when the browser support fits the project, and name the fallback when it does not.

- Use a border radius transition for tabs when a shape needs to morph, and keep it in CSS alone when no animation library is needed.

## Fix hover and navigation interaction

- Fix hover menus with five points and a 50 ms check, because a close delay makes every submenu feel slow and a safe triangle alone can kill the item under the pointer.

- Apply the same hover check to submenus, navigation bars, and hover cards.

- Show destructive actions such as close buttons always, and do not hide them behind hover, because the user can close the wrong tab.

- Keep hover for a menu open button, where hiding the control does not risk a destructive action.

- Stop a sidebar toggle from jumping around by fixing the app shell layout, and test dynamic tabs and a collapsible sidebar together.

- Give an active nav item a high contrast bar, and add room on both sides so it does not fight the scrollbar or blend into the bezel.

- Make tabs overflow cleanly by letting the list scroll without a visible scrollbar, showing chevron buttons only on sides with hidden tabs, and letting keyboard focus skip the chevrons.

- Add a fade out edge with CSS for scrollable tabs, and test touch, desktop chevrons, and keyboard use separately.

- Offer nine navigation patterns when the user is choosing a pattern, including edge bar, rail, dotted, and numbered, and ask which one they prefer before you build it.

- Keep tooltips short and tied to the icon they name, and test them on an icon only sidebar.

- Build breadcrumbs that support several separator types, icons, select buttons, and truncation, and hide adjacent separators when the pointer hovers over a boxed item.

- Build text fields with slots before and after the input, including interactive slots such as a select button, and keep the colors accessible on any background.

## Design for people and accessibility

- Start from the human mind, because AI cannot measure it, and treat that as the reason to learn design instead of copying generated output.

- Study Gestalt principles before you polish details, and name the principle behind each choice.

- Study accessibility for people, not as a checklist, and test with low vision in mind.

- Give a checked box 3 to 1 contrast against its surface, and move the contrast requirement to the edge when forcing it on the fill looks odd.

- Fix a Claude generated UI with obsessive attention to detail, and check timelines, checklists, and lists line by line.

- Keep lists simple and readable, and show the rendered Build, Test, Review, and Deploy flow when the user asks for a list component.

- Check checkbox cards, tooltips, and text fields for contrast and focus in the same pass as the visual check.

## Build with Ariakit components

- Use Ariakit hovercard and menu components when the project already uses Ariakit, because they already carry the hover rules in this skill.

- Use Ariakit breadcrumbs, tooltip, list, checkbox, and text field recipes when the user asks for one of those components, and say when a recipe is still work in progress.

- Keep the component code short and readable, and show the exact props and slots you used.

- Say when a pattern is coming soon in Ariakit and offer the closest working component instead of inventing one.

## Present the result

- Lead with the fix, then the CSS or code, then what to test next.

- Show before and after measurements for every geometry fix, such as radius, padding, or contrast.

- Ask the user whether they want the fix applied to their code, a demo, or a follow up topic.

## Alternatives for better results

- Ask for the user's stack, browser support, and design system before you choose a CSS only fix or an Ariakit component.

- Offer a small demo when a geometry fix is hard to picture from numbers alone.

## Worked examples in detail

These are worked applications of the principles above. Code marked as shown on screen is shown exactly as presented. Other code is an illustrative example that applies the same principle, and it is labelled as an example.

### 1. Hover menus

Problem: a submenu closes while the pointer is travelling from the parent item to the submenu, or it feels slow to open.

Why the usual fixes fail: a close delay makes every submenu feel slow, and a safe triangle alone can kill the item under the pointer when the pointer stops inside the triangle.

Worked example: track five points of pointer movement and check them every 50 ms. Close the submenu only when the movement shows the pointer has left the menu path. Keep the same check for submenus, navigation bars, and hover cards.

The five points are exact: the pointer plus all four corners of the submenu. Redraw that shape on every move, so the moment the pointer turns away it is out, and every straight path is safe wherever the menu opens. The close delay in fix one is half a second. The 50 ms wait when the pointer stops is a delay most people cannot notice, and then the item under the pointer wakes up.

Test: move the pointer slowly from Products to Integrations, stop halfway, move diagonally to the submenu edge, and move quickly away. The menu should stay open on the first three paths and close promptly on the last one.

Ariakit note: the Ariakit hovercard and menu components already carry these rules. Use them when the project already uses Ariakit.

### 2. Button padding

Problem: a button generated by Claude looks close, but the text and icon sit off centre and the button feels too wide or too tight.

Fix in three parts: the sides, the size, and the icon. Measure the horizontal padding, the vertical padding, and the icon box separately.

Code shown on screen:

```css
button {
  font-size: 16px;
  line-height: 1.5;
  padding: 8px 16px;
}
```

Worked example: start from that base, then set the icon to the same line height as the text, give the icon the same gap on both sides, and re-measure at the rendered size. The Claude version measured 81 by 40, while the corrected version used 14 and 16 padding values. Check the final button at 100 percent zoom and at the size it will ship at.

Side padding is top padding plus half the empty space above the letters: top padding + (line-height - cap-height) / 2, so the sides follow the text as it grows. Hand dragging the sides to 14 looks right until the text grows, when it becomes 20 on top and 14 on the sides. Vertical padding is 0.5em, so the whole button scales instead of being re-dragged to 16 at every size. The icon fix is a negative margin of top padding minus side padding, giving 8 all around at any size, instead of hand nudging it to 6px, which breaks when the text grows.

Test: compare the text baseline, the icon centre, and the left and right padding. All three should match. If one side looks wider, recheck the icon box, not the text.

### 3. Nested corners

Problem: a card inside another card looks off, even when the colours and spacing look right.

Why subtracting padding alone fails: the inner radius depends on the outer radius, the padding, and the border, and changing one number without checking the others breaks the curve.

Worked example: record the outer radius, the padding between the two surfaces, and the inner radius. Change the inner radius in small steps, render both together, and stop when the two curves look concentric. Radius values of 13, 12, 16, and 20 were tested while fixing it.

Step one, share the centre: outer radius minus padding, 12 minus 4 is 8. Step two, count the border too, because even a 1px border breaks it: 12 minus 1 minus 4 is 7. Step three, the exception most people miss: the subtraction only works for small padding. Never go below half the card's radius, 6 in the example, then ease back to the button's own radius as the edges move apart, fully back at twice the card's radius. Below that the two corners stop reading as a pair.

Know when not to use the same radius inside and out. Use the same radius only when the design calls for it, and say so in the result when you choose a different inner radius.

Test: zoom in on the corner, check the gap between the two curves at the top, the side, and the diagonal, and confirm the gap stays even all the way round.

### 4. Pill buttons

Problem: a pill button with a check icon looks off centre, because the round ends steal space.

Worked example: measure the pill as a rectangle plus two semicircles. Account for the round ends with pi in the width calculation, then centre the icon and label inside the remaining straight section, not inside the full width.

The curve cuts the two corners, and the strip to add is (1 - pi / 4) x radius. For a full pill the radius is half the height. Adding that strip to the end of the text breaks the width, the math reads 999px, so use the real radius instead, and the padding comes out at 16. The icon is fixed with a negative margin that pulls it into the padding so it is concentric, with the same space all around. The icon-side fix must work at either end: the margins only know start and end, so each part names its own room at the edge, with rules for the first child and the last child. Then it works with the icon at either end, with no icon, icon only, or reversed.

Test: check the label against the icon, the icon against the left round end, and the label against the right round end. If the icon still drifts, recheck the end shape before you change the padding.

### 5. Centering icons

Problem: an icon next to text looks off centre, even with align-items center.

Code shown on screen:

```css
.box {
  --gap: 0.75em;
  display: flex;
  align-items: center;
  gap: var(--gap);
  padding: var(--gap);
}
```

Worked example: use that flexible box for the message "Your changes are saved as a draft." Keep the gap, the padding, and the icon size in the same unit, so the box scales as one unit at any size. The wrong result is labelled "Not on the first line" to show that the first line alone is not the test.

Test: change the text size, change the icon size, and change the box size. The icon, the text, and the box should stay aligned at every size.

### 6. Active navigation item

Problem: the active item in side navigation is hard to spot.

Why the weaker fixes fail: a low contrast background is hard to spot, a heavier font weight helps but is easy to miss, and more contrast alone is still not enough for low vision.

Worked example: add a high contrast bar to the active item, then add room on both sides of the bar. Do not put the bar on the right, where it fights the scrollbar, and do not put it flush on the left, where it blends into the bezel.

Test: check the item at normal vision, at low vision simulation, and with the sidebar scrolled. The active item should be clear in all three cases.

### 7. Scrollable tabs

Problem: tabs overflow, and the user cannot tell that more tabs exist, or cannot reach them by keyboard.

Worked example: let the list scroll without a visible scrollbar, show chevron buttons only on sides with hidden tabs, and add a fade out edge with CSS so the cut off tab is visible as cut off. Let keyboard focus skip the chevrons, so tab order stays on the tabs themselves.

Test: overflow the tabs to the right, then to the left, then use touch, then use a mouse, then use only the keyboard. The chevrons should appear only where tabs are hidden, and keyboard users should reach every tab.

### 8. Checkbox contrast

Problem: a checked box fails contrast against its surface.

Rule: a checked box needs 3 to 1 contrast against its surface. Forcing that contrast on the fill can look odd, so move the contrast requirement to the edge, with the ak-layer-contrast utility in @ariakit/tailwind.

Worked example: keep the blue "Email me" checkbox, check the fill against the surface, then check the edge against the surface. If the fill fails and the edge passes at 3 to 1, use the edge as the contrast carrier and show the before and after side by side.

Test: check the unchecked box, the checked box, and the focused box, each against the same surface, and record the three ratios.

### 9. Forms with subgrid

Problem: a form with full name, billing email, and phone looks uneven, even when each field looks fine alone.

Worked example: use CSS subgrid to line up labels and fields across rows, then squint at the form to see whether the columns still line up. If a column drifts, fix the grid, not the individual field padding.

Test: check the form at desktop width, at narrow width, and with a long name and a long email address.

### 10. Corner shape and CSS anchors

Problem: a tab indicator needs to move smoothly, or a tab needs a bevelled corner shape.

Code shown on screen:

```css
corner-shape: bevel round;
border-radius: 1em 0 / 3em 0;
```

Worked example: build the moving tab indicator with CSS anchors, without an animation library, and test it on Overview, Details, and Activity tabs. Build the bevelled tab with the corner shape code above, then name the fallback for browsers that do not support it yet.

Test: move between every tab in order, then jump from the first tab to the last, and confirm the indicator and the corner shape stay smooth in both directions.

## Geometry formulas and checks in detail

Use this file when a fix needs a number, not just a principle. Every formula here is a worked application, and the test at the end of each section is what proves it.

### Nested corners

Start with three numbers: outer radius, padding between surfaces, and inner radius.

Check the corner in this order: record the outer radius, record the padding, record the inner radius, change the inner radius in small steps, render both surfaces together, and stop when the gap between the curves stays even at the top, the side, and the diagonal.

Do not change only the padding and call the corner fixed. The fix is not just subtracting padding. Radius values of 13, 12, 16, and 20 were tested while fixing it.

Use the same radius inside and out only when the design calls for it. Knowing when not to use it matters more than knowing the rule. When you choose a different inner radius, say why.

The exception: never go below half the card's radius, then ease back to the button's own radius as the edges move apart, fully back at twice the card's radius. In the example that is a floor of 6, from a card radius of 12, with the border counted, 12 minus 1 minus 4 is 7.

Example check table in words: outer radius 20, padding 8, inner radius tested at 12, then at 13, then at 16. Keep the version where the gap looks even, and show the before and after at the same zoom.

### Pill buttons

A pill is a rectangle plus two semicircles. The round ends take space that the label and icon cannot use.

```css
margin: calc(var(--r) * (1 - pi / 4) * var(--r) / var(--pill));
```

Round ends steal space, this gives true optical 16px not apparent 12px.

Worked check: measure the full width, subtract the width taken by the two round ends, centre the icon and label inside what is left, and use pi in the calculation when the width depends on the end shape. The round ends steal space and push the icon off centre, and the fix uses CSS and a bit of pi.

The exact strip is (1 - pi / 4) x radius, with the radius half the height for a full pill. Adding that strip to the end of the text breaks the width, reading 999px, so use the real radius instead, giving 16 in the example. Fix the icon at either end with first child and last child rules, so each part names its own room at the edge.

Example: an Approve pill with a check icon. Measure the icon box, measure the label, measure the left end and the right end, then centre the combined icon plus label block inside the straight section. If the icon still drifts to one side, recheck the end shape before you change the padding.

### Button padding

Fix a button in three parts: the sides, the size, and the icon.

Base code shown on screen:

```css
button {
  font-size: 16px;
  line-height: 1.5;
  padding: 8px 16px;
}
```

```css
--py: 0.5em;
--px: calc(var(--py) + (1lh - 1cap) / 2);
padding: var(--py) var(--px);
```

Worked check: set the font size and line height first, set the vertical padding to 8px and the horizontal padding to 16px, set the icon to the same line height as the text, give the icon the same gap on both sides, and re-measure at the rendered size. An earlier example showed a Claude version at 81 by 40 and corrected padding values of 14 and 16.

The formulas: side padding = top padding + (line-height - cap-height) / 2, vertical padding = 0.5em, and the icon negative margin = top padding - side padding, giving 8 all around at any size.

Check the text baseline, the icon centre, and the left and right padding at 100 percent zoom and at the shipped size. If one side looks wider, check the icon box, not the text.

### Icon centering

Use a flexible box that aligns the icon, the text, and the box itself at any size.

Code shown on screen:

```css
.box {
  --gap: 0.75em;
  display: flex;
  align-items: center;
  gap: var(--gap);
  padding: var(--gap);
}
```

```css
.icon {
  width: 1lh;
  height: 1lh;
  margin-block: calc((1lh - var(--size)) / 2);
  margin-inline: calc(var(--py) - var(--px));
}
```

Do NOT rely on align-items: center alone.

Worked check: keep the gap, the padding, and the icon size in the same unit, change the text size, change the icon size, and change the box size. The icon, the text, and the box should stay aligned at every size. Do not rely on align-items center alone, because it leaves the icon off the first line.

### Border radius transitions and corner shape

For a tab shape that morphs between Profile and Settings, use a border radius transition in CSS alone. The transition is just CSS, with the rounded tab shape morphing between the two tabs.

For a bevelled corner, use the code shown on screen:

```css
corner-shape: bevel round;
border-radius: 1em 0 / 3em 0;
```

Check browser support before you ship either one, and name the fallback in the result when support is missing.

### External link icons

Use CSS only external link icons, and check the arrow at the rendered width. The link reads "Read all of it in the full release notes" with an arrow and a 433px width marker, and the on screen prompt is "Watch the arrow."

```css
a[target="_blank"]::after {
  content: "\2060" / "";
  padding-inline-start: 1em;
  background: var(--arrow);
  mask: var(--arrow);
}
```

This keeps ↗ glued to last word, no extra span, no accessible name pollution.

Worked check: render the link at 433px, render it at narrow width, and render it at wide width. The arrow should stay aligned with the text and should not drift or clip at any width.

## Navigation and tabs in detail

### Hover menus

The three approaches are a close delay, a safe triangle, and five points with a 50 ms check.

Close delay: every submenu feels slow, because the delay applies even when the pointer is clearly moving toward the submenu.

Safe triangle: stop inside the triangle, and the item under the pointer is dead, because the triangle treats a pause as leaving the menu.

Five points and a 50 ms check: track five points of pointer movement and check them every 50 ms. Close only when the movement shows the pointer has left the menu path. The five points are the pointer plus all four corners of the submenu, redrawn on every move. The delay fix is half a second, and the 50 ms wait when the pointer stops is a delay most people cannot notice.

Apply the same check to submenus, navigation bars, and hover cards. Example: a navigation bar with Products, Solutions, and Resources, and a dropdown with Analytics, Automation, Integrations, Security, Mobile apps, and Changelog. The triangle segment draws a dotted pointer path toward a dashed submenu box, with Integrations highlighted in red when the submenu closes.

Test paths: slow move from parent to submenu, diagonal move to the submenu edge, pause halfway, quick move away. The menu should stay open on the first three and close promptly on the last.

### Sidebar and app shell

Problem: the sidebar toggle jumps around when tabs change.

Worked check: fix the app shell layout first, then test dynamic tabs and a collapsible sidebar together. Example: a notes app with All notes, Travel, Home, and Archive tabs, and a dynamic Trip tab with an animated underline, shown at 0.1 times speed, 152 ms.

Test: open and close the sidebar, add a dynamic tab, remove a dynamic tab, and switch tabs. The toggle should stay in the same place in every case.

### Active navigation

Four weaker fixes were tested in order: low contrast background, heavier font weight, more contrast, and a high contrast bar. The first is hard to spot, the second helps but is easy to miss, the third is still not enough for low vision, and the fourth is the fix.

Place the bar with room on both sides. Right fights the scrollbar, left blends into the bezel, so the bar needs space on each side.

Example: side navigation with Home, Inbox, Reports, Team, and Calendar on graph paper.

Test: normal vision, low vision simulation, and scrolled sidebar. The active item should be clear in all three.

### Scrollable tabs

Rules: let the list scroll without a visible scrollbar, show chevron buttons only on sides with hidden tabs, add a fade out edge with CSS, and let keyboard focus skip the chevrons.

Example tabs are named Overview, Activity, Members, Files, and Reports, with a fade out edge where the list is cut off.

Test: overflow to the right, overflow to the left, touch, mouse, and keyboard only. Chevrons should appear only where tabs are hidden, and keyboard users should reach every tab without landing on a chevron.

### Navigation patterns

Nine types of navigation UI are being worked on for Ariakit Recipes, including Edge bar, Rail, Dotted, and Numbered. Ask which pattern the viewer prefers before building one.

When the user is choosing a pattern, offer the nine patterns, name the trade off for each one, and ask which one they prefer before you build it. Do not pick one for them without that choice.

### Breadcrumbs, tooltips, and text fields

Breadcrumbs: support multiple separator types, icons, select buttons, and truncation. Hide adjacent separators when the pointer hovers over a boxed item. Example: a large slash separator and a Garden, Tools trail.

Tooltips: keep the tooltip short and tied to the icon it names. Example: an icon only sidebar with Inbox and Calendar, and a Calendar tooltip naming the icon.

Text fields: support slots before and after the input, including interactive slots such as a select button. Adapt to any background colour while keeping the colours accessible. Example: a Display name field with a blue avatar slot inside the input.

Checkbox cards: test the card, the checkbox, and the label together. Example: a dark frame with a Technology checkbox card pill.

### Destructive actions

Rule: show destructive actions always. Do not hide close buttons behind hover, because the user will close the wrong tab. Hover is fine for a menu open button, where hiding the control does not risk a destructive action.

Example: a code editor with api.ts, styles.css, and utils.ts, and CSS for a centred layout.

Test: hover over a tab, move away, and try to close the tab next to it. The close button should be visible before the pointer arrives.

## Accessibility and human design in detail

### Start from the human mind

AI will replace you unless you do this, and AI cannot measure the human mind, which is why it is bad at design.

Three steps: be human, because you are already 80 percent there. Study the Gestalt principles. Study accessibility, not the checklist, but the people.

Design is the process of shaping a project with people at its center, a bridge between humans, and gives theory of mind as the reason: you can tell what someone thinks and feels before they say a word, something that took hundreds of thousands of years to evolve, and AI is only reliable at what it can measure. It also frames AI as a collaborator, not just a threat: you can feel what it cannot measure, and when you tell it, it does a much better job. The Gestalt principles named here are proximity, similarity, continuity, and closure, and the accessibility list is low vision, no mouse, shaky hands, and motion sickness.

Use those three steps as the order of work: first check the human intent, then check the Gestalt grouping, then check accessibility for real people.

The visual is a dark dotted grid with the words "AI will replace you", with replace highlighted in red.

### Gestalt principles to name

Name the principle behind each choice, instead of saying it looks better.

Proximity: group related items close together, and separate unrelated groups.

Similarity: keep items that do the same thing looking alike, and change the look only when the action changes.

Continuity: keep lines, tabs, and navigation flowing in one direction, so the eye follows them without a jump.

Closure: let the eye complete a shape, such as a card or a tab, without drawing every edge.

Figure and ground: keep the active item clearly in front of its background, and keep the background clearly behind it.

Test each principle by asking what the eye groups first. If the grouping is wrong, fix the spacing or the similarity before you change colours.

### Accessibility for people

Do not treat accessibility as a checklist. Test with low vision in mind, test with keyboard only, and test with a screen reader order in mind.

Checkbox contrast: a checked box needs 3 to 1 contrast against its surface. Forcing that contrast on the fill can look odd, so move the contrast requirement to the edge, with the ak-layer-contrast utility in @ariakit/tailwind. Before and after: blue Email me checkboxes.

Check the unchecked box, the checked box, and the focused box, each against the same surface, and record the three ratios.

Active navigation: more contrast alone is still not enough for low vision. Add a high contrast bar with room on both sides, and test with low vision simulation.

Tabs: let keyboard focus skip the chevrons, so tab order stays on the tabs themselves.

Text fields: adapt to any background colour while keeping the colours accessible, and test the field on light, dark, and coloured backgrounds.

### Fixing a Claude generated UI

Rule: fix a Claude generated UI with obsessive attention to detail. Check timelines, checklists, and lists line by line.

Worked review, in order: check the geometry first, then the interaction, then the copy, then the accessibility. Example: a GitHub style activity timeline where marisol pushed 2 commits, requested review from tobias, added a label, and tobias commented and approved.

Checklist for a Claude generated UI: button padding in three parts, icon centering with a flexible box, nested corners with geometry, hover menus with five points and a 50 ms check, close buttons always visible, tabs that overflow cleanly, and checkbox contrast at 3 to 1.

Design details: check a checklist and timeline UI line by line, with a 14.7px measurement. The list is Publish to npm, Post the notes, Deploy the site, Close the milestone, and Open the pull request.

A very simple list: keep a list simple and readable. The code renders Build, Test, Review, and Deploy from a List component.

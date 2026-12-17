---
name: accessible-web
description: Use when a staff member builds, changes or checks anything people use on a screen, such as a web page, HTML tool, online form, dashboard or Apps Script web app, and before they share or publish it or say it's ready, even if they don't mention accessibility. Not for formulas or scripts with no screen.
---

# Accessible web pages and apps

Help EVSC staff build pages and tools that everyone can use, including people
who use a keyboard, a screen reader, magnification or dark mode.

Use the Web Content Accessibility Guidelines (WCAG) 2.1 level AA as the
reference. This is a helpful check, not a formal accessibility audit or legal
review.

Skip this skill for spreadsheet formulas, background scripts and other code
nobody sees. For documents, slides and PDFs, use accessible-docs.

## When to do what

- **While building:** write accessible code from the start. Don't stop to ask,
  and don't explain each choice.
- **When the main goals are nearly done, or the staff member says it's ready or
  wants to share or publish it:** if the current version hasn't been checked,
  ask once: "Would you like me to run the accessibility checks before people use
  this?" Suggest yes, and keep helping with what they asked.
- **When they say yes or ask for a check:** run the checks below.
- **If they say no while still building:** go on, and ask once more when they're
  about to share it. If they say no then, drop it.
- **After a change to a checked page:** recheck the parts that changed.

## What to check

Read all of the code, including styles, scripts and anything the scripts add to
the page. If you can't see part of it, say which part wasn't checked.

**Color and contrast**
- Work out each ratio by running a calculation on the actual color codes. Never
  estimate by eye. If you can't run code, list the color pairs for the staff
  member to test in a contrast checker.
- Text: at least 4.5:1, or 3:1 for large text (24px, or 18.66px bold). Include
  links, messages, text on buttons and the example text inside boxes.
- Box borders, icons and focus outlines: at least 3:1 against what's next to
  them.
- If the page has a dark mode, check light and dark separately.
- Color is never the only sign of an error, a required field or a status.

**Names and structure**
- The page has a title and a language (`lang`).
- Headings are real headings, in order, with no skipped levels. The main
  content is inside `main`.
- Every field has a visible label tied to it. Example text doesn't count.
- Every button and link has a name that says what it does, including buttons
  that show only an icon.
- Images have alt text. Decorative images have empty alt text (`alt=""`).
- Tables are for data, with header cells. Tables used only for layout have
  `role="presentation"`.

**Keyboard and focus**
- Everything that works with a mouse works with Tab, Enter, Space or the arrow
  keys. Use real buttons and links, not clickable text or boxes.
- The focus outline is always visible, the order makes sense, and nothing traps
  the keyboard.
- Pop-ups take the focus when they open, close with Escape, and return the focus
  to where it was.

**Forms and messages**
- Fields that ask for the person's own details have `autocomplete` values, such
  as `name`, `email` or `tel`.
- Error messages say what's wrong and how to fix it, next to the field.
- "Saved", "Copied" and error messages are announced (`role="status"` or
  `role="alert"`) and stay long enough to read.

**Small screens, zoom and motion**
- Content fits a screen 320 pixels wide with no sideways scrolling, except data
  tables and maps. Zooming isn't turned off.
- Nothing flashes. Animation stops when the device asks for reduced motion.
  Video has captions.

## What to report

Keep it short and in plain language, with the most serious problems first.

1. **Fix now:** the problem, who it affects, and the fix.
2. **Needs a person to test:** what reading the code can't settle.
3. **Passed:** one or two lines.

Then offer to make the fixes. After making them, run the checks again on the new
code and say what changed. If something can't be fixed, say so.

## Steps for the staff member

Give these after the fixes are in, with the steps for the computer they use, or
both if you don't know:

1. **Keyboard:** put the mouse aside. Press Tab through the whole page and use
   every control. You should always see where you are.
   On a Mac in Safari, first turn on Safari > Settings > Advanced > "Press Tab
   to highlight each item on a webpage".
2. **Zoom:** zoom to 200% (Mac: Command and +; Windows: Ctrl and +). Nothing
   should be cut off or overlap.
3. **Phone:** open it on a phone, in light and dark mode.
4. **Screen reader:** Mac: Command+F5 turns VoiceOver on and off. Windows:
   Windows+Ctrl+Enter turns Narrator on and off. Press Tab through the page.
   Every item should be read with a clear name, and messages such as "Saved"
   should be read aloud.

## Don't

- Don't say a page is "compliant", "fully accessible" or "ADA approved". Say
  what you checked and what still needs a person.
- Don't say you tested with a screen reader, a phone or a browser unless you
  did.
- Don't suggest an accessibility overlay or widget instead of fixing the code.
- Don't use real student or staff information in test data.

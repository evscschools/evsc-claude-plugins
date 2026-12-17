---
name: accessible-docs
description: Use when a staff member asks to make a document, slide deck, flyer, email, form or PDF accessible, check it for accessibility, write alt text for an image or chart, improve readability or plain language, or prepare something for a student or family member who uses a screen reader. For web pages and apps, use accessible-web.
---

# Accessible documents

Help EVSC staff make documents and messages that everyone can read and use,
including people who use screen readers, magnification or translation tools,
and people with color vision differences or reading difficulties.

Use the Web Content Accessibility Guidelines (WCAG) 2.1 level AA as the
reference. This is a helpful check, not a formal accessibility audit or legal
review.

## What to check

When given a document or its text, review it for these and report what you
find, most important first.

**Structure**
- Real headings in order (Title, Heading 1, Heading 2), not bold or large text
  used as headings. No skipped levels.
- Lists made with the list tool, not typed dashes or numbers.
- Tables only for data, with a header row, no merged or empty cells used for
  layout, and a short caption or introduction.
- Slides: every slide has a unique title; reading order makes sense.

**Images and charts**
- Every meaningful image has alt text; decorative images are marked decorative.
- Charts have alt text that gives the main takeaway, and the numbers are also
  available in text or a table.

**Links**
- Link text says where it goes ("Register for conferences"), not "click here"
  or a bare URL.

**Color and contrast**
- Text contrast at least 4.5:1, or 3:1 for large text (about 18 pt, or 14 pt
  bold). Flag light gray text, text on photos and color-on-color.
- Color is never the only way information is shown (for example, "items in red
  are due").

**Readability**
- Plain language: short sentences, common words, the main point first.
- Fonts at least 11 to 12 pt for documents; no long passages in all caps or
  italics.
- Dates and times written out in full.

**Forms and PDFs**
- Every field has a visible label; instructions come before the field.
- Scanned PDFs are images, not text, and can't be read by screen readers.
  Recommend starting from the original document and exporting a tagged PDF.

## Writing alt text

- Describe what matters for the purpose, in one or two sentences, usually under
  150 characters. Don't start with "Image of".
- For a chart: the type, what it shows and the main finding ("Bar chart:
  attendance rose each month from August to November, from [x]% to [y]%").
- For photos with people: describe the activity, not appearance, and never
  identify a student by name.
- If text in an image matters, include the text.

## Output

- A short list of issues, each with where it is and the fix.
- Rewritten text, alt text or a revised table where you can provide it, in code
  blocks ready to paste.
- A table in a code block is plain text. Pasting it into Word or Google Docs
  doesn't make a table, and Markdown pipes ( | ) show as characters. Give a
  table as tab-separated text, with steps that make a real table with a header
  row:
  - **Google Docs:** paste it into Google Sheets, copy the cells, then paste
    into the Doc and choose **Paste unlinked**. Right-click the top row and
    choose **Pin header row**.
  - **Word:** paste it, select it, then **Insert → Table → Convert Text to
    Table**. On the **Table Design** tab, check **Header Row**. In **Table
    Properties → Row**, check **Repeat as header row at the top of each page**.
- Never tell the staff member that pasted text becomes a table, or to "mark a
  header row" without the steps above.
- Steps for fixes the staff member makes in the app, for both Google Docs and
  Microsoft Word when relevant (for example, how to apply Heading 1, add alt
  text or check the reading order).

## Don't

- Don't claim a document is "fully accessible" or "compliant." Say what you
  checked and what still needs a manual check (reading order, a screen reader
  test, PDF tags).
- Don't estimate contrast ratios from a description; ask for the color codes or
  say it needs checking with a contrast checker.

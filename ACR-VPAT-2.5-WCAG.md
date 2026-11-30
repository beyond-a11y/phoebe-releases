# Phoebe Accessibility Conformance Report

**WCAG Edition** (based on VPAT® Version 2.5)

> Approved by Beyond-A11y on 29 November 2026. The evidence for every "Supports" is listed under "Evaluation methods used": each one rests on a measured or observed result, not on intent.

## Name of product and version

Phoebe, PDF accessibility checker and fixer for Windows. This report covers:
- Phoebe 0.0.24, the tester release published on 29 November 2026;
- the changes made for the next build after the screen reader evaluation of 0.0.24.

Where the two differ, the remarks say so.

## Report date

29 November 2026

## Product description

Phoebe checks PDF files against PDF/UA-1 and WCAG 2.2, fixes what it can in a copy of the file, and shows a person what still needs their judgement. It runs entirely on the user's computer.
- Its interface is a web page served by Phoebe itself on the computer's local address (127.0.0.1) and opened in the user's own browser.
- It saves two HTML files the user asks for: the accessibility report and the remediation record.
- A command line (`phoebe check`, `phoebe fix`) gives the same checks as plain text.

## Contact information

Beyond-A11y, info@beyond-a11y.com

## Notes

**In scope:**
- Phoebe's interface page, in every state a user reaches: start, results, confirm, fixing, draft review, the Tags panel, the remediation record, batch setup, progress and results, activation, and saving and loading decisions.
- The saved accessibility report.
- The saved remediation record.
- The page's messages and the screen reader announcements.

**Out of scope:**
- **Windows' own file windows,** which Phoebe opens to choose files and folders. They are part of the operating system.
- **The installer,** a standard Inno Setup wizard, which is third-party software.
- **The black console window** that shows Phoebe is running. It is plain text in the Windows console.
- **The PDFs Phoebe fixes.** They are the user's documents, and Phoebe's own checks report on them; their conformance is not claimed here.

**Pictures of document pages.** Phoebe shows pictures of the user's PDF pages beside some findings. A picture marks the spot with a red ring and an arrow, and has alternative text that names the page, the place on it and the finding. The pictures are images of the user's content, so their own colours and text are the document's, not Phoebe's.

**Sound.** Phoebe can play background birdsong, with no speech, while a document takes more than 4 seconds to process. It is **off by default**: it plays only after the person turns on the "Bird sounds" switch at the top of the page. A "Turn off the music" button appears with the sound, and the page says in text when the song starts.

## Evaluation methods used

1. **Automated testing.** axe-core 4.12.1 (rule sets wcag2a, wcag2aa, wcag21a, wcag21aa and wcag22aa) in Microsoft Edge 158, against Phoebe's own installed server.
   - 82 interface states in light and dark themes, 0 violations.
   - The states covered the four sample files' full check, fix, draft review, Tags panel and saved-report flows, plus the batch, activation and decisions screens.
   - The saved report and the remediation record were rerun on 29 November 2026: 0 violations in either theme.
2. **Keyboard testing.** Every visible, enabled control in each of those states was reached with Tab from the top of the page.
   - Each control showed a focus outline of at least 2 pixels that nothing covered.
   - Disclosures were swept both closed and open.
   - The test was built so that it could fail: a raised control's resting shadow didn't count as a focus indicator.
3. **Screen reader testing.** An accessibility specialist did a full pass of 0.0.24 with NVDA and Firefox. Every finding from it was fixed for the next build.
   - The findings: "unavailable" announced on a pressed button; tab names without counts; column alignment; icon colours; no mark on the spot in pictures; the progress shown as an animation; the batch summary's wording.
   - An emulated screen reader baseline with Malimbe recorded the accessibility tree, the Tab order and every live announcement on 23 screens of 0.0.24.
4. **Measured checks on 29 November 2026, on the next build's code, light and dark:**
   - **Text spacing:** WCAG 1.4.12 values applied, nothing clipped, axe still 0 violations.
   - **Reflow:** at 320 CSS pixels wide, the page doesn't scroll sideways, and neither do the saved report and record.
   - **Control boundaries and focus outline:** every control's edge and the focus outline measured against what is behind them. The lowest focus outline was 4.36 to 1. The native checkboxes were measured from their drawn pixels: 7.1 to 1 or better on the light theme, 5.96 to 1 or better on the dark.
   - **Target size:** no control smaller than 24 by 24 CSS pixels.
   - **Content on hover or focus:** no element shows content on hover or focus.
5. **Design review.** Every text and background colour pair in Phoebe's palette meets 4.5 to 1. Every message carries an icon and a word ("Error:", "Note:", "Status:", "Done:"), not colour alone.

## Applicable standards and guidelines

| Standard / guideline | Included in report |
| --- | --- |
| Web Content Accessibility Guidelines 2.0 | Level A (Yes), Level AA (Yes), Level AAA (No) |
| Web Content Accessibility Guidelines 2.1 | Level A (Yes), Level AA (Yes), Level AAA (No) |
| Web Content Accessibility Guidelines 2.2 | Level A (Yes), Level AA (Yes), Level AAA (No) |

## Terms

- **Supports:** the functionality of the product has at least one method that meets the criterion without known defects or meets with equivalent facilitation.
- **Partially Supports:** some functionality of the product does not meet the criterion.
- **Does Not Support:** the majority of product functionality does not meet the criterion.
- **Not Applicable:** the criterion is not relevant to the product.

## WCAG 2.x Report

### Table 1: Success Criteria, Level A

| Criteria | Conformance Level | Remarks and Explanations |
| --- | --- | --- |
| 1.1.1 Non-text Content (Level A) | Supports | Message icons and the logo are hidden from assistive technology, and the words beside them carry the meaning. Pictures of document pages have alternative text naming the page, the place and the finding. |
| 1.2.1 Audio-only and Video-only (Prerecorded) (Level A) | Supports | The only audio is optional background birdsong, off by default, with no information in it. The page says in text when it plays ("Phoebe's song is playing while you wait"). There is no video. |
| 1.2.2 Captions (Prerecorded) (Level A) | Not Applicable | No video. |
| 1.2.3 Audio Description or Media Alternative (Prerecorded) (Level A) | Not Applicable | No video. |
| 1.3.1 Info and Relationships (Level A) | Supports | Landmarks (banner, main, contentinfo, labelled regions), headings in order from h1, lists, data tables with captions and header cells, labelled form fields and groups. Tabs, the Tags tree and the Bird sounds switch use the matching ARIA patterns. |
| 1.3.2 Meaningful Sequence (Level A) | Supports | The reading order follows the visual order of each screen. The progress panel moves to just under the button that started the work, in both reading and visual order. |
| 1.3.3 Sensory Characteristics (Level A) | Supports | Instructions name controls by their text, not by shape, colour, size or position. |
| 1.4.1 Use of Color (Level A) | Supports | Every message has an icon shape and a word as well as its colour. Failed counts in tables are set in bold. The selected tab differs by its fill and in forced colours by the system highlight. |
| 1.4.2 Audio Control (Level A) | Supports | No sound plays unless the person turns on "Bird sounds" at the top of the page; it is off by default. When on, the birdsong starts only after 4 seconds of a document load. "Turn off the music", which appears with it, or the same switch stops it at once. |
| 2.1.1 Keyboard (Level A) | Supports | Every function works from the keyboard (keyboard sweep; screen reader pass). Windows' own file windows, which Phoebe opens, are keyboard operable. |
| 2.1.2 No Keyboard Trap (Level A) | Supports | Tab leaves every control, including the Text recognition list and the Tags tree. |
| 2.1.4 Character Key Shortcuts (Level A) | Supports | There are no single-key shortcuts. The arrow, Home and End keys act only inside the focused tab list or Tags tree, as their patterns expect. |
| 2.2.1 Timing Adjustable (Level A) | Supports | No time limits apply to the user. |
| 2.2.2 Pause, Stop, Hide (Level A) | Supports | Nothing moves, blinks or scrolls on its own. The progress bar fills only while work the user started is running, and it reports that work. |
| 2.3.1 Three Flashes or Below Threshold (Level A) | Supports | Nothing flashes. |
| 2.4.1 Bypass Blocks (Level A) | Supports | "Skip to main content" is the first focusable element, and every region has a heading. |
| 2.4.2 Page Titled (Level A) | Supports | "Phoebe - PDF accessibility check"; the saved report is titled "Phoebe accessibility report — (file name)"; the record "Remediation record: (file name)". |
| 2.4.3 Focus Order (Level A) | Supports | Focus moves in a logical order. After each action focus goes to the result's heading, the field to correct, or back to the control pressed. The emulated baseline noted upward jumps where the layout has two columns; the screen reader pass found the order usable. |
| 2.4.4 Link Purpose (In Context) (Level A) | Supports | Links name their destination: the finding they jump to, or the support email address. |
| 2.5.1 Pointer Gestures (Level A) | Supports | Every action is a single click or key press. |
| 2.5.2 Pointer Cancellation (Level A) | Supports | Native buttons act on release. |
| 2.5.3 Label in Name (Level A) | Supports | Accessible names begin with the visible label. For example, "Copy steps: (item and place)" for the button showing "Copy steps", and "PDF/UA: (3) fails" for the tab showing those words. |
| 2.5.4 Motion Actuation (Level A) | Not Applicable | No motion input. |
| 3.1.1 Language of Page (Level A) | Supports | `lang="en"` on the page, the saved report and the record. |
| 3.2.1 On Focus (Level A) | Supports | Focus alone changes nothing. |
| 3.2.2 On Input (Level A) | Supports | Changing a field, list or switch doesn't start any work or move the page. Work starts only from a button. |
| 3.2.6 Consistent Help (Level A, 2.2) | Supports | The support email address and "Copy details for a bug report" are in the same place, the page footer, on every screen. |
| 3.3.1 Error Identification (Level A) | Supports | Errors say "Error:" in words, name the field and the problem, set `aria-invalid` and are announced at once. For example: "Error: Choose the document's language. Phoebe needs it to fix this file." |
| 3.3.2 Labels or Instructions (Level A) | Supports | Every field has a visible label. Required fields say so in the label ("Document language (required)"), and help text is tied to its field. |
| 3.3.7 Redundant Entry (Level A, 2.2) | Supports | The language and title given for a file are reused when that file is fixed again, and decisions can be saved and loaded instead of entered again. |
| 4.1.1 Parsing (Level A) | Supports | Obsolete and removed in WCAG 2.2, and treated as always supported for 2.0 and 2.1. axe found no duplicate IDs or invalid nesting. |
| 4.1.2 Name, Role, Value (Level A) | Supports | Native controls throughout. Custom widgets use ARIA roles with their states: tablist and tab with `aria-selected`, tree and treeitem, switch with `aria-checked`. The button that started the work carries `aria-pressed="true"` while Phoebe waits on its dialogs, then is truly disabled while the document is processed. |

### Table 2: Success Criteria, Level AA

| Criteria | Conformance Level | Remarks and Explanations |
| --- | --- | --- |
| 1.2.4 Captions (Live) (Level AA) | Not Applicable | No live media. |
| 1.2.5 Audio Description (Prerecorded) (Level AA) | Not Applicable | No video. |
| 1.3.4 Orientation (Level AA) | Supports | Works in any orientation and width. |
| 1.3.5 Identify Input Purpose (Level AA) | Supports | The one field about the user, the name for the record, has `autocomplete="name"`. |
| 1.4.3 Contrast (Minimum) (Level AA) | Supports | Every text pair in the palette is 4.5 to 1 or more, and axe found no contrast violations in any state or theme. Pictures of the user's pages show the document's own colours. |
| 1.4.4 Resize Text (Level AA) | Supports | Sizes are in relative units. The page reflows at 320 CSS pixels, the width of 400 percent zoom, with nothing lost. |
| 1.4.5 Images of Text (Level AA) | Supports | Phoebe's interface uses no images of text. Pictures of the user's document pages are essential: they show the user where a problem is in their own file. |
| 1.4.10 Reflow (Level AA) | Supports | At 320 CSS pixels the page, the saved report and the record don't scroll sideways. Wide data tables scroll inside their own named, focusable region, which the criterion allows for data tables. |
| 1.4.11 Non-text Contrast (Level AA) | Supports | Control edges, checkboxes, the focus outline (4.36 to 1 or more) and message icons meet 3 to 1. The red error and amber note icons are traced in a light colour, so the fill gives the contrast on the light theme and the trace on the dark. |
| 1.4.12 Text Spacing (Level AA) | Supports | With WCAG's spacing values applied, no text was clipped or hidden. |
| 1.4.13 Content on Hover or Focus (Level AA) | Supports | No content appears on hover or focus. |
| 2.4.5 Multiple Ways (Level AA) | Not Applicable | Phoebe is a single page whose screens are steps of one process, which the criterion excepts. |
| 2.4.6 Headings and Labels (Level AA) | Supports | Headings name their sections and labels name their controls. A draft option (for example "Suggest headings") appears both in Options and beside its drafts with the same name, because it is the same setting. |
| 2.4.7 Focus Visible (Level AA) | Supports | A 3 pixel outline on every focusable element (keyboard sweep). |
| 2.4.11 Focus Not Obscured (Minimum) (Level AA, 2.2) | Supports | No focused control was covered (keyboard sweep). There are no sticky headers or overlays. |
| 2.5.7 Dragging Movements (Level AA, 2.2) | Supports | Nothing needs dragging. Tags are moved with buttons ("Move up", "Move down" and so on). |
| 2.5.8 Target Size (Minimum) (Level AA, 2.2) | Supports | Every target is at least 24 by 24 CSS pixels (measured; axe's target-size rule passed). |
| 3.1.2 Language of Parts (Level AA) | Partially Supports | Phoebe's own words are English and marked so. Findings sometimes quote text from the user's PDF, such as a heading or the text read from a picture. When that PDF is in another language, the quote isn't marked with its language, so a screen reader reads it with English pronunciation. Planned: mark quotes with the document's language, which Phoebe already knows. |
| 3.2.3 Consistent Navigation (Level AA) | Supports | The header, the start panel and the footer keep their place and order on every screen. |
| 3.2.4 Consistent Identification (Level AA) | Supports | The same function has the same name and icon everywhere ("Copy steps", "Save report", the four message types). |
| 3.3.3 Error Suggestion (Level AA) | Supports | Errors say how to correct them. For example: "Enter a code such as en-US or es. Or choose Leave empty in the list." |
| 3.3.4 Error Prevention (Legal, Financial, Data) (Level AA) | Supports | Phoebe never changes the user's original file. A fix writes a new copy where the user chooses, and Windows asks before replacing an existing file. Steps that would discard unapplied work ask first ("Keep my work" or "Fix again and lose this"). |
| 3.3.8 Accessible Authentication (Minimum) (Level AA, 2.2) | Supports | Activation is a code the user pastes from their purchase email. Pasting is allowed, and there is no puzzle or memory test. |
| 4.1.3 Status Messages (Level AA) | Supports | Progress, results, saves and errors are announced from a live region without moving focus, each with its word ("Status:", "Done:", "Note:", "Error:"). Long waits add "Please wait." after 1.5 seconds and the step being worked on. The progress bar is a native progress element with its percentage. |

### Table 3: Success Criteria, Level AAA

Not evaluated.

## Legal Disclaimer (Beyond-A11y)

This report describes Phoebe's interface, saved report and remediation record as tested on the dates and builds above. It is offered for information and does not warrant conformance of any document checked or fixed with Phoebe. A person still needs to review whether a document is accessible.

# HomeworkRender – handoff

*6 December 2026. Start a new chat with this file, `index.html` and `reference.html` to keep working on the tool.*

## What it is

HomeworkRender makes self-correcting homework for students of English. The teacher downloads one homework `.html` file. Students do it on a phone or a computer, including a file opened from WhatsApp, and the page checks their answers.

It is a sibling of two other tools by the same author:

- **LessonRender**: renders interactive lessons from a `data.md` file in its own markup. Repo: `github.com/jeronimovis/lessonrender`.
- **Word Dealer**: builds a prompt for a free AI, then turns the AI's JSON into an HTML game.

Author: Jerónimo Visñovezky (jeronimov.org), English teacher, not a programmer. Hosting: GitHub Pages.

## Files

The tool lives in one folder:

- `index.html`: the tool. A **Help** button in the top bar opens `reference.html`.
- `reference.html`: the reference for teachers. It has drawings of each step, made in HTML and CSS with no image files, and links back to `index.html`.
- `handoff.md`: this file.

## Status

- Both tabs are built and tested with sample lessons and simulated AI answers. The prompt has **not** yet been tried in an AI chat.
- New look (look B, "Ink blotter"), done on 6 December.
- Printing the homework was fixed and made shorter on 6 December. It was tested in Chrome only.
- The reference was written on 6 December.

## The look of the tool and the reference

Inspired by Word Dealer, with one column.

- **Background:** navy (`#22375a`) with Word Dealer's fine dot pattern. Dark theme: `#0f1a2c`.
- **Title:** "Let's make" + an exercise-book label that says "Homework" with a hand-written name line (Caveat font). The label has a red border. In the reference the name line says "Reference".
- **The two tabs:** two cards. The chosen one is a cream tile that tilts and rises, with a red tick. The other one is a dashed outline with an empty circle.
- **Steps:** white cards with a coloured stripe on the left (red, teal, mustard, blue) and a round number badge in the same colour.
- **Buttons:** red with a darker "edge" shadow, so they look pressable. Secondary buttons are white with a border. The AI buttons are small grey tags with ↗.
- **Fonts:** Fraunces (headings), Nunito (text), Caveat (the hand-written name).
- **Themes:** light and dark, with a switch that defaults to light. The tool and the reference share the saved theme (`hr-theme`).

Alternatives that were tried and dropped: Scrabble tiles in the title (they belong to Word Dealer's games), the green felt, a cork board look. Other title ideas: chalk, a checked gap fill, answer boxes, a teacher's stamp.

## The two tabs

### 1. Write new exercises (first tab, the default)

*A free AI writes them. Start from scratch or from a LessonRender lesson.*

1. **Describe the homework.**
   - **Start from a LessonRender lesson (optional)**, at the top: "Add a LessonRender file (.md)", drag and drop, or "Use '…'" for a lesson already open in the other tab.
   - The form: Level, Focus, Topic, Must include, Source material (any text: an article, grammar rules, an exercise), Exercise types (six tickboxes; blank lets the AI decide), Number of exercises (1–8), Instruction language (Spanish for A1–A2 only) and Grammar reminder (the AI writes it, or the teacher pastes one).
2. **Copy the prompt.** There is a "Copy prompt" button. Buttons for Gemini, ChatGPT, Claude, DeepSeek, Copilot and Grok each copy the prompt and open that AI. A tip says a photo of an exercise can be attached to the AI chat, and "See the prompt" shows the whole prompt.
3. **Paste the AI's answer.** The page reads it as soon as it is pasted. It finds the JSON even inside chat text, and it also accepts curly quotes and trailing commas. Items that can't be self-checked are left out with a note, for example a gap fill with no gap, or a multiple-choice answer that isn't one of the options.
4. **Make homework.** Title, name and date lines, the "Show answers" button, answer key, look, then Make homework or Preview.

**A LessonRender lesson as the starting point**

- **What it fills in:** level, topic (title plus subtitle), focus, exercise types, number of exercises (up to 6), title and look. Adding a lesson always replaces these fields, and the teacher's later changes win.
  - Each filled field shows a "from the lesson" tag, which disappears when the teacher edits that field.
  - A line lists what was filled in, and says if the teacher's own topic was replaced.
  - Text the teacher typed in Must include, Source material and the reminder box stays. Only options go back to their defaults: English instructions, and the AI reminder unticked.
- **Reset and remove:** "Reset the form to the lesson" puts the lesson's values back. "Remove the lesson" keeps the form and drops the tags.
- **No hidden memory:** the page saves no form choices between visits. It only remembers the theme and the last tab.
- **Changing the level:** a note shows "Lesson: C1 · homework: B1", and the prompt gets a LEVEL CHANGE section. A lower level asks for easier words, grammar and questions, and the clearest parts of the clips. A higher level asks for more demanding items.
- **What the AI gets:** a plain summary, never the markup. The teacher can untick each part:
  - reading texts
  - clip transcripts, numbered and with their times
  - vocabulary
  - sentences from the class exercises, with the answers filled in
  - discussion questions
- **What stays out:** teacher's notes, timers, role cards, pictures, links, odd one out, and clips without a transcript.
- **"Write new items"** is ticked by default: the AI uses the same language and material but doesn't copy the class exercises. Unticked, it may reuse class sentences in a different exercise type.
- **Listening:** the AI may add `"clip": N` to an exercise, and the page then puts that lesson clip above it. The prompt asks for specific details that can be answered from that clip alone.
- **Long prompts:** if the summary is over about 12,000 characters, the card suggests unticking parts.

**Wrong files are explained, never just refused**

- **Word, PDF, presentation or spreadsheet:** the page says to copy the text into Source material.
- **A photo:** the page says to attach it to the AI chat.
- **A text file with no LessonRender exercises:** the page offers "Use this text as source material".

### 2. Reuse LessonRender exercises

*Pick exercises from a LessonRender lesson file. Ready in seconds, no AI.*

The teacher opens a `data.md` file by drag and drop, choosing a file or pasting. A note explains what a LessonRender lesson is. Wrong files are sent to the other tab, and text files can be passed straight into Source material.

One screen, three parts:

1. **Quick choice:** "How many exercises?", **Pick for me**, Untick all, and a live line such as "4 exercises · about 24 minutes".
2. **Exercise list:** one card per exercise, showing its types, time, icons, "class activity" (greyed, but can be ticked by hand) and "listening for gist / detail". Notes say what comes along with an exercise, for example "Brings the video from exercise 3".
3. **Make homework:** title, name and date lines, an optional writing task made from the final discussion question (80–100 words, 15 min), the "Show answers" button, answer key, look, then Make homework or Preview. A box lists any audio or image files the homework needs.

**Pick for me rules**

1. Skip class-only work: Pairs or Groups in the heading, or discussion, role cards and timers with nothing to check.
2. Prefer self-checking exercises.
3. Bring along what an exercise needs. An earlier clip, reading text or vocabulary box is copied into the first ticked exercise that needs it, and doesn't count toward the number. The page decides from the instructions ("watch", "listen", "the text", "the box"), or from a support-only exercise just before.
4. Cover the range: one listening, one vocabulary and one grammar exercise before a second of any kind.
5. Mix activity types on a tie.
6. Prefer listening for detail. If a gist exercise and a detail exercise use the same part of a video, skip the gist one.
   - Gist: main idea, gist, "what … about", first time, summary or title.
   - Detail: again, detail, complete, numbers, and gap fills.
7. Teacher's notes and timers are always removed.

## The homework file

- **Self-contained:** answers are stored in the file and checked per exercise, with a "Check all exercises" button at the end. Clear works per exercise. Capital letters, accents and a final full stop don't count.
- **"Show answers" button and "Suggested answer":** only when the teacher ticks the option, off by default. This is separate from the answer key.
- **Answer key:** optional, for print. It sits at the end and starts on its own page.
- **Name and date:** a name line, and a date line filled with today's date, which students can edit.
- **Saved answers:** answers, writing included, are saved on the device, so students can close the page and come back. Each file shuffles the same way every time (a fixed seed from the title and the text), so saved answers fit.
- **"Send my answers to my teacher":** makes a results page. On phones it opens the share menu (WhatsApp); on computers it downloads.
  - The name is optional; if missing, it's left out of the page and the file name.
  - The results page shows the total score, the score at the first check, each answer ✓/✗, items that were "wrong at the first check", exercises never checked, whether the student looked at the answers, and the writing in full with a word count.
  - Correct answers appear only if the answer key or the "Show answers" button is on.
  - It has light and dark themes.
- **YouTube:**
  - **Online:** the video is embedded with its start and end times.
  - **Opened from a phone or a computer:** students see a picture of the video, with "Watch from 1:53 to 2:20".
  - **Before opening YouTube:** a pop-up says "Watch this part · 1:53 → 2:20", "YouTube opens the video at 1:53. Stop it at 2:20 and come back to this page." For a whole video, it opens straight away.
- **Spanish homework** (A1–A2): buttons, labels and the results page are in Spanish.
- **Looks:** Academic (default), Editorial, Concrete and Notebook. Each has light and dark themes, and the switch defaults to light. These are the looks of the homework file, separate from the look of the tool.

### Printing

All print rules are inside `@media print` in the homework styles, so the screen layout doesn't change. This was checked with screenshots before and after, in all four looks, light and dark, at 390 px and 1280 px wide: every pair matched exactly.

- **No browser headers and footers:** `@page{margin:0}`. Browsers only print the file address, title, page numbers and date in the page margin, so with no margin they are left out. The white border comes from `padding:12mm` on `body`, with `box-decoration-break:clone` so every page gets it (Chrome 130+, Firefox).
- **Safari:** it can't clone the padding on every page. An `@supports not (box-decoration-break:clone)` rule gives Safari page margins of 12 mm top and bottom instead. Not tested.
- **Compact print:** about 10.5 pt text in all looks, smaller headings, less space between items and exercises.
  - Multiple-choice options sit side by side (A, B, C, D on one or two lines).
  - The word bank is one line of phrases separated by slashes, in a thin box.
  - Gaps are 6em to 13em long. Writing boxes become ruled lines: 3 lines for open answers, 9 for the writing task.
  - Word banks, vocabulary boxes, matching, ordering and sorting lists, tables and players don't split across pages.
  - Buttons, feedback and videos are hidden. A video becomes a line with its link and times. Ordering items get a box for a number. Notebook prints without ruled paper.
- **Result:** a test homework with almost every exercise type and the answer key went from 7–8 pages to 4–5 on A4.

## AI JSON format

```json
{
  "title": "…",
  "reminder": { "rule": "…", "form": "…", "examples": ["…", "…"] },
  "exercises": [
    { "type": "gap_fill", "title": "…", "instructions": "…", "minutes": 5, "word_bank": false,
      "items": ["I {have visited|'ve visited}(visit) Rome twice."] },
    { "type": "multiple_choice", "clip": 1, "items": [{ "question": "…", "options": ["…"], "answer": "exact option text" }] },
    { "type": "matching", "items": [{ "left": "…", "right": "…" }] },
    { "type": "error_correction", "items": [{ "wrong": "…", "correct": ["…", "…"] }] },
    { "type": "transformation", "items": [{ "sentence": "…", "key_word": "NEVER", "start": "I", "answer": ["have never been to"], "end": "Paris before." }] },
    { "type": "writing", "items": [{ "prompt": "…", "min": 80, "max": 100 }] }
  ]
}
```

- **Every exercise** has `title`, `instructions` and `minutes`. In the block above they are written out only for the first exercise, to keep it short.
- **`reminder`** is `null` when there is no reminder.
- **`"clip"`** is optional and only used with a LessonRender lesson.
- **Spellings:** the page accepts common type spellings, such as "gap fill", "mc" and "keywordtransformation".
- **Conversion:** the page turns the JSON into LessonRender markup and renders it with the same engine.

## How `index.html` is built

`index.html` holds three parts:

- the HomeworkRender page itself (styles and script)
- `<script type="text/plain" id="hw-css">`: the homework styles. They are LessonRender's styles, cut down to the four looks and with extras added: academic, name and date, video pop-up, writing task, saved answers and print.
- `<script type="text/plain" id="hw-js">`: the homework engine. This is LessonRender's parser and renderers with these additions:
  - a `[write 80-100]` tag
  - a `[note reminder "…"]` box
  - Spanish labels
  - the fixed shuffle
  - saved answers
  - the first-check record
  - the results file
  - the video fallback and pop-up

"Make homework" copies these two blocks into the new file, plus `window.HW = { title, level, key, show, name, date, lang, text }`. Here `text` is LessonRender markup. The homework's favicon is copied from the tool's favicon.

The code was checked for unused functions, variables and styles, and for commented-out code. Keep it that way.

## The reference (`reference.html`)

- Same look as the tool, one page, light and dark.
- Sections: The two tabs · Write new exercises (6 steps + the form field by field) · Start from a LessonRender lesson (3 steps + what the AI gets + good to know) · Reuse LessonRender exercises (3 steps + Pick for me rules) · Make homework (3 cards) · What students see (6 cards + the results page) · Sharing homework (send the file, put it online) · If something goes wrong (2 cards + a table) · Exercise types the AI writes.
- Each step card has a drawing of that step, made with small HTML pieces: windows, fields, buttons with a dashed red ring and a mouse pointer, a file icon, a phone, a printed page. They follow the theme.
- When the tool changes, update the matching card and its drawing.

## Open points and ideas

- **Test in AI chats:** try the prompt with Gemini, ChatGPT, Claude and DeepSeek, and adjust the rules if their JSON breaks.
- **Phone test:** check the share menu and saved answers on Android and iPhone, and inside WhatsApp's file viewer.
- **Print test:** check the print preview in Safari (Mac and iPhone), Firefox and Chrome on Android.
- **Print page breaks:** because items and boxes don't split, a long item can move to the next page and leave space at the end of a page.
- **Clip links in Reuse:** an exercise about a clip is only linked to it if its instructions say "watch" or "listen", or if a support-only exercise comes just before.
- **Printed date:** the date line prints the day the page was opened.
- **Audio and video files:** lesson clips that are local files (mp3, mp4) need the file next to the homework, or online.
- **Maybe later:**
  - images: links or uploads, placed by the page
  - a "What's this?" link to the LessonRender repo
  - remembering personal settings such as the look or the name line, never fields a lesson fills
  - a new favicon in the navy look

## Working preferences

- **Files:** deliver finished pages as correctly named `.html` files, never code pasted in the chat.
- **Design:** light and dark themes, and a switch that defaults to light. The tool uses look B (above).
- **Writing for teachers:** plain words and short sentences, and say what each button does. Avoid contrast by negation ("X, not Y", "No X, just Z") and the word "real". Say "LessonRender lesson" wherever a lesson file is meant.
- **Answers:** keep answers short, and change only what's asked. Discuss before building when the user asks to talk first.
- **Checking:** after changes to the homework file, compare screenshots before and after, and test printing.

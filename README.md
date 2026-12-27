<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/homeworkrender-logo-dark.svg">
    <img src="assets/homeworkrender-logo-light.svg" alt="HomeworkRender" width="300">
  </picture>
</p>

<p align="center"><b>Self-correcting homework for students of English, in one HTML file.</b></p>

<p align="center">For English teachers · levels A1 to C2 · works on phones and computers · nothing to install</p>

<p align="center">
  <a href="https://jeronimovis.github.io/homeworkrender/"><img src="https://img.shields.io/badge/%E2%96%B6%20Open%20HomeworkRender-d64545?style=for-the-badge" alt="Open HomeworkRender" height="44"></a>
  &nbsp;
  <a href="https://jeronimovis.github.io/homeworkrender/editor.html"><img src="https://img.shields.io/badge/Editor-fdf6e3?style=for-the-badge" alt="Editor" height="44"></a>
  &nbsp;
  <a href="https://jeronimovis.github.io/homeworkrender/reference.html"><img src="https://img.shields.io/badge/Help%20for%20teachers-22375a?style=for-the-badge" alt="Help for teachers" height="44"></a>
</p>

<p align="center">A sibling of <a href="https://github.com/jeronimovis/lessonrender">LessonRender</a></p>

---

The teacher makes the homework in a few minutes and sends one file, for example on WhatsApp. Students open it on a phone or a computer, and the page checks their answers.

## Two ways to make homework

<table>
<tr>
<td width="50%" valign="top">

### ✏️ Write new exercises

A free AI writes them: Gemini, ChatGPT, Claude, DeepSeek, Copilot or Grok.

1. Choose the level, focus, topic and exercise types.
2. Copy the prompt into the AI chat.
3. Paste the AI's answer back.
4. Download the homework.

Start from scratch, from your own text, or from a photo of a book.

</td>
<td width="50%" valign="top">

### ☑️ Reuse LessonRender exercises

Reuse a LessonRender lesson and build new exercises from it. Ready in seconds, with no AI.

1. Open the lesson's `data.md` file.
2. Press **Pick for me**, or tick exercises by hand.
3. Tick new exercises built from the lesson, if you like.
4. Press **Reshuffle all** for a new version, then download the homework.

Class exercises come with their items in a new order and each multiple-choice answer in a new position. Videos, reading texts and vocabulary boxes that an exercise needs come along with it.

</td>
</tr>
</table>

## Edit a homework

The editor changes a homework before or after you send it: fix a word or an answer, add, move or delete exercises, and add videos, pictures, reading texts or a grammar reminder.

- In HomeworkRender, click **Open in the editor**, next to **Preview**. The homework opens in the editor in a new tab.
- Or open the [editor](https://jeronimovis.github.io/homeworkrender/editor.html) and choose any homework file made with HomeworkRender.
- Or paste a homework link, or the whole WhatsApp message, to change it. Then copy a new link or save the file.

Each part of the homework is a card you can change with a small form or as Markdown. A preview beside the cards changes as you type, and cards with a problem say what to fix. **Save** makes a new homework file.

## Send a link

**Copy link**, in the tool and in the editor, copies a link that opens the homework on any phone or computer. The homework travels inside the link, so there's nothing to upload.

- **Send it in its own message**, with no other text. WhatsApp hides the end of a long message behind "Read more", and the link doesn't work until the student taps it.
- **Very long links** may be cut by some chats. The page tells you, so you can choose fewer exercises.
- **Transcripts** are left out of the link to keep it short, unless students need them to do the exercise. The file you download always has them all.

Homework pages have a preview card for WhatsApp and ask search engines not to list them.

## What students get

| | |
|---|---|
| ✅ **Checks itself** | Per exercise or all at once. Capital letters, accents, punctuation and hyphens don't count. |
| 💾 **Saves answers** | Students can close the page and come back later on the same device. |
| 📤 **Sends results** | One button opens the share menu on a phone, or downloads the results on a computer. |
| ▶️ **Plays clips** | YouTube clips play inside the page online. From a file, YouTube opens at the right second. |
| 🖨️ **Prints** | Compact worksheets, with gaps as lines and writing boxes as ruled lines. |
| 🇦🇷 **Speaks Spanish** | Instructions and buttons in Spanish for A1 and A2. |
| 🌗 **Light and dark** | Every page has both themes. |

## Exercise types

| Type | Students… |
|---|---|
| Gap fill | type the missing words, with or without a word bank |
| Multiple choice | choose one of three or four options |
| Matching | match 5 to 8 pairs |
| Error correction | rewrite a sentence with one mistake |
| Reading comprehension | read a text and answer true or false and multiple-choice questions |
| Short writing task | write a text of a set length, with a word counter |

For reading comprehension, the homework shows your text exactly as you pasted it, and the AI writes only the questions. Each answer must quote words from the text, and HomeworkRender leaves out any question whose quote isn't there. If the text is above the level or cut off, you can let the AI adapt it.

The AI places the right answer of each multiple-choice question; HomeworkRender moves it, so it lands on a, b, c and d about equally.

From a LessonRender lesson, the homework reuses the class exercises, including true or false, ordering, sorting, short answers, odd one out, sentence transformation and open answers. It can also build new exercises from the lesson, with no AI:

| New exercise | Students… |
|---|---|
| Missing words from a clip | listen and fill one-word gaps in the transcript, with a word bank |
| Missing words from a text | fill one-word gaps in a reading text, with a word bank |
| Language from the lesson | complete class sentences with the gaps you marked, with a word bank |
| Vocabulary from the lesson | match words from the vocabulary box with their meanings |

Every new gap is one word taken from the lesson's own sentences, so the answer key is always right. Each word bank has two extra words.

## Thirteen looks

| Academic | Editorial | Concrete | Notebook | Future | Cartoon |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Exam paper, serious serif | Magazine, warm paper | Modern, bold | Playful, ruled paper | Sci-fi, neon sans | Comic book, bold |

| Modern Soft | Modern Grid | Modern Pastel | Neon |
|:---:|:---:|:---:|:---:|
| White cards, one blue | Thin lines, lots of white | A colour for each exercise | Highlighter colours: Yellow, Amber, Cyan or Pink |

Each look has a light and a dark theme. Printed copies leave out the colours and keep the layout compact.

## Files

```
index.html        the tool
editor.html       the editor, for changing a homework file
reference.html    step-by-step help, with drawings of each step
online/index.html opens homework that travels inside a link
assets/           logos, and the preview pictures for WhatsApp
```

Everything runs in the browser. The only text that leaves the page is the prompt you paste into an AI chat yourself.

Keep the files in these folders. **Open in the editor** opens `editor.html`, and the editor and `online/index.html` take the styles and exercises from `index.html`.

If a homework uses audio, video or image files from a LessonRender lesson, keep them in the same folder as the homework file, or put them online together.

## Family

<table>
<tr>
<td><b>LessonRender</b></td><td>Interactive lessons from a <code>data.md</code> file. <a href="https://github.com/jeronimovis/lessonrender">Repo</a></td>
</tr>
<tr>
<td><b>Word Dealer</b></td><td>Word games for class, written by a free AI.</td>
</tr>
<tr>
<td><b>HomeworkRender</b></td><td>Self-correcting homework.</td>
</tr>
</table>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/homeworkrender-icon-dark.png">
    <img src="assets/homeworkrender-icon-light.png" alt="" width="40">
  </picture><br>
  Made by Jerónimo Visñovezky · <a href="https://jeronimov.org">jeronimov.org</a>
</p>

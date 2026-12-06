# HomeworkRender

HomeworkRender makes self-correcting homework for students of English.

The teacher downloads one `.html` file and sends it to the students, for example on WhatsApp. Students open it on a phone or a computer, do the exercises, and the page checks their answers. When they finish, they send their results back to the teacher.

It is a sibling of [LessonRender](https://github.com/jeronimovis/lessonrender), which renders interactive lessons from a `data.md` file.

**Open the tool:** `index.html` · **Help for teachers:** `reference.html`

## Two ways to make homework

### 1. Write new exercises

A free AI writes the exercises.

1. **Describe the homework:** level, focus, topic, words or grammar to include, exercise types and number of exercises. You can paste your own material, such as an article or an exercise, or start from a LessonRender lesson.
2. **Copy the prompt** and paste it into a free AI chat: Gemini, ChatGPT, Claude, DeepSeek, Copilot or Grok. Each AI button copies the prompt and opens that AI.
3. **Paste the AI's answer** back into the page. The page reads it and lists anything it had to leave out or that needs checking.
4. **Make homework:** choose a title, a look and the extras, then download the file.

The AI can write gap fills (with or without a word bank), multiple choice, matching, error correction, sentence transformations and a short writing task. It can also add a grammar reminder at the top.

**Starting from a LessonRender lesson:** the page fills in the form from the lesson and gives the AI the lesson's texts, video transcripts, vocabulary, class sentences and discussion questions. The AI writes new items with the same language. It can also write listening exercises about the lesson's video clips. If you choose a different level, the AI adapts the material.

### 2. Reuse LessonRender exercises

Pick exercises from a LessonRender lesson file. This takes a few seconds and uses no AI.

1. Open a LessonRender `data.md` file.
2. Tick the exercises you want, or press **Pick for me** and choose how many. Pick for me chooses exercises that check themselves, covers listening, vocabulary and grammar, and leaves out pair and group work.
3. Make the homework. If an exercise needs a video, reading text or vocabulary box from an earlier exercise, it comes along.

## What students get

- Exercises that check themselves, one by one or all at once. Capital letters, accents and a final full stop don't count.
- A name line and a date line.
- Answers saved on the device, so students can close the page and come back later.
- Videos: online, the clip plays inside the page. Opened from a phone, students see a picture of the video and a note such as "Watch from 1:53 to 2:20", and YouTube opens at the right second.
- **Send my answers to my teacher:** makes a results page with the score, the score at the first check, each answer marked right or wrong, and the writing in full. On a phone it opens the share menu; on a computer it downloads.
- Optional: a "Show answers" button and an answer key at the end.
- Spanish instructions and buttons for A1 and A2.
- Four looks (Academic, Editorial, Concrete, Notebook), each with light and dark themes.
- A print version for paper copies.

## Files

| File | What it is |
|---|---|
| `index.html` | The tool. |
| `reference.html` | Step-by-step help for teachers, with drawings of each step. |

Everything runs in the browser. No data leaves the page, apart from the prompt you paste into an AI chat yourself.

If the homework uses audio, video or image files from a LessonRender lesson, put them in the same folder as the homework file, or put the homework and the files online together.

## Hosting

The tool works from a folder on your computer or online, for example on GitHub Pages. Homework files work the same way: send the file, or put it online so YouTube videos play inside the page.

## Author

Jerónimo Visñovezky · [jeronimov.org](https://jeronimov.org)

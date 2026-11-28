# התפרצות (Outbreak): R exam practice game

A phone-friendly practice game for the first-semester "Intro to R" course. Every question is a short piece of R code and
the students pick what R prints, just like the exam. The story is only flavour: a mysterious virus is spreading, and
every right answer brings the cure closer.

The interface is in Hebrew. The 5 questions in `js/questions.js` are **placeholders**, one per lab station, from easy to
hard. Replace them with the real questions.

## Play it

- **On your computer:** open `index.html` in a browser (double-click works, no server needed).
- **For the students:** publish the repo with GitHub Pages: on GitHub go to *Settings → Pages*, choose
  *Deploy from a branch*, pick the branch and the `/ (root)` folder, and save. The game will be at
  `https://<user>.github.io/<repo>/`. Send that link to the students.

Progress is saved in each student's own browser (nothing is sent anywhere).

## How the game works

- **Lab stations** (one per topic) open one after the other. Each run starts with 3 samples (lives).
- **Progress in a station is saved** after every answer: leaving and coming back continues from the next question,
  and the arrow buttons go back to the questions already answered (read-only, with the answer given and the
  explanation). A station run is reset only when it is over (all answered, or no samples left): its summary lists
  what you did, and **"סבב חדש"** starts the station again with the same questions.
- A wrong answer, or running out of time, costs a sample and shows a step-by-step explanation of what R did,
  plus why that specific wrong answer is tempting. **"הצגת השאלה שוב"** shows the code and the 4 options again,
  read-only (your answer and the right one are marked, nothing can be changed).
- Questions the students got wrong go to **"דגימות מזוהמות"** (review mode, no lives and no timer) until they answer them right.
- **"מכינים את התרופה"** is a timed mock exam with random questions from all stations and no feedback until the end,
  like the real exam.
- **"נסו ב-R"** runs the question's code in a real R inside the browser (webR). If it can't load, students can copy the
  code and paste it into RStudio.

## Adding the real questions

1. Edit `js/questions.js`. The comment at the top of the file explains every field. In short, each question has:
   the R `code`, 4 `options` written like the exam, the `answer` (0 = a … 3 = d), a `hint`, an `explanation`
   (steps, optionally with a small vector / table / output picture), and `whyWrong` for each wrong option.
2. In Hebrew text, put anything R-related inside backticks, for example `` `sum(x)` `` or `` `38.2 39.1` ``,
   so it is shown left to right. `**bold**` makes text bold.
3. Check that every answer matches what R really prints:

   ```
   node tools/check-answers.mjs
   ```

   This needs [Node.js](https://nodejs.org) and R. It runs every question's code in R and reports any mismatch.

Stations, lives, timers and the mock exam size are set in `js/config.js`. A station with no questions is shown as
"בקרוב" and doesn't block the next one.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page |
| `css/styles.css` | The look |
| `js/app.js` | The game logic |
| `js/config.js` | Settings and lab stations |
| `js/questions.js` | The question bank |
| `tools/check-answers.mjs` | Checks the answers against real R |

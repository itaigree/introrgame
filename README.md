# התפרצות (Outbreak): R exam practice game

A phone-friendly practice game for the first-semester "Intro to R" course. Every question is a short piece of R code and
the students pick what R prints, just like the exam. The story is only flavour: a mysterious virus is spreading, and
every right answer brings the cure closer.

The interface is in Hebrew. There are 7 lab stations, one per course week (1–7), with 203 questions in all: 29 per
station (10 easy, 10 medium, 9 hard), written from the course material in the exam's style. Every answer was checked in
real R, and every question was compared with the exam so that none of the exam's own questions (or close variations of
them) is in the game.

## Play it

- **On your computer:** open `index.html` in a browser (double-click works, no server needed).
- **For the students:** publish the repo with GitHub Pages: on GitHub go to *Settings → Pages*, choose
  *Deploy from a branch*, pick the branch and the `/ (root)` folder, and save. The game will be at
  `https://<user>.github.io/<repo>/`. Send that link to the students.

Progress is saved in each student's own browser. Answers and progress are never sent anywhere. The only thing the
published game sends is an anonymous visit count (next section).

The "קנה לי קפה!" button at the end of the "איך משחקים?" sheet opens a payment to the owner in bit. bit opens
its link only on a phone, so on a computer the button shows a QR code to scan. The link is `coffeeUrl` in `js/config.js` and
the code is `coffeeQr` next to it: change them together. While the link is empty there is no button.

## Visit count

GitHub Pages keeps no visitor numbers, so the published game counts visits with
[Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/): free, no cookies, nothing stored on the device.
It uses the Cloudflare site registered for `itaigree.github.io`, which also counts the other games on that address.
Cloudflare tells them apart by path (`/introrgame/`).

Each visit sends Cloudflare the page address, the referrer (the site the student came from), the browser and device,
and the load timings. Cloudflare infers the country from the connection. Nothing about answers or progress is sent.
The game keeps nothing in its address (no query string), so the address carries no student data.

**How it's set up:** the site has no build step, so the token sits at the bottom of `index.html`
(`var token = '...'`). It isn't a secret: it ends up in the page of every site that uses it. The script loads only on
`https://itaigree.github.io`, so opening `index.html` on your computer, local servers, tests and copies of the game on
other sites aren't counted. "spa" is `false`: one page view per page load.

Browsers run by a program (`navigator.webdriver`), like the ones that check the game during development, aren't counted
either.

- **Leave out your own phone or computer:** open [this link](https://itaigree.github.io/Animalstoothbrush/?count=off) on it
  once. The mark it saves in the browser (`noVisitCount`) covers all the apps on `itaigree.github.io`; the same link with
  `count=on` removes it.
- **New token:** in [Cloudflare](https://dash.cloudflare.com) go to *Web Analytics*, open the site for
  `itaigree.github.io` (or *Add a site* with that hostname, no `https://` and no path), copy only the value of `token`
  from the snippet, and paste it into `var token = '...'` in `index.html`.
- **Turn it off:** `var token = '';`
- **Custom domain:** if the game ever moves to its own domain, add a Cloudflare site for that hostname, then change
  both `var token` and `var host` in `index.html`.

**Check that it works:** open the live game on a device that isn't left out, then in the browser's developer tools (Network tab) you should see
`beacon.min.js` load from `static.cloudflareinsights.com` and a request to `cloudflareinsights.com/cdn-cgi/rum`.
The visit shows up in Cloudflare's Web Analytics within a few minutes (filter by path `/introrgame/`). Ad blockers
block the counter too, so the real number of visits is a bit higher.

## How the game works

- **The story:** the students are the lab team making the cure, and the 7 stations are the steps of that work
  (registering at the lab, collecting samples, the microscope, the sample freezer, the lab robot, the testing machine,
  the production line). Every question happens inside its station's story. A short story screen opens each station
  the first time it is played in a round, and the stories are written in `js/config.js`.
- **Lab stations** (one per week) are all open: students practise whatever they want, in any order. Each run draws
  9 of the station's questions (3 easy, 3 medium, 3 hard), questions the student has never seen first, so playing a
  station again brings new questions. A run starts with 3 samples (lives).
- **A run is saved from its first question and after every answer:** leaving and coming back continues from the next
  question, and the arrow buttons go back to the questions already answered (read-only: the code, the answer given,
  the explanation). On the home screen, a station left in the middle says so in its row ("באמצע: ניסוי 4 מתוך 9"), and
  the big button continues the one played last. With no run open, it leads to the first station that isn't completed
  yet. When the run is over (all 9 answered, or no samples left) the station opens its summary
  ("מה עשיתם בתחנה", each row opens the question) and **"שאלות חדשות"** starts a new run. A new round drops the
  saved runs.
- **Two open tabs share one run:** a tab that was left behind (the other one answered, started a new round or reset
  the progress) continues from what is saved, and doesn't write its older copy over it. The mock exam works the same
  way: both tabs answer the same exam, and it is counted once.
- **What the story wants:** under the story, every question says what the people in it want to find out
  ("רוצים לדעת כמה ..."). Usually the code does exactly that, so the story shows what R is for. In 36 of the 203
  questions the code has a **hidden bug** and does something else (for example `week1 + week2 / 2` for an average).
  After answering, a card explains the bug and the fix ("באג נסתר בקוד", or "תפסתם את הבאג!" when the answer was
  right). The answers themselves are what R really prints, as always.
- After an answer the code stays on the screen, above its explanation. A wrong answer costs a sample and shows a
  step-by-step explanation of what R did, plus why that specific wrong answer is tempting. **"הצגת השאלה שוב"** shows
  the whole question with the 4 options again, read-only.
- **The cure %** grows with right answers and reaches 100% when every station has been completed. Then
  **"מתחילים מחדש עם שאלות חדשות"** starts a new round: the stations and the cure start over, and each station
  brings questions the student hasn't seen yet. What they solved, their mistakes and their exam record are kept.
- Questions the students got wrong go to **"דגימות מזוהמות"** (review mode, no lives and no timer) until they
  answer them right, there or anywhere else in the game. An answer in the mock exam counts when the exam is handed in,
  but it doesn't clear a mistake made in practice after it.
- **"מכינים את התרופה"** is a mock exam with questions from all stations, easy to hard within each topic, and no
  feedback until the end, like the real exam. It is timed by default (90 seconds a question); students can turn the
  clock off in the menu (⋯).
- **The exam's result says what to practise:** the score in each topic, weakest first (each row opens its station),
  and then the mistakes under their topics, with the right answers folded away. The main button goes straight to
  fixing this exam's mistakes. The trophy is only for beating an earlier score.
- **A mock exam that was started stays open until it is handed in.** It is saved from its first question, after every
  choice and every step between questions. After leaving it (its X or the back button), a reload, a closed tab or a page
  the phone's browser dropped, the home screen offers it before anything else ("ממשיכים במבחן הדמה, שאלה 12", with the
  time left): the same questions, the answers given so far, and the clock, which kept running meanwhile. The stations
  and the contaminated samples can be practised in between, and a new round doesn't touch the exam.
- **Practice doesn't give the open exam away:** it shows the right answers, so until the exam is handed in or deleted
  the stations draw its questions only when a level has no others, and the contaminated samples bring them last. A new
  exam does the same with the questions that wait in a station left in the middle.
- **Leaving the exam asks first,** and says how much time is left when there is a clock. The same question has a small
  button that deletes the exam and its answers for good, after asking once more, for students who want a new one. If
  nothing was answered yet there is nothing to keep: leaving drops the exam, with or without a clock.
- **If the time runs out while the student is elsewhere in the game,** nothing is interrupted: the big button on the home
  screen then leads to the result ("לתוצאות המבחן"), and the exam is handed in when it is tapped. If it ran out while the
  page was closed, the exam is handed in on the next visit (unless nothing was answered: then it is dropped).
- **"מצב זמן בתחנות"** (off by default, in the menu) adds a countdown to every station question.
- **"נסו ב-R"** runs the question's code in a real R inside the browser (webR). Code that is still running after 10 seconds
  (a loop that never ends) is stopped. If it can't load, students can copy the
  code and paste it into RStudio.

## Adding or changing questions

1. Edit `js/questions.js`. The comment at the top of the file explains every field. In short, each question has:
   the R `code`, 4 `options` written like the exam, the `answer` (0 = a … 3 = d), a `hint`, an `explanation`
   (steps, optionally with a small vector / table / output picture), and `whyWrong` for each wrong option.
   A `goal` line says what the people in the story want to find out; write it as a goal, not a question, and don't
   give the answer away. Only when the code does **not** do that goal, add a `bug`: what went wrong and what should
   have been written.
2. In Hebrew text, put anything R-related inside backticks, for example `` `sum(x)` `` or `` `38.2 39.1` ``,
   so it is shown left to right. `**bold**` makes text bold.
3. Check that every answer matches what R really prints (see the next section). Fix everything it reports
   before you publish: the game quietly leaves out a question whose `id`, `station`, `level`, `code`, `options`
   or `answer` is broken.

Removing a question or changing its `id` is safe while students are playing: in a run that was already started, a
question they hadn't reached yet is replaced by another one from the same station (as long as the station still has
spare questions at the levels a run draws). A mock exam that is open meanwhile goes on without the question that is
gone, and is graded on the rest. After adding a station, students who
already saw the victory screen see it again once they complete the new station.

Stations (and whether they open one after the other), lives, how many questions a run draws, time mode and the
mock exam (size, clock) are set in `js/config.js`. A station with no questions is shown as
"בקרוב".

## Checking the answers with R

`tools/check-answers.mjs` runs every question's code in real R and compares it with the question. You need:

- [Node.js](https://nodejs.org) version 18 or newer (`node --version` shows yours).
- [R](https://cran.r-project.org) (any recent version). The checker runs R's `Rscript` program, so either `Rscript`
  must be on your PATH, or you set the `RSCRIPT` environment variable to its full path.

Run it from the repo folder (the one with `index.html`):

**Linux and macOS** (Terminal):

```
node tools/check-answers.mjs
```

The R installers for macOS and most Linux packages put `Rscript` on the PATH. If yours is somewhere else
(`which Rscript` prints nothing), give its path:

```
RSCRIPT=/opt/R/4.4.1/bin/Rscript node tools/check-answers.mjs
```

**Windows**: the R installer does **not** put `Rscript` on the PATH, so give its path (change `R-4.4.1` to the
folder you have under `C:\Program Files\R`).

Command Prompt (cmd):

```
set RSCRIPT=C:\Program Files\R\R-4.4.1\bin\Rscript.exe
node tools\check-answers.mjs
```

PowerShell:

```
$env:RSCRIPT = "C:\Program Files\R\R-4.4.1\bin\Rscript.exe"
node tools\check-answers.mjs
```

(Or add `C:\Program Files\R\R-4.4.1\bin` to the PATH in *Settings → System → About → Advanced system settings →
Environment Variables*, open a new window, and run just `node tools\check-answers.mjs`.)

To check another file in the same format, add its path: `node tools/check-answers.mjs my-new-questions.js`.

It prints one line per question (`ok`, `man` for a `manual` question, or `FAIL`), then either
**"All 203 questions match R."** or the list of problems, and then exits with code 1. If R can't be found it says so
once and stops. For every question it checks:

- the fields, the same way the game does: `id` and every option are strings in quotes, 4 options, `answer` 0–3,
  a known station, a `whyWrong` for every wrong option, well-formed explanation steps and pictures, and paired
  `` ` `` backticks in the Hebrew texts;
- that R prints the right option and none of the wrong ones (the code may run at most 20 seconds);
- that R prints no warning or message (students would see it too);
- that the console the game shows is exactly what R prints: the last `output` step of the explanation, or, when
  there is none, `[1] ` followed by the right option (so add an `output` step whenever R prints something else,
  for example `cat()`, a named vector, a factor or a matrix).

When the right answer is an error (its option contains the word `Error`, for example `'שגיאה (Error)'`), the check
passes when R stops with an error, and the question needs an `output` step with R's exact error message, so a typo
in the code can't pass as the intended error. A syntax error (`Error: unexpected ...`) is reported unless that
output step shows it.

Optional fields for special cases (also described at the top of `js/questions.js`):

| Field | Meaning |
| --- | --- |
| `manual: true` | Run the code but don't compare the options with R (only when the right option is Hebrew text). Warnings and the `output` step are still checked. |
| `warning: true` | R may print a warning or message for this question. The `output` step may then also include the warning lines. |
| `warning: 'coercion'` | The same, but only a warning or message containing this text is accepted. |
| `expectError: true` | The right answer is an R error even though its option has no word `Error`. |
| `expectError: false` | The right answer is not an error even though its option contains the word `Error`. |

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page |
| `css/styles.css` | The look |
| `js/app.js` | The game logic |
| `js/config.js` | Settings and lab stations |
| `js/questions.js` | The question bank |
| `tools/check-answers.mjs` | Checks the answers against real R |

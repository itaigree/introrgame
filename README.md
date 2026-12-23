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

Progress is saved in each student's own browser. Answers and progress are never sent anywhere. The only thing the
published game sends is an anonymous visit count (next section).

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

- **New token:** in [Cloudflare](https://dash.cloudflare.com) go to *Web Analytics*, open the site for
  `itaigree.github.io` (or *Add a site* with that hostname, no `https://` and no path), copy only the value of `token`
  from the snippet, and paste it into `var token = '...'` in `index.html`.
- **Turn it off:** `var token = '';`
- **Custom domain:** if the game ever moves to its own domain, add a Cloudflare site for that hostname, then change
  both `var token` and `var host` in `index.html`.

**Check that it works:** open the live game, then in the browser's developer tools (Network tab) you should see
`beacon.min.js` load from `static.cloudflareinsights.com` and a request to `cloudflareinsights.com/cdn-cgi/rum`.
The visit shows up in Cloudflare's Web Analytics within a few minutes (filter by path `/introrgame/`). Ad blockers
block the counter too, so the real number of visits is a bit higher.

## How the game works

- **Lab stations** (one per topic) open one after the other. Each run starts with 3 samples (lives). A station is
  completed when the run ends with samples left and at least one right answer. It opens again if questions are added to it.
- A wrong answer, or running out of time, costs a sample and shows a step-by-step explanation of what R did,
  plus why that specific wrong answer is tempting.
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

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the app

No build step. Open any `.html` file directly in a browser. All CSS and JS are inline in each file.

```
# open home page
start index.html

# or serve locally to avoid CORS on font fetches
npx serve .
```

## Architecture

Each helper is a **single self-contained HTML file** — no framework, no bundler, no shared JS modules. CSS and JS live inline inside `<style>` and `<script>` tags.

| File | Purpose |
|---|---|
| `index.html` | Home page — tile grid linking to all helpers |
| `math_helper.html` | Addition/subtraction up to 20 (older style) |
| `math_helper_100.html` | Addition/subtraction up to 100 |
| `nasobilka_helper.html` | Multiplication tables 1–10 (multi-select + Mix) |
| `delenie_helper.html` | Division tied to the times tables 1–10, with an optional remainder mode |
| `iy_helper.html` | Slovak i/y quiz (hard/soft/both consonants + selected words) |
| `verb_helper.html` | English verb translator + conjugation grid + quiz |

## Shared design system

The newer files (`index.html`, `math_helper_100.html`, `nasobilka_helper.html`, `delenie_helper.html`, `iy_helper.html`, `verb_helper.html`) share the same CSS custom properties:

```css
--primary: #7c6cf2;   /* lavender */
--accent:  #ff7aa8;   /* pink */
--green:   #4cc38a;
--orange:  #ffb86b;
--ink:     #2b2b3f;
--muted:   #6c6e89;
--line:    #e7e9f4;
```

Font: **Quicksand** (Google Fonts). Background: three-ellipse radial gradient on `#fafbff`. `math_helper.html` predates this system and uses Comic Sans + an orange gradient.

### h1 gradient + emoji pattern

Applying a CSS gradient to `h1` text via `background-clip:text; color:transparent` also clips child emoji, turning them solid purple. Always split the heading into two spans:

```html
<h1><span class="h1-icon">🔢</span> <span class="h1-grad">Title text</span></h1>
```

```css
h1 { color: var(--ink); }          /* emoji inherit this — visible */
h1 .h1-grad {
  background: linear-gradient(135deg, var(--primary), var(--accent));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
/* h1-icon gets no gradient — just inherits color: var(--ink) */
```

## Home button

All helpers have a fixed lavender pill button `← Domov` linking to `index.html`:

```html
<a class="home-btn" href="index.html">← Domov</a>
```

It sits directly after `<body>`, outside any wrapper div, and uses `position: fixed; top: 14px; left: 16px`. Every file also has a `@media (max-width: 600px)` block that shrinks the button and adds `padding-top: 60px` to `body` so the button doesn't overlap the page title on phones.

## SEO / social meta

The site is served from the custom domain **pomocnici.com** (see `CNAME`). Every page's `<head>` carries, right after `<title>`:

- `<meta name="description">` — unique Slovak description per page (the Google snippet).
- `<link rel="canonical">` — absolute `https://pomocnici.com/<file>.html` (home page uses `https://pomocnici.com/`).
- Favicon: `<link rel="icon" type="image/png" href="favicon.png">` (96×96) + `<link rel="apple-touch-icon" href="apple-touch-icon.png">` (180×180). Both are square center-crops of `pomocnici_emblem.png` (which is 1408×768 — using it directly makes the browser squash the favicon into a distorted oval, so a square crop is required). Built with the PowerShell System.Drawing technique (see Images section).
- **PWA / Android home-screen icon**: `<link rel="manifest" href="manifest.webmanifest">` (relative, on **every** page). `manifest.webmanifest` (repo root) declares `name`/`short_name` "Pomocníci", `display: standalone`, `background_color: #171d3a` (deep indigo), `theme_color: #7c6cf2`, and three icons: `icon-192.png` + `icon-512.png` (`purpose: "any"`) and `icon-maskable-512.png` (`purpose: "maskable"`). **Why maskable + opaque background:** Android masks home-screen icons to a circle/squircle and fills any transparency white, then shrinks non-maskable icons into a small safe circle — that's what made the icon "a small picture in a white circle." The maskable icon keeps its content inside the inner 80% safe zone on a full-bleed opaque indigo background, so Android's mask crops the background, not the medallion. All four icon PNGs are center-crops of `pomocnici_emblem.png` on a `#171d3a` background (crop x=321, y=0, size=768): `icon-192.png`/`icon-512.png` at 90%, `icon-maskable-512.png` at 80% (safe zone), `apple-touch-icon.png` at 92%. Built with the PowerShell System.Drawing technique (`g.Clear($bg)` then `DrawImage` the crop into a centered square; see Images section).
- Open Graph + Twitter card tags. **OG image is always the absolute URL `https://pomocnici.com/og_image.jpg`** — a 1200×630 (1.905:1) social-sized center-crop of the classroom hero `pomocnici_ucebna.jpg`, sized to fit Facebook/Twitter cards without letterboxing. `og:title`/`og:description` mirror the page title/description; `og:locale` is `sk_SK`.
- `index.html` also has a `WebSite` **JSON-LD** block (`application/ld+json`) — validate it parses as JSON after editing.

Rules:
- Canonical, `og:url`, `og:image`, and sitemap entries use **absolute** `pomocnici.com` URLs; everything else (internal links, favicon, images) stays **relative** so the pages also work at `dukan2309.github.io/helpers/` and when opened locally.
- Page language: all content is Slovak → `<html lang="sk">` on every file (the two math helpers were `lang="en"` by mistake — fixed).
- `robots.txt` and `sitemap.xml` live at the repo root. **When adding a new page, add a matching `<url>` entry to `sitemap.xml`.**
- Google Search Console: domain verified via a DNS TXT record at websupport.sk; sitemap submitted at `https://pomocnici.com/sitemap.xml`.

### New-page checklist

When adding a helper, copy the `<head>` block from an existing newer page and update:
- [ ] `<title>` — unique, concise
- [ ] `<meta name="description">` — unique Slovak description
- [ ] `<link rel="canonical" href="https://pomocnici.com/NEW.html">`
- [ ] `og:title`, `og:description`, `og:url` — mirror title/description/canonical
- [ ] `<html lang="sk">` on the `<html>` element
- [ ] Add `<url>` entry to `sitemap.xml`
- [ ] Add tile to `index.html` grid
- [ ] `<a class="home-btn" href="index.html">← Domov</a>` directly after `<body>`
- [ ] `@media (max-width: 600px)` block with shrunken home button + `padding-top: 60px` on `body`

## Slovak typography

All UI text (captions, feedback messages, button labels, quiz prompts) follows standard Slovak typographic rules:

- **Non-breaking spaces after one-letter words.** Single-letter prepositions and conjunctions (`k`, `v`, `s`, `z`, `o`, `a`, `i`, `u`) must not be left stranded at a line end. Bind them to the following word with a non-breaking space (U+00A0). In JS template literals use a literal NBSP character; in HTML use `&nbsp;`.
  ```js
  // ✓  wraps as "si 1 desiatku (10)\nk jednotkám."
  n.textContent = `…požičiame si 1 desiatku (10) k jednotkám.`;
  //                                               ^ NBSP here
  ```
- **i/y quiz messages** must never contain the letter pairs `i/í` or `y/ý` (the student is looking for one; seeing the other in feedback is confusing). The "nie X" suffix is appended dynamically from the clicked letter, not hardcoded.

## Quiz pattern

All helpers share the same quiz structure:

- **Score counters** `quizScore` / `quizTries` (or `score` / `tries`), displayed live. "Pokusy" uses 🎯, not ❌ (which reads as wrong answer).
- **`newQuestion()` / `newQuizQuestion()`** — picks a random item, renders the prompt.
- **`checkQuiz()` / `checkAnswer()`** — validates input, marks ✅/❌, disables inputs.
- **Ďalej** button is disabled until Skontrolovať or Neviem is triggered. Button order: Skontrolovať → Ďalej → Neviem → Koniec.
- **Summary overlay** (`finishQuiz()` / `finishSession()`) shown when word-count limit is reached or user presses Koniec.
- **Keyboard shortcuts:** the four math helpers use `Enter` = check, `N` = next, `H` = help, and `F` = finish. Preserve this convention across the math modules; see [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md). Text-answer quizzes keep their own controls (`Enter` = check / next, `End` = finish, `Esc` = cancel quiz where supported), leaving letter keys free for answers.

## Medal system

All 6 helpers award a persistent **Albert medal** (bronze/silver/gold) based on the end-of-session success rate, and keep a **per-tier count** of how many times each has been earned. Shared utility (`MEDAL_LEVELS`, `MEDAL_LABELS`, `getMedal`, `saveMedalIfBetter`, `getMedalCounts`, `addMedalCount`, `resetMedalCounts`, and the popup functions `renderMedalsRow` / `openMedals` / `closeMedals` / `resetMedalsConfirm`) is duplicated verbatim at the top of each helper's `<script>` — keep them identical when editing. **Exception:** iy's `getMedal` thresholds (and its `renderMedalsRow` `req` ranges) intentionally differ — see Thresholds below. Each helper also defines its own `const MEDAL_KEY = '<key>';`.

- **Thresholds:** `getMedal(pct, tries)` → in the 5 non-iy helpers gold ≥ 85 %, silver ≥ 70 %, bronze ≥ 55 %, else `null`. **iy uses gold ≥ 90 %, silver ≥ 70 %, bronze ≥ 50 %** (popup `req` ranges 50–69 / 70–89 / 90–100 %) — because iy scores exactly 1 point per word, so thresholds are multiples of 10 to land cleanly on the k/N score grid (e.g. on a 10-word deck: 5–6 → bronze, 7–8 → silver, 9–10 → gold). **Returns `null` when `tries < 10`** — a medal requires at least 10 answered questions/examples in the session. Call sites pass the session try count (`scoreTries` in the 4 math helpers, `total` in verb, `qAnswered` in iy). **In iy the gate is live:** the word-count selector lets the player pick 5 / 10 / 20 / ∞ words, so a 5-word session (or one ended early via Koniec) has `qAnswered < 10` and earns no medal.
- **Persistence:** two keys per helper, key ∈ `math100 / math20 / nasobilka / delenie / iy / verb`.
  - `medal_<key>` — best medal (string). `saveMedalIfBetter()` only upgrades (never downgrades); "Nový rekord! 🎉" shows when it improves.
  - `medalcount_<key>` — JSON `{"bronze":n,"silver":n,"gold":n}`. On each qualifying finish, `addMedalCount(key, level)` does **+1 to the achieved tier only** (a gold session does *not* also bump silver/bronze). Counts are **not** back-filled from a pre-existing `medal_<key>`, so a historical best shows `0×` until a new qualifying session.
- **Medal images** are **landscape ~16:9 JPEGs** `albert_bronze.jpg` / `albert_silver.jpg` / `albert_gold.jpg`. **Never crop them to a circle or tiny square** — a wide image squeezed into a small circle is unrecognizable (this was the repeated "I can't see them" bug). Always render as a full landscape thumbnail (`height: auto`, fixed `width`, `border-radius`).
- **Where medals surface:**
  - **Summary modal** (`#sum-medal`, iy builds it inline in `showDone()`): the medal earned *this session*, `.medal-img` at `max-width: 360px`.
  - **Medals popup** on each helper page: an always-visible round FAB `#medals-fab` (🏅, fixed `top:14px; right:16px`, ~44px, next to the left-side Domov button — small enough not to overlap the centered title) opens `#medals-modal`. `renderMedalsRow()` lists all three tiers as `.medal-card`s (landscape thumbnail + colored name with the medal emoji forced onto its own line + `×count` + a muted `.mc-req` line giving the %-range needed to earn it: bronze 55–69 %, silver 70–84 %, gold 85–100 % (iy: 50–69 / 70–89 / 90–100 %)); a 0-count tier is `.locked` (greyscale, dimmed). A **Vynulovať počítadlo** button → `resetMedalsConfirm()` → native `confirm()` → `resetMedalCounts(MEDAL_KEY)` clears **this helper's** counts + best only (other helpers untouched). The modal closes on ✕ or backdrop click.
  - **iy_helper has full medal parity:** the 🏅 FAB popup is visible, `showDone()` renders the medal earned this session inline (`.medal-img` + `.medal-name` + optional `.medal-new` "Nový rekord! 🎉"), and the index iy tile shows its counts like the others. (iy's results screen is the inline `.quiz-done` block, not the shared `#sum-medal` modal, so it builds the medal markup by hand with the shared `.medal-*` classes.)
  - **index.html tiles**: a `.tile-counts` row below `.range`, populated on load from `medalcount_<key>` — `🥉 n×  🥈 n×  🥇 n×` (zero tiers dimmed via `.tc-item.zero`). Shown only when the helper has at least one medal, so untouched tiles stay clean.
  - The old floating corner badge (`#medal-badge` / `renderMedalBadge`) and the index ribbon (`.tile-medal`) were **removed** — they overlapped the title and showed only the best medal.
- **Short-session hint (math, verb, iy):** when a session ends with 1–9 answered (no medal yet), the summary shows a muted hint. Math + verb use the `#sum-medal-hint` element — math helpers read *"Na získanie medaily vypočítaj aspoň 10 príkladov."*, verb reads *"Na získanie medaily odpovedz aspoň na 10 otázok."*; iy builds the hint inline in `showDone()` reading *"🏅 Medailu môžeš získať za 10 a viac slov."* (same wording as its difficulty-picker note). The hint shows purely on session count — it does **not** check for previously earned medals. In iy a short session is now reachable because the word-count selector allows 5 words and the "⬅ Koniec" button finishes & scores the session (`endQuiz()`) rather than silently returning to the picker; Koniec with 0 answered still just returns to the picker.


## math_helper_100.html specifics

Two **display modes**, chosen by a **toggle switch** (`.method-toggle` at the top of the quiz card) with two clickable labels: **riadkové počítanie** (left) ↔ **počítanie pod seba** (right). The switch is a checkbox `#col-mode` (`onColModeChanged()`); clicking either label calls `setColMode(bool)` which flips the checkbox. `applyDisplayMode()` toggles the `.active` class on `#mt-classic`/`#mt-column`.

- **Horizontal mode** (default): the main quiz card with the horizontal `num1 op num2 = [#answer-input]` line (`#h-problem`), plus all five visualization cards (`sbs-card`, `bridge-card`, `pv-card`, `grid-card`, `nl-card`).
- **Column mode** (written method, Slovak "písomný postup / stĺpcová metóda"): the five viz cards are hidden and `#h-problem` is swapped for the stacked column layout rendered into `#col-method-area` (inside the **same** quiz card — there is no separate card). The student types the answer directly into digit input boxes. Column mode is constrained to **two-digit values (≤ 99)** — `generate()`'s while-loop rejects any problem where `num1`, `num2`, or `correctAnswer` exceeds 99, so the layout only ever needs tens + ones. `onColModeChanged()` regenerates if the current problem is out of range when switching into column mode.

`applyDisplayMode()` owns all show/hide: the four viz cards by id, `bridge-card` force-hidden (re-shown by `renderBridge()` in horizontal mode only), and `#h-problem` ↔ `#col-method-area`. It runs once at init (before `nextProblem()`), on every toggle, **and at the top of `render()`** (so the post-check classic-viz cards re-hide on each new problem). Toggling mid-problem preserves reveal state via `renderAll(answered || hintUsed)`.

All visualization rendering fans out through **`renderAll(reveal)`**, which branches on `columnMode` — `render()` calls `renderAll(false)`; `checkAnswer()` calls `renderAll(true)`. Do **not** call individual `renderX()` functions from those sites.

**`renderColumnMethod(reveal)`** — stacked place-value layout on a 3-column grid (`op | T | O`, classes `.cm-op/.cm-t/.cm-o`; the redundant hundreds column was removed). num1 row, operator+num2 row, `.cm-line` rule, then the result row:
- **before reveal:** two editable answer boxes (`inputBox()` → `.cm-input`, tens + ones) — always exactly 2 regardless of operation, since column mode never exceeds 99. The tens box gets focus; typing a digit auto-advances **left→right** (tens→ones, natural writing order), and Backspace on an empty box moves back right→left (`colSibling(inp, ±1)`).
- **after reveal:** the correct answer digits, colored, with `.cm-ans` (pop animation).

**Carry / borrow school notation (reveal only).** On reveal `renderColumnMethod` annotates the **num1 row** with the marks a child writes on paper, via a small `mark(cls, txt)` → `.cm-regroup` span (orange `#f07d3a`) positioned absolutely inside the tens/ones cells (which are `position: relative`):
- **Carry** (addition, `o1 + o2 ≥ 10`): a little `1` above the tens (`.cm-carry`).
- **Borrow** (subtraction, `o1 < o2`): the tens digit gets a diagonal strike (`.cm-struck` with a rotated `::after` bar), the reduced tens value is written above it (`.cm-newtens`), and a little `1` sits on the ones (`.cm-borrowone`) so they read as `1o`.
A one-line caption (`.cm-note`, below the grid) ties the marks to words — e.g. `2 − 8 sa nedá → požičiame si 1 desiatku…` / `7 + 5 = 12 → 1 desiatku prenesieme vyššie.`. `.col-method-area` is `flex-direction: column` so the note stacks under the grid; `.col-method` has `padding-top` for the marks above the top row.

**`readColumnValue()`** assembles the entered number from the `.cm-input` boxes by place class (blank = 0); returns `NaN` if all blank. `checkAnswer()` reads it in column mode (vs `#answer-input` in horizontal). The global keydown handler skips letter shortcuts when focus is a `.cm-input` (Enter still checks).

**Post-check classic-viz reveal:** in column mode, after a correct/wrong check `checkAnswer()` calls **`showClassicVizReveal()`**, which renders **only the place-value card** (`renderPlaceValue(true)` + un-hides `pv-card`) solved for the same problem — place value is the single visualization that maps onto the written method (and its own text already narrates the carry/borrow: *"prenesieme 10!"* / *"požičali sme 10 z desiatok"*). It re-hides on the next `render()` (via `applyDisplayMode()` at its top).

**Pomoc in column mode** fills **only the ones box** with the correct ones digit (still editable) and focuses the tens box so the student works out the tens themselves; sets `hintUsed`; the student confirms with Kontrola (scores "with help"). In horizontal mode Pomoc still reveals the side visualizations.

**Scoring model** (shared by both modes — no branch on `columnMode`):

| Outcome | Variables | Points |
|---|---|---|
| Correct, no help | `scoreOkFull++` | 2 |
| Correct, used Pomoc | `scoreOkWithHelp++` | 1 |
| Wrong | (nothing extra) | 0 |

`points = 2 * scoreOkFull + scoreOkWithHelp`. `scoreTries` increments on every check. The summary shows stars based on `points / (2 * scoreTries)`.

## verb_helper.html specifics

This is the most complex file. Key data structures and functions:

- **`VERBS[]`** — master dictionary (~150 entries). Each entry: `{ en, sk[], forms, note?, impersonal? }`. `sk` is an array of Slovak infinitives.
- **`SK_PRES_IRREG`** / **`SK_PAST_IRREG`** — lookup tables for Slovak conjugation by infinitive. Every verb in the dictionary has an explicit entry; do not rely on a conjugation engine for quiz answers.
- **`skConjugate(entry, tense, pronKey)`** — returns the conjugated Slovak form. For the quiz the prompt uses `entry.sk[0]` (the infinitive) directly to avoid conjugation bugs.
- **`expectedAnswer(entry, tense, pronKey)`** — returns the expected English answer for a given tense + pronoun.
- **`pickPron()`** — returns `[label, pronKey, skKey, hint]` (4 elements). `pronKey` is one of `i / you / heshe / we / they`.
- **`getSelectedTenses()`** — reads `.quiz-tc:checked` checkboxes → array of `'pres' | 'presc' | 'past' | 'fut'`.
- **`refreshTenseRows()`** — re-renders tense input rows for the *current* verb/pronoun when checkboxes change (does **not** pick a new verb).
- **`quizWordLimit`** (0 = unlimited) / **`quizWordsAnswered`** — enforce the count selector.
- **Scoring** — one point per tense form answered correctly (`quizScore / quizTries`). Partial credit: if 1 of 4 tenses correct, score += 1, tries += 4. Closing the summary resets the score.
- **Two-stage Pomoc** — first press shows the English translation as a hint; second press reveals all correct forms and marks the question wrong. "Ďalej" button stays disabled until Skontrolovať or second Pomoc press; it shows a tooltip when disabled.
- **`quizStart` button** — always labeled "Reštartovať kvíz" after first start; always does a full reset (no "Pokračovať" state).

### Quiz card layout

The quiz card has two rows followed by tense input rows:

1. **SK row** (`.quiz-prompt`): `SK_FLAG_SVG` (inline SVG, `min-width: 130px`) + Slovak infinitive (`.sk-word`).
2. **EN row** (`.pron-row`): `GB_FLAG_SVG` (inline SVG, `min-width: 130px`) + person label (`.tense-pron`) + ghost-button hint (`.pron-info-btn`) showing e.g. `3rd person – singular`.
3. **Tense rows** (`.tense-row`): tense label (`.tense-lbl`, desktop `min-width: 130px`, mobile `flex: none; width: 120px`) + person label (`.tense-pron`) + input + feedback span.

The fixed widths on flag spans, tense labels, and pron-lbl-col keep the verb, person, and input boxes aligned in the same column across all rows. Mobile widths were measured via headless Chrome to fit the longest label.

**Flag icons** use inline SVG constants `SK_FLAG_SVG` / `GB_FLAG_SVG` (defined just above `newQuizQuestion()`). Do not use emoji flags — they render as "SK"/"GB" text on Windows. Each flag span also includes a `<span class="flag-title">SK</span>` / `<span class="flag-title">EN</span>` text label.

## JS syntax check

After any edit to a helper's `<script>` block, validate with:

```bash
node -e '
const fs=require("fs");
const html=fs.readFileSync("FILE.html","utf8");
const m=html.match(/<script>([\s\S]*)<\/script>/);
new Function(m[1]);
console.log("Syntax OK");
'
```

## Multi-select table/divisor picker pattern

`nasobilka_helper.html` and `delenie_helper.html` share the same picker pattern:

```js
let selectedTables = new Set([1]);  // or selectedDivisors
let mixMode = false;

function updatePickerUI() {
  document.querySelectorAll('.tbl-btn[data-table]').forEach(b => {
    b.disabled = mixMode;
    b.classList.toggle('active', !mixMode && selectedTables.has(+b.dataset.table));
  });
  document.getElementById('mix-btn').classList.toggle('active', mixMode);
}
function toggleTable(i) {
  if (mixMode) return;
  if (selectedTables.has(i)) { if (selectedTables.size === 1) return; selectedTables.delete(i); }
  else { selectedTables.add(i); }
  updatePickerUI(); generate(); render();
}
function toggleMix() { mixMode = !mixMode; updatePickerUI(); generate(); render(); }
```

- **Mix** disables all individual buttons via native `disabled` + global `button:disabled` CSS.
- At least one table/divisor always stays selected (last one cannot be deselected).

## delenie_helper.html specifics

Key variables: `dividend`, `divisor`, `quotient`, `remainder`, and `remainderMode`. `correctAnswer = quotient`. In default exact mode, `generate()` chooses a divisor from `selectedDivisors` (or random 1–10 in Mix), a quotient 1–10, and sets `remainder = 0`, `dividend = divisor * quotient`.

**Delenie so zvyškom:** `#remainder-mode` is a checkbox using the same `.method-toggle` / `.switch` / `.slider` styling as the counting-method toggle in `math_helper_100.html`. Its visible label is "Delenie so zvyškom". Enabling it generates a fresh question, preserves session scores, and displays a second numeric input (`#remainder-input`, labeled "Zvyšok"). This mode uses divisors 2–10, a nonzero remainder 1–(divisor−1), and a quotient 1–10 capped so the dividend stays below 100. Divisor 1 is disabled; enabling the mode removes it from the selection and selects 2 if needed. Both quotient and remainder must be correct: 2 points without help, 1 after only first-stage help, and 0 after the second stage reveals the answer. Blank/fractional values are rejected without consuming a try. `Enter` checks both fields, and `N/H/F` retain their shared math meanings.

Wrong questions store their `remainderMode`; retry restores the original mode, quotient, and remainder for each question, including mixed-mode sessions. The mode switch and divisor picker are disabled during retry and while the summary is open. A guarded `finishSession()` awards a medal once per session; its tracked retry timer is cleared when finishing, restarting, or starting another retry round.

**Two-stage remainder help:** `hintStage` starts at 0 for each question. The first Pomoc click (or H) sets it to 1 and opens `#division-help` above the visualizations with guiding steps and blanks: find the largest multiple that fits, subtract, and check that the remainder is smaller than the divisor. A compact multiplication table lists the current divisor's multiples 1–10 without selecting the answer; the full table outlines the divisor's entire row. Neither quotient nor remainder is revealed. The second Pomoc/H press (also available through "Ukázať celý postup" in the panel) sets stage 2, reveals the worked steps, compares the next multiple, shows the result and multiplication check, and reveals the diagrams. Quotients are green and remainders orange. Both answer fields and any entered values stay editable until Kontrola. "Doplniť odpoveď" returns focus to the quotient field. A correct answer after only stage 1 earns 1 point; requesting stage 2 before checking makes the question worth 0 points. The help panel explains this before revealing. Neither stage enables Ďalej or consumes an attempt. Checking after stage 1 also reveals the worked explanation; `checkAnswer()` snapshots whether the answer was already revealed before this automatic display so the earned 1 point is preserved. Next, restart, mode changes, and retry questions reset the help panel. Exact mode keeps its existing one-click visualization help and assisted 1-point scoring.

Correct answers submitted after reveal increment `scoreOkRevealed` and count as correct attempts, but add no points. HUD and summary correctness totals include this counter; wrong totals exclude it. The summary lists these answers separately under "Správnych po odhalení" with 0 points. `points = 2 * scoreOkFull + scoreOkWithHelp` remains the score and medal basis. Restart and retry reset all three correct-answer counters.

### Forward groups and remainder

Both main visualizations show `divisor` equal groups of `quotient` items. The number line builds the grouped total with forward additions, then adds any remainder separately.

| Section | Model | Example 20 ÷ 4 |
|---|---|---|
| 📏 Číselná os | **Partitive** — build 4 equal groups of 5 → answer is each jump's size | 0 → 5 → 10 → 15 → 20: 4 arcs of +5 |
| ⬛ Rozdeľovanie do skupín | **Partitive** — "share into 4 groups, how many each?" → answer is per-group size | 4 rows × 5 dots → answer = 5 |

The grid draws `divisor` rows of `quotient` dots. The caption reads `"N skupín po M"` where N = divisor, M = quotient. In remainder mode, leftover dots appear separately in orange. For 23 ÷ 4, the number line shows four +5 jumps from 0 to 20, then an orange +3 jump to 23. Only the four full groups have numbered badges; the remainder is separate. The caption connects this to `5 × 4 + 3 = 23`. Neither answer is revealed before checking or the second help stage (exact mode reveals its diagrams on the first help click).

### Number line CSS classes

| Class | Purpose |
|---|---|
| `.nl-line` | The horizontal axis bar |
| `.nl-tick` | Faint scale tick (no label) |
| `.nl-pt` | Coloured dot at each landing point (0 blue, grouped total green, intermediate lavender, remainder endpoint orange) |
| `.nl-ptlabel` | Running value shown below each landing dot |
| `.nl-arc` | Dashed semicircle for a forward jump; `.nl-group-arc` marks full groups, `.nl-remainder-arc` marks the remainder |
| `.nl-jump-num` | Circular lavender badge with group counter (1, 2, 3…) above each full-group arc |
| `.nl-sub` | "+quotient" pill inside each group arc; `.nl-remainder-sub` shows "+remainder" above the orange remainder arc |
| `.nl-remainder` | Orange interval from the grouped total to the dividend |

Before reveal: only 0 and dividend dots appear, with a grouping prompt that does not disclose the quotient. On reveal: ascending group totals, numbered positive jumps, and any separate remainder jump. The unrevealed line has a fixed 440px minimum width; the revealed line can grow within its horizontal scroll wrapper to keep small-group badges legible. Nearby grouped-total and dividend labels are staggered when the remainder is small.

### `skPlural` helper

```js
function skPlural(n, one, few, many) {
  return n === 1 ? one : (n >= 2 && n <= 4) ? few : many;
}
// e.g. skPlural(divisor, 'skok', 'skoky', 'skokov')
//      skPlural(divisor,  'skupina', 'skupiny', 'skupín')
```

### Fact family (`#fact-family`)

Exact mode shows four linked facts: `divisor × quotient = dividend`, `quotient × divisor = dividend`, `dividend ÷ divisor = quotient`, `dividend ÷ quotient = divisor`. Quotient cells show `?` until reveal. CSS classes: `.ff-dividend` (blue), `.ff-divisor` (pink), `.ff-quotient` (green). Remainder mode instead shows `divisor × quotient + remainder = dividend`, its commuted multiplication, `dividend − remainder = divisor × quotient`, and division with its remainder. Both unknowns show `?` until reveal; `.ff-remainder` is orange. The multiplication table highlights `divisor × quotient` and explains adding the remainder in `#theory-caption`.

## iy_helper.html specifics

- All words are **inline** in the file — there is no runtime fetch and no external word file. Two **separate** stores exist and are not auto-synced:
  1. **Quiz data** — the `QW` array (the fill-in-the-blank engine reads only this).
  2. **Study cards** — the hand-written `.word-list` HTML chips under "⭐ Vybrané slová" (B/M/P/R/S/V/Z) and "⚠️ Výnimky po L" (`#vynimky-words`); each `.wc` chip marks the i/y syllable with `<span class="hl">`. These are display-only.
- **Invariant: every study-card word must also be a `QW` entry** (study cards ⊆ quiz). The two are synced by *content*, not by code, so when adding a word to a study card, add the matching `QW` entry too (and vice-versa if it should be studyable). To re-check: strip tags from every `.wc`, reconstruct `b+ans+a` for every `QW` entry, and diff — the study set must be a subset. The reverse is **not** required: `QW` holds many words with no study card (obojaké i/í, tvrdé-výnimka loanwords, c→y, homonymá).
- Quiz feedback messages must **not** contain `i/í` or `y/ý` letter pairs. The "nie X" suffix is appended dynamically from the clicked letter, not hardcoded.
- Consonant categories: `TVRDE` (orange `#f07d3a`), `MAKKE` (blue `#4a90d9`), `OBOIAKE` (lavender `#7c6cf2`).
- **Word-count selector + session flow:** `chooseDiff()` renders a "Koľko slov chceš precvičiť?" row (`setCount(n)` → 5 / 10 / 20 / ∞, stored in `qCountLimit`, default 20) above the difficulty tiles, with a muted medal note under it — *"🏅 Medailu môžeš získať za 10 a viac slov."* `startQuiz(d)` builds the deck as `shuffle(pool).slice(0, qCountLimit === 0 ? pool.length : min(qCountLimit, pool.length))` — ∞ (`0`) means the whole chosen-difficulty pool. `qAnswered` counts questions actually answered (incremented once per `checkAnswer`); `showDone()` scores on `qAnswered` (not `qDeck.length`) so partial/∞ sessions score correctly, and the "⬅ Koniec" button calls `endQuiz()` (finish & score if ≥1 answered, else back to the picker).

### QW word array

Each entry in the `QW` array:

```js
{ b:'b', a:'cykel', ans:'i',
  err_fam:'bicykel nie je vybrané slovo → po "b" píšeme i',
  err_dlz:'bicykel nemá dĺžeň → píšeme i (nie í)',
  ctx:'dobrý b_cykel',   // optional — sentence shown in place of "b_cykel"
  hl:'"b"'               // optional — substring to highlight in the rule
}
```

- `b` + gap + `a` assembles the word display (e.g. `b` + `_` + `cykel`).
- `ans` is `'i' | 'í' | 'y' | 'ý'`, or an array of accepted answers.

**Difficulty** is assigned by array index via two Sets at the bottom of the script:

```js
const _D1 = new Set([0,1,…]);  // easy   🐣
const _D3 = new Set([81,86,…]); // hard   🐲
// everything else → medium 🦊
QW.forEach((w,i) => { w.d = _D3.has(i) ? 3 : _D1.has(i) ? 1 : 2; });
```

**Critical:** indices are positional. **Appending** to the end of `QW` is safe — just add the new indices to `_D1` or `_D3` as needed. **Removing or inserting** anywhere else requires decrementing/incrementing every higher index in both Sets (use a script; manual edits miss entries).

## Images

`pomocnici_ucebna.jpg` is the hero image on `index.html`. It has a colorful edge-to-edge illustration so it is used as a plain JPEG (no `mix-blend-mode`). It is clickable — a CSS lightbox overlay opens the image full-size (click or Esc to close). Images with a white/transparent background use `mix-blend-mode: multiply` to blend into the page gradient.

When converting a JPEG with a plain background to a transparent PNG, use the flood-fill C# script embedded in PowerShell (`Add-Type -TypeDefinition`) with `LockBits` for performance. Seed the flood-fill from all four edges; tune brightness/saturation thresholds to match the actual background color (sample corners first).

Other image assets at repo root: `pomocnici_stoja.jpg`, `pomocnici_stoja.png`, `pomocnici_stol.jpg`, `pomocnici_emblem.jpg`, `pomocnici_emblem.png`, `pomocnici_ucebna.jpg`.

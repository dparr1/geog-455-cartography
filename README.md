# Cartography and Geovisualization (GEOG 455)

A working-draft textbook for **GEOG 455, Cartography and Geovisualization**, at UNC-Chapel Hill, written by David
Parr from the course lectures. It is a [Quarto](https://quarto.org) book, set up the same way as the
[GEOG 215](https://github.com/dparr1/geog-215-spatial-data-science) and
[GEOG 370](https://github.com/dparr1/geog-370-geographic-information-science) textbooks: the same
sign-in, progress tracking, quizzes, questions, polls, glossary, references, admin page and
home-screen app. It was copied from the
[GEOG 491](https://github.com/dparr1/geog-491-principles-of-gis) repo, which has no R, so this book
has no R either.

The book is published in two places from this repo:

| Site | Who can read it | Built by |
|---|---|---|
| **https://geog455.org** | Students on the class roster, after signing in with an emailed code. Their progress is recorded for the instructor. | Cloudflare Workers Builds (`wrangler.jsonc`, `scripts/cloudflare-build.sh`) |
| **https://daveparr.com/cartography/** | Anyone. No sign-in, and nothing is recorded. | GitHub Action (`.github/workflows/publish.yml`), which commits the rendered book into the `daveparr.com` repo once the `DAVEPARR_DEPLOY_KEY` secret is set |

Both rebuild automatically on every push to `main`. **Neither is live yet**: see
[Setting up geog455.org](#setting-up-geog455org) below.

## Setting up geog455.org

Everything in the repo is ready; these are the one-time steps outside it.

### 1. Cloudflare (hosting)

1. **Add the domain.** If geog455.org isn't already on Cloudflare, add it (Websites ▸ Add a domain)
   and point the registrar's nameservers at Cloudflare.
2. **Create the Worker from this repo.** Workers & Pages ▸ Create ▸ Import a repository ▸
   `dparr1/geog-455-cartography`. Keep the Worker name `geog-455-cartography` (it must
   match `name` in `wrangler.jsonc`), production branch `main`, and the deploy command
   `npx wrangler deploy`. Leave the build command empty: `wrangler deploy` runs
   `scripts/cloudflare-build.sh` itself (it installs Quarto, renders the gated book with the
   `geog455` profile, and copies in the admin page and app files).
3. **Attach the domain.** Worker ▸ Settings ▸ Domains & Routes ▸ Add ▸ Custom domain ▸
   `geog455.org` (and `www.geog455.org` if you want it).

Cloudflare then builds a preview for every branch, and merging into `main` publishes geog455.org.

### 2. Supabase (sign-in and progress)

geog455.org shares the **existing** Supabase project with geog215.org, geog370.org and geog491.org, filed under
course code `geog455`. No new project is needed. In that project:

1. **SQL Editor:** add the course and the address that question emails go to:
   ```sql
   insert into public.courses (course, title, site_url)
   values ('geog455', 'GEOG 455: Cartography and Geovisualization', 'https://geog455.org')
   on conflict (course) do nothing;
   update public.courses set questions_email = 'daveparr@unc.edu' where course = 'geog455';
   ```
2. **Authentication ▸ URL Configuration ▸ Redirect URLs:** add `https://geog455.org/**`. Without it,
   the emailed sign-in link won't bring students back to geog455.org (the 6-digit code still works).
3. **Email templates:** if they still say "GEOG 215," reword them as described for GEOG 370, since
   one template serves every course.
4. **Students:** at https://geog455.org/admin/ (or either other admin page), pick **GEOG 455** in the
   Course picker, then **Add students**. An instructor with an empty `courses` list already sees
   GEOG 455; a GEOG 455-only TA is
   `insert into public.instructors (email, courses) values ('ta@unc.edu', '{geog455}');`

Details, and how to test the sign-in, are in `supabase/README.md`.

### 3. Resend (email)

Nothing to do. Sign-in and question emails go out from `mail.geog215.org`, the same as for GEOG 370
(Supabase has one SMTP sender per project).

### 4. GitHub (public copy and PDF)

- **daveparr.com copy:** add a deploy key with write access to the `daveparr.com` repo (its Settings ▸
  Deploy keys) and save the private half as this repo's `DAVEPARR_DEPLOY_KEY` Actions secret. Until
  then the Action still renders the book and PDF but skips publishing to daveparr.com.
- **PDF:** the Action publishes the PDF to this repo's `textbook-pdf` release on every push to
  `main`, and the books' "Download PDF" links point there:
  https://github.com/dparr1/geog-455-cartography/releases/download/textbook-pdf/Cartography-and-Geovisualization.pdf

### 5. Google tag (analytics)

geog455.org loads the Google tag `GTM-N54PN37T` and GA4 `G-0P8JBM51FT` (`assets/google-tag.html`, included by the
`geog455` profile only, so the daveparr.com copy and the PDF don't have it). It is listed in
`privacy.qmd` under the service providers. To change or remove it, edit that file and the
`include-in-header` list in `_quarto-geog455.yml`.

## Site layout

Every page has a top menu: **Welcome**, **Syllabus**, **Course resources**, **About**, and
**Textbook**. In the sidebar these are two parts, *Course* and *Textbook*.

| Page | File | Sign-in on geog455.org |
|---|---|---|
| Welcome (home page) | `index.qmd` | Public |
| Syllabus | `syllabus.qmd` | Public |
| Course resources: staff and office hours, class meetings, modules, schedule, deadlines | `materials.qmd` | Students only |
| About | `about.qmd` | Public |
| Privacy policy (linked from the sign-in screen and page footer) | `privacy.qmd` | Public |
| Student services (linked from the syllabus) | `student-services.qmd` | Public |
| Textbook: preface, units, chapters, chapter quizzes, glossary, references | `preface.qmd`, `units/`, `chapters/`, `glossary.qmd`, `references.qmd` | Students only |

The Welcome, Syllabus and Course resources pages come from the "Fall 2026 GEOG 455 Course Resources"
Google Doc (revision 10/13/2026): meeting times, office hours, units and modules, grading bundles,
tokens, the class schedule and the A1–A8 / P1–P3 deadline table. Update them when the doc changes.

The public pages are listed in `PUBLIC_PAGES` in `assets/auth-gate.html`; keep that list in step with
the menu in `_quarto-site.yml`.

daveparr.com/cartography/ and the PDF textbook get **only the textbook**: the unit pages,
chapters, glossary and references, with the Preface as the first page, no top menu, and **no
quizzes** (those are only on geog455.org). Links to quiz pages on the unit pages and in the Preface
are wrapped in `::: {.content-hidden when-profile="textbook"}`. The `textbook` profile
(`_quarto-textbook.yml`) lists those chapters, and `_quarto-site.yml` lists the full site; one of the
two is always active, and `site` is the default. A new chapter goes in both files.

## What's in the book

| Unit | Chapter | Quiz bank |
|:--|:--|:--|
| 1. The Science of Cartography (`units/unit-1.qmd`) | Not written yet (Modules 1–3) | |
| 2. The Art of Cartography (`units/unit-2.qmd`) | Not written yet (Modules 4–5) | |
| 3. Geovisualization (`units/unit-3.qmd`) | Not written yet (Modules 6–7) | |

The three units follow the syllabus. They have no chapters yet, so the unit pages are listed under a
plain *Textbook* part in `_quarto-site.yml` and as plain pages in `_quarto-textbook.yml`. When a
unit's first chapter is ready, turn that unit into a `part` with its chapters (the comments in both
files show how). The glossary (`glossary.yml`) and references (`references.bib`) are empty until
then.

To add more:

1. **A unit:** copy `_templates/unit.qmd` to `units/unit-<n>.qmd` and add it as a `part` in both
   `_quarto-site.yml` and `_quarto-textbook.yml`.
2. **A chapter:** copy `_templates/chapter.qmd` to `chapters/<chapter>.qmd` and list it under its unit
   in both files. Describe the unit in the Preface's *How this book is organized*, and link the chapter
   from the *Modules and the textbook* table on `materials.qmd`.
3. **Its quiz:** copy `_templates/chapter-quiz.qmd` to `chapters/<chapter>-quiz.qmd` (listed right
   after the chapter, in `_quarto-site.yml` only) and write `quizzes/<chapter>.json` from
   `_templates/quiz-bank.json`. Add the bank's `id` to `BOOK_ORDER` in `admin/index.html`. See
   `quizzes/README.md`.
4. **A unit quiz:** `_templates/unit-quiz.qmd` and a `quizzes/unit-<n>.json` that lists the unit's
   chapter banks.
5. **Key terms:** add them to `glossary.yml`. They get hover definitions in the chapters and appear on
   the Glossary page.
6. **References:** add BibTeX entries to `references.bib` and cite them as `[@key]`. Every cited work
   appears once, on the References page at the end of the book (`chapters/_metadata.yml` turns off the
   per-chapter lists).

Readers get:

- **Hover definitions for key terms** from `glossary.yml` (`filters/glossary/`).
- **Duolingo-style chapter quizzes** (`assets/quiz/`): multiple choice, true/false, fill in the
  blank, and put-the-tiles-in-order questions, with the instructor cartoon, sounds, scores and the
  weekly leaderboard.
- **Self-check questions** inside chapters, written as plain HTML that uses the
  [webexercises](https://psyteachr.github.io/webexercises/) CSS and JS in `include/` (no R needed).
- **Ask a question** on highlighted text, **polls and surveys**, **announcements** (push
  notifications), and a reading settings menu ("Aa").

## How the site works

- **Rendering.** `_quarto.yml` defines the book. There is no executable code, so Quarto alone renders
  it, locally, in the GitHub Action, and on Cloudflare.
- **geog455.org profile.** `quarto render --profile geog455` (`_quarto-geog455.yml`) adds the sign-in
  gate (`assets/auth-gate.html`), the app files, questions, polls and notifications.
- **Sign-in and progress.** The same [Supabase](https://supabase.com) project as geog215.org holds
  the roster and progress; every row is filed under course `geog455`. Students type their email and
  receive a one-time code or link, sent through Resend from `mail.geog215.org`. Only GEOG 455 roster
  and instructor emails can sign in.
- **Admin page.** https://geog455.org/admin/ (`admin/index.html`) is the same admin page as
  geog215.org/admin/; pick GEOG 455 in its Course picker. It is copied only into the geog455.org
  build, never the public copy.
- **Home-screen app.** geog455.org can be added to a phone's home screen, where it opens full screen
  with its own icon (the cover's dragon at its easel with a Navy "455" band). `pwa/` holds the manifest, icons,
  iPhone/iPad loading screens (made from `images/cover.jpg`), an offline page, and a service worker
  that saves pages a student has opened so they load offline. Supabase requests and `/admin/` are
  never cached. `assets/pwa-head.html` links them in (geog455 profile only), and the Cloudflare build
  copies them to the site root. After changing the cover, rerun `python3 scripts/make-splash.py` and
  `python3 scripts/make-icons.py path/to/AtkinsonHyperlegibleNext-ExtraBold.ttf`.
- **Colors.** The official UNC palette from https://identity.unc.edu/brand/color/
  (`assets/unc-colors.scss`): an Old East top menu with Navy text over a Carolina Blue line, Navy
  headings and buttons, and a Cloud sidebar, so the site looks different from GEOG 215 (Bolin
  Creek), GEOG 370 (Piedmont Pine) and GEOG 491 (Mountain Dusk).

## Repository layout

| Path | Contents |
|---|---|
| `index.qmd`, `syllabus.qmd`, `materials.qmd`, `about.qmd`, `privacy.qmd`, `student-services.qmd` | Course pages |
| `preface.qmd` | Textbook preface |
| `units/`, `chapters/` | Unit pages, and one `.qmd` per chapter plus its `-quiz.qmd` page |
| `_templates/` | Templates for a unit, chapter, chapter quiz, unit quiz and quiz bank (never rendered) |
| `quizzes/` | Chapter quiz question banks (JSON) and how to write them |
| `assets/quiz/` | The quiz engine (`quiz.js`, `quiz.css`), including the instructor cartoon |
| `assets/auth-gate.html` | The geog455.org sign-in screen and progress tracking |
| `admin/` | The instructor admin page |
| `supabase/` | How geog455.org uses the shared Supabase database |
| `images/` | The cover and figures |
| `glossary.yml`, `glossary.qmd` | Key terms and definitions, and the Glossary page built from them |
| `references.bib`, `references.qmd` | Cited works, and the References page built from them |
| `filters/glossary/` | Lua filter, script, and styles for the hover definitions |
| `include/` | webexercises CSS and JS |
| `_extensions/` | Quarto extension for the PDF (PrettyPDF), with this book's heading styles |
| `assets/pdf-*.tex`, `filters/pdf-characters.lua` | PDF cover, front pages, and font fallbacks |
| `scripts/cloudflare-build.sh` | Cloudflare build: installs Quarto and renders the gated book |
| `scripts/figures/` | Python scripts that draw the chapters' figures |
| `pwa/`, `assets/pwa-head.html`, `scripts/make-icons.py`, `scripts/make-splash.py` | The home-screen app: manifest, icons, loading screens, offline page and service worker |

## Working on the book

```sh
quarto preview                      # full site without the sign-in gate, live reload
quarto render --profile geog455     # geog455.org version, with the sign-in gate
quarto preview --profile textbook   # daveparr.com version: textbook only, no quizzes (the
                                    # Action also copies preface.qmd over index.qmd first)
quarto render --to PrettyPDF-pdf --profile textbook   # the PDF textbook, no quizzes
```

The PDF needs a LaTeX install (TinyTeX: `quarto install tinytex`). Its cover is `images/cover.jpg`,
placed full-page by `assets/pdf-cover.tex`. The copyright, dedication, and table of contents pages
are in `assets/pdf-front-pages.tex`.

Changes go through a pull request into `main`; Cloudflare builds a preview of each branch, and
merging publishes both sites.

## History

**November 29, 2026: the site is set up.** The structure, styling, build and deploy setup, sign-in,
progress tracking, quizzes, questions, polls, glossary, references, admin page and home-screen app
are copied from the GEOG 491 textbook (itself built from GEOG 370's and GEOG 215's), with an Old East
and UNC Navy look and app icons and loading screens made from the new cover. GEOG 491's sample chapter, quiz,
figures, glossary terms and references are removed. The Welcome, Syllabus and Course resources pages
are filled in from the Fall 2026 GEOG 455 Course Resources doc, and the three units from the
syllabus have placeholder pages.

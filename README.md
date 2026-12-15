# Armenia FactCheck — HCI University Prototype

A high-fidelity, fully interactive prototype of an evidence-based fact-checking platform and
browser extension for claims about Armenia's history, geography and cultural heritage.

Everything runs from a **single self-contained `index.html`** file. No Node.js, no npm, no Python
packages, no database, no API keys, no internet connection required for the application itself
(only the external reference links open the web).

---

## 1. How to launch it

### Option A — open the file directly (fastest)

Double-click `index.html`, or:

```
open index.html
```

Works in Safari, Chrome, Firefox and Edge on macOS.

### Option B — local development server (recommended for the presentation)

```
cd <folder containing index.html>
python3 -m http.server 8000
```

Then open:

```
http://localhost:8000
```

Option B is recommended because some browsers restrict `localStorage` on `file://` URLs. The app
detects this and warns you instead of failing silently, but on `http://localhost` all persistence
(session, saved articles, reports, settings, language, theme) works normally.

### First screen

- **Create an account** — any name, a valid-looking email and a password of 8+ characters.
- **Sign in** — works with the account you created in this browser.
- **Continue as a demo guest** — skips registration entirely.

No password is ever transmitted or stored. Only a non-reversible check value is kept in
`localStorage` so the demo sign-in can be repeated.

### Resetting the demo

`Settings → Privacy and security → Delete local demo account` returns the prototype to its
initial state. `Reset application settings` restores defaults but keeps your saved items.

---

## 2. Suggested 6-minute demonstration script

| # | Say this | Do this |
|---|---|---|
| 1 | "A user signs up and gets a short, skippable tour." | Create an account → step through onboarding |
| 2 | "The dashboard shows their own activity, not a global feed." | Point at the stat cards and the verdict donut |
| 3 | "This is the core idea — the extension works where misinformation actually spreads." | `Extension demo` → `Telegram Web` → click a coloured indicator |
| 4 | "Verdict, detected claim, evidence count, and the user stays in control." | In the popup, press `Explore` |
| 5 | "An article is not simply true or false." | Scroll to `Claim-by-claim analysis`, expand two claims |
| 6 | "Evidence is compared side by side, with limitations stated." | Scroll to `Source comparison` |
| 7 | "Reporting is evidence-based and the user edits it before anything happens." | `Generate Report` → change the language → edit a line → enable monitoring → `Simulate submission` |
| 8 | "Monitoring tells you the content changed — not that the platform acted." | `Notification Center` → `Check status now` |
| 9 | "Unverified is never treated as false." | `Submit a Claim` → submit something → status `Not Yet Verified` |
| 10 | "Four languages, light and dark, adjustable text size, and it remembers." | `Settings` → Armenian → dark → reload the page |

---

## 3. What each major feature does

### Authentication and onboarding
Simulated local sign-up/sign-in with live validation, inline error messages tied to their fields
via `aria-describedby`, a password strength meter, show/hide toggles, "remember me", a forgot-password
explanation, and a guest route. A five-step optional tour explains the platform, the extension,
evidence exploration, reports and privacy. It can be skipped and replayed from the user menu.

### Truth meter — eight verdicts plus one workflow status
Based on the CivilNetCheck rating methodology: **Correct, True & False, Mostly False, Incorrect,
Misleading, Groundless, Contradiction, Fake**, plus **Not Yet Verified** as a workflow status.
Each verdict carries a colour, a **uniquely shaped icon**, a text label, a tooltip and a full
definition, so no information is ever conveyed by colour alone. The verdict (about the claim) is
shown separately from the review status (`Pending review`, `AI-assisted preliminary analysis`,
`Expert reviewed`, `Updated after review`, `Disputed or appealed`) everywhere in the interface.

### Dashboard
Personal statistics (claims explored, correct, false or misleading, awaiting verification, saved,
reports generated, reports monitored), a CSS conic-gradient donut of verdict distribution with a
text legend and a descriptive `aria-label`, recent activity, latest fact-checks, featured historical
facts, trending topics, notification previews, report status overview, quick claim submission and
quick access to the extension demo. Every statistic is labelled as demonstration data.

### History
Three tabs — **General History**, **Verified News**, **Disinformation** — with search, verdict,
topic, platform and sort filters, quick filters for saved / reported / awaiting verification,
empty states and a confirmation dialog before clearing. Unverified claims are never shown in the
Disinformation tab and never counted as disinformation.

### Browser extension simulation
Simulated environments for an online news site, Telegram Web, Instagram Web, Facebook Web,
X / Twitter, YouTube and a general web page, each with its own visual treatment, a simulated
browser chrome and URL bar. Flagged posts get an inline indicator with icon, verdict label and an
`Explore →` affordance. Highlighting can be switched off globally, and each platform can be
disabled individually in Settings — a disabled platform shows the state a user would see after
revoking permission. Clicking an indicator or the extension button opens a panel with the article
title, detected claim, verdict, verification status, short explanation, evidence count, and
Explore / Save / Generate Report / Request Verification / Settings actions. Publishers are
fictional and posts are labelled as demonstration content.

### Explore panel
Original title, source, platform, publication date, author, claim, verdict, review status, last
reviewed date, translation availability, executive summary, detailed explanation, supporting
evidence, contradicting evidence, missing context, claim-by-claim analysis, source comparison,
expert review with methodology and conflict-of-interest disclosure, revision history, related
historical facts, and Save / Share / Generate Report / Request Correction actions.

### Claim-by-claim analysis
Articles with multiple claims expose each one as an expandable item with its own verdict,
explanation, evidence and review status, plus a distribution bar chart. The interface states
explicitly that **no numerical average is used**: one fabricated claim is not cancelled out by
accurate ones.

### Source comparison
A side-by-side table of organisation, source type, author, date, summarised evidence, original
link, relationship to the claim (supports / contradicts / provides context) and relevant
limitations. Evidence is summarised in the platform's own words rather than quoted, and **no
credibility percentage is assigned to any organisation** — the interface states that a reputable
organisation is not automatically correct about every claim.

### Partners & Sources
Seventeen organisations in four categories — Armenian fact-checking organisations, international
fact-checking tools and organisations, historical/geographical/cultural sources, and international
methodological standards — each with a category badge distinguishing potential partner, reference
source, technology provider and standards organisation. A prominent notice states that no
organisation has partnered with, endorsed or certified Armenia FactCheck and that every
relationship shown is hypothetical.

### Historical Facts
Thirteen sourced entries across ancient, medieval and modern history, geography, cultural heritage,
architecture, language and alphabet, international documents, and a methodological entry on
contested territorial topics. Each has a category, period, summary, detailed explanation, timeline,
sources with working links, related fact-checks, related facts, review status, bookmark and share.
Search and category filters included.

### News
Twenty-four demonstration articles across seven categories, covering all eight verdicts plus
Not Yet Verified, with filters by verdict, topic, platform and sort order. All articles are
labelled as demonstration content and attributed to fictional publishers.

### Report generator
For evidenced problematic claims only. Produces a structured report containing the original
article, URL, platform, selected claim, verdict, explanation, supporting evidence, source links,
a proposed correction matched to the verdict type, and the generation date. The user can pick the
claim, switch the report language between all four languages, preview, freely edit, copy, download
as `.txt`, save, simulate submission (with an explicit confirmation dialog) and enable monitoring
at a chosen interval. Nothing is ever sent to any external platform.

### Notification Center and report tracking
Tabs for all, unread, fact-check updates, report status, historical facts, expert review and
system. Mark as read, mark all as read, delete, view report, check status now, stop monitoring and
preferences. Monitored reports move through `Report generated → Awaiting user submission →
Submission recorded → Monitoring active → Content still accessible / updated / no longer
accessible / access restricted / monitoring inconclusive`. The interface repeatedly states that
content availability is **not** confirmation that a platform accepted or acted on a report.

### Settings
General (language, light/dark/system theme, four text sizes, reduced motion), platform integrations
(per-platform on/off), fact-checking preferences, report monitoring interval (hourly to weekly,
custom, manual only), notification preferences, and privacy and security (history collection,
clear history, export local data as JSON, delete local demo account, reset settings). Every
privacy setting is explained in plain language.

### Submit a Claim
URL and/or free text, additional context, topic, content language, optional screenshot preview
held in the page for the session only. URL validation and live platform detection. Submissions
receive **Not Yet Verified / Pending review** — the prototype never invents a verdict for a newly
submitted claim.

### Expert review and corrections
Reviewer role, methodology, review date, evidence examined, conflict-of-interest disclosure and
revision history, with Request a correction, Challenge this verdict, Submit additional evidence
and View previous versions. All reviewers are fictional roles; no real expert's name is used and no
expert approval is implied.

### Multilingual support
English (default), Armenian, French and Russian for navigation, buttons, verdict labels, settings,
system messages, onboarding and report templates. Article bodies stay in their original language,
and each article displays which translations exist — greyed-out language tags rather than wrong or
inconsistent machine translations. Armenian and Cyrillic render correctly throughout.

---

## 4. Mapping: implemented features → HCI usability principles

### Nielsen's ten heuristics

| # | Heuristic | Where it is implemented |
|---|---|---|
| 1 | Visibility of system status | Loading spinner on every view change; active nav item underlined and `aria-current`; unread notification counter in the header and nav; verdict + separate review status on every item; report status timeline; toast confirmations for every state change; "Saved" state reflected on buttons via `aria-pressed` |
| 2 | Match between system and the real world | Plain language throughout, no internal jargon; verdict names and definitions taken from an existing published rating methodology; the extension demo reproduces the visual conventions of real platforms; "Not Yet Verified" instead of "null" or "unrated" |
| 3 | User control and freedom | Skippable and replayable onboarding; Escape closes any panel; Cancel on every dialog; highlighting and each platform integration can be switched off; reports are fully editable before anything happens; monitoring can be stopped; history collection can be disabled; settings can be reset |
| 4 | Consistency and standards | One card, button, badge and filter pattern reused across all twelve views; the same verdict badge component everywhere; identical filter bar on History and News; standard web controls, no custom widgets that behave unexpectedly |
| 5 | Error prevention | Inline validation before submission; URL format check with live platform detection; confirmation dialogs before clearing history, simulating submission, deleting the account and resetting settings; Generate Report is only offered for evidenced problematic verdicts; destructive actions styled distinctly |
| 6 | Recognition rather than recall | Verdict legend and definitions reachable from Settings, Help and How it works; tooltips on verdict meaning; filters show their current values rather than requiring memory; saved and bookmarked states visible on the item itself; recent activity timeline |
| 7 | Flexibility and efficiency of use | Global search from the header; quick claim submission from the dashboard; quick filter chips; trending-topic shortcuts that pre-filter the news list; direct access to the extension demo from the header; keyboard operation throughout |
| 8 | Aesthetic and minimalist design | Progressive disclosure: verdict first, explanation on demand, full evidence only after `Explore`; claim details collapsed in an accordion; the dashboard summarises and links rather than showing everything at once |
| 9 | Help users recognise, diagnose and recover from errors | Error messages name the problem and the fix in plain language ("Enter a valid email address, for example name@example.com"), are tied to their field, are announced via `role="alert"`, and focus moves to the first invalid field |
| 10 | Help and documentation | `How it works` explains the conceptual architecture; `Help & About` carries the problem statement, value proposition, target users, methodology, user journeys, accessibility notes, prototype limitations and a usability feedback form; contextual explanations sit next to each privacy setting |

### Other HCI principles applied

- **User-centred design** — the interface is organised around four real tasks (check something I saw, explore the evidence, report it, follow what happened) rather than around the system's data model.
- **Clear information architecture** — nine top-level sections, each with a single responsibility; nothing important is more than two clicks from the dashboard.
- **Visual hierarchy** — one `h1` per view, consistent heading levels, a single accent colour for primary actions, verdict colour used only for verdict meaning.
- **Affordances and signifiers** — indicators look clickable and carry an `Explore →` cue; switches look like switches; external links carry an arrow and open in a new tab.
- **Immediate feedback** — every action produces a visible result within the same interaction: a toast, a state change on the control, or a new panel.
- **Progressive disclosure** — simple verdict first, evidence after `Explore`, individual claims inside an accordion, source limitations inside the comparison table.
- **Accessibility (WCAG 2.2 AA targeted)** — verdicts never rely on colour alone; full keyboard operation with a visible 3px focus ring; semantic HTML with landmarks, labelled form controls and `aria-live` regions; descriptive text alternatives for the donut chart; adjustable text size; respects the system reduced-motion preference; contrast checked in both light and dark themes.
- **Responsive design** — three breakpoints; the header collapses to icons with the search bar moving below; multi-column grids become single column; the drawer becomes full width; tested with no horizontal overflow at 390px.
- **Undo and reversibility** — saving, bookmarking, monitoring, highlighting and every integration toggle are reversible from the same control; irreversible actions are gated behind confirmation.
- **Empty and loading states** — every list has a designed empty state with a route out of it; view transitions show a spinner.

### Editorial principles, implemented in the interface

- Unverified is a workflow status, never a negative verdict, and never counted as disinformation.
- Articles are assessed claim by claim; no numerical averaging across claims.
- Established fact, disputed claim, interpretation and insufficient evidence are distinguished explicitly.
- Contested territorial and historical topics separate historical evidence, legal documents, scholarly interpretation and political claims, and present competing interpretations attributed to those who hold them.
- Evidence is summarised rather than quoted; no invented quotations, publication titles or citations.
- No credibility percentages are assigned to organisations.
- Content unavailability is distinguished from a platform accepting a report.
- Fictional publishers are used for demonstration content so that no fabricated statement is attributed to a real organisation.

---

## 5. Simulated functionality vs. production requirements

| Area | Simulated here | A production version would need |
|---|---|---|
| Claim detection | Predefined demonstration data | A claim-extraction model plus human review before publication |
| Verdicts and reviews | Written examples, fictional reviewer roles | An editorial team, a published methodology, named reviewers, a corrections policy |
| Fact-check lookup | Static data | Google Fact Check Tools API and agreements with fact-checking organisations |
| Evidence retrieval | Curated links to real institutions | Integrations with archives, academic indexes and institutional records |
| Browser extension | Simulated inside the page; no real site is read | A real extension with per-site permissions granted by the user; native mobile apps need separate integrations |
| Report submission | Recorded locally; nothing is sent | Platform reporting APIs or user-initiated submission flows, with consent at every step |
| Monitoring | States advance on demand | A scheduled availability checker with rate limiting and archiving |
| Authentication | Local, non-reversible check value | Real authentication, hashed credentials, session management |
| Storage | `localStorage` | A hosted database with backups and a published privacy policy |
| Discoverability | Static pages | Stable public URLs and structured metadata (e.g. ClaimReview) so search engines and AI assistants can discover and cite entries |
| Standards | Stated as a goal | IFCN and EFCSN compliance before claiming any accreditation |

**AI is an assistance tool in this design, not the final authority on historical truth.** Uncertain,
contested or sensitive claims go to human review, and credibility is treated as something earned
through transparent methodology, evidence quality, independent review and a visible corrections
record.

---

## 6. Usability testing checklist

Give a participant these tasks in order, without help, and record completion, time and errors.
The prototype includes a feedback form (`Help & About`) that stores responses locally and shows
the running averages.

1. Find out whether a claim about the Armenian alphabet is accurate.
2. Explain what the orange indicator above a post means — **without using the colour**. (Tests the colour-independence requirement.)
3. Find the evidence that contradicts one specific claim inside an article with several claims.
4. Generate a report about a fabricated post and change one sentence in it before submitting.
5. Switch the extension off for Instagram only, and confirm it is still on elsewhere.
6. Find a claim that has not been checked yet and ask for it to be verified.
7. Change the interface to Armenian, then back to English.
8. Change the monitoring interval to every 6 hours and confirm it survives a page reload.
9. Clear your interaction history, and say what was kept and what was removed.
10. Navigate from the dashboard to a historical fact's sources using the keyboard only.

Observation points: does the participant understand that *Not Yet Verified* is not *false*? Do they
notice the review status as distinct from the verdict? Do they realise that monitoring tracks
availability rather than platform action? Do they find the evidence limitations?

---

## 7. Technical notes

- HTML5, CSS3 and vanilla JavaScript in one file; no frameworks, no build step, no external requests.
- `localStorage` key `afc_state_v1` holds session, saved articles, bookmarks, history, reports,
  monitoring states, notifications, submissions, feedback, language, theme, text size, platform
  preferences, monitoring interval and privacy settings. Unavailable storage is detected and
  reported to the user rather than failing silently.
- Charts are CSS (`conic-gradient` donut, flex bars); icons are inline SVG. No image files.
- Verdict colours are CSS custom properties, redefined for the dark theme to keep contrast.
- State changes go through one delegated event handler, so new content is interactive immediately.
- Tested in Chromium at 1440px, 1024px and 390px, in both themes and all four languages, with no
  console errors.

---

## 8. Honest limitations

No AI model, fact-checking engine, database or external API is connected. All articles,
publishers, verdicts, reviews, reports and statistics are demonstration data created for this
university project. The browser extension is simulated inside the page and reads no real website.
No report is sent anywhere and no browsing history outside this application is read. Expert
reviewers are fictional roles. Article bodies are in English; the language selector translates the
interface and each article declares which translations would exist.

Where real historical facts are referenced, sources point to the publishing institutions
(UNESCO World Heritage Centre, UNESCO Intangible Cultural Heritage, Matenadaran, the National
Academy of Sciences of the Republic of Armenia, the Statistical Committee of the Republic of
Armenia, the United Nations Digital Library, JSTOR, Google Scholar, Europeana) rather than to
invented citations.

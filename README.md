# HomeHub – DIY Home Improvement Community

HomeHub is a website where people share DIY home improvement projects, tips and guides. You can browse projects by category (garden, painting, renovation, building), see step-by-step details with costs and materials, compare before-and-after photos, and comment, rate and like projects.


## MVP features and status

| # | Feature | Status | Where |
|---|---|---|---|
| F01 | Homepage with featured tips and projects | ✅ | `index.html` |
| F02 | Category-based browsing | ✅ | `index.html`, `projects_page.html` |
| F03 | Keyword search | ✅ | `index.html` (`script.js`) |
| F04 | Filtering and sorting | ✅ | `projects_page.html` (`filter.js`) |
| F05 | Detailed post/project page | ✅ | `project_details.html?project=...` |
| F06 | Submit a tip, guide or recommendation | ✅ | `submit_tip.html` |
| F07 | Photographs and project galleries | ✅ | `gallery.html` |
| F08 | Responsive desktop/mobile navigation | ✅ | Every page (Bootstrap hamburger navbar) |
| F09 | Registration and login pages | ✅ | `sign_up.html`, `login.html` |
| F10 | User profile page | ✅ | `profile.html` |
| F11 | Comments and discussion | ✅ | `project_details.html` |
| F12 | Ratings, likes or helpful votes | ✅ | `project_details.html` |
| F13 | About and Contact pages | ✅ | `about.html`, `contact.html` |
| F14 | Before-and-after image comparison | ✅ | `project_details.html` (slider) |
| F15 | Cost and materials breakdown | ✅ | `project_details.html` |
| F16 | Bookmark or save a project | Not selected | See MVP selection and justification |
| F17 | Ask a question and receive answers | Not selected | See MVP selection and justification |
| F18 | Product and tradesperson recommendations | Not selected | See MVP selection and justification |
| F19 | Accessibility and safety guidance | ✅ | `safety_guide.html` |
| F20 | Community moderation and reporting | ✅ | `project_details.html` (report pop-up) |
| F21 | Personalised recommendations | Not selected | See MVP selection and justification |
| F22 | AI-supported search or tagging | Not selected | See MVP selection and justification |

**Total: 17 features completed** (the PRD needs at least 16 for 70%+). The other 5 were not selected for my MVP.


## MVP selection and justification

The PRD lets each student choose their own MVP from F01–F22. I chose features that join up into **one user journey** (find a project → read it → take part → share), rather than separate pages:

| Journey step | Features | Why they belong together |
|---|---|---|
| **Find** a project | F01, F02, F03, F04, F07 | Several ways in: the homepage, categories, keyword search, filters/sorting and photos. |
| **Read** a project | F05, F14, F15, F19 | One details page holds the guide, before/after slider, cost table and safety box, so the important information is in one place. |
| **Take part** | F09, F10, F11, F12, F20 | An account and profile, then comments, ratings, likes, helpful votes and reporting on the same page. |
| **Share** | F06 | Members post their own tips, which then show on the homepage and their profile. |
| **Trust and support** | F08, F13 | Works on phones, and people can find out about HomeHub and contact it. |

**Not selected:** F16 (bookmarks), F17 (Q&A), F18 (tradesperson recommendations), F21 (personalised recommendations) and F22 (AI search/tagging).
- F17 overlaps with comments (F11), and F18 needs verified tradespeople, which the PRD warns against faking ("no unverified endorsements").
- F21 and F22 need much more sample user data to be meaningful.
- With 17 features done, the time went into testing and documentation instead (see the Gantt chart).

**Change from the first plan:** reporting (F20) was added after the main build (24 Nov) to go beyond the 16-feature threshold.


## Choice of tech stack

- **Frontend:** HTML, CSS and plain (vanilla) JavaScript.
  - Why: no build step, quick to make, and easy for a marker to open and read any file.
  - Trade-offs: more manual DOM code than a framework, but simpler for a small site like this.
- **Styling and layout:** Bootstrap 5.3.3 (loaded from a CDN) plus my own `style.css`.
  - Why: gives a responsive grid, the mobile hamburger navbar (F08), cards and pop-up modals (used for reporting, F20) without writing them from scratch.
- **Data and saving:** the browser's `localStorage`.
  - Why: there is no server, so `localStorage` lets the site remember accounts, tips, comments and votes between page reloads.
  - Important: this is **not secure** and only works in one browser on one computer. It is only for a demo/prototype.


## Version control

- I developed using Git and GitHub.

  Repository: https://github.com/manzoorammar49-arch/Assemeent_semester_1 – Student ID: [2605824]
- How I used Git:
  - Small, frequent commits, normally one commit per feature, named after the feature number (e.g. `F05 finished...` ).
  - I worked on the `main` branch and pushed to GitHub regularly.
  - Before making big changes I kept a copy of the original files in `original_backup/` (see `original_backup/HOW_TO_RESTORE.txt`).


## Project overview

**Goals:**
- Make a simple community hub where people can share and find DIY home projects and tips.
- Show the whole user flow working in the browser: sign up, log in, view a profile, browse/search/filter projects, read a project, comment, rate, like and share a tip.

**Scope and implemented features:**
- **Homepage** with featured projects, latest community tips, a keyword search and category buttons.
- **Projects page** with all 9 projects, a category filter (Garden, Painting, Renovation, Building) and sorting (newest, oldest, A–Z, Z–A).
- **Project details page** for each project: description, step-by-step guide, cost and materials table, before-and-after slider, star rating, likes, comments with "Helpful" votes, and a report button.
- **Share a tip page** where people post a tip, guide or recommendation which then shows on the page and on the homepage.
- **Gallery** of project photos.
- **Sign up / login / profile** – demo accounts saved in `localStorage`, the navbar "Login" button changes to "My profile" when logged in, and the profile shows your details and lets you edit a bio.
- **Safety & Accessibility page** with DIY safety tips and accessibility information.
- **About, Contact and Privacy Policy pages.**


## Installation (run locally)

1. Download or clone the repository:

```powershell
git clone https://github.com/manzoorammar49-arch/Assemeent_semester_1.git
```

2. Open the folder in VS Code and click **Go Live** (Live Server extension), **or** open a terminal in the project folder and run a simple server, for example with Python 3:

```powershell
python -m http.server 5500
```

3. Open the site in your browser at:

```
http://localhost:5500/index.html
```

You can also just double-click `index.html`, but a local server is better.

**To try the logged-in features:** go to Sign up, create an account, and you will be taken to your profile.


## Testing

I tested every change by hand in the browser and recorded each test, with screenshots as evidence:
- `Techstack_testing.xlsx`: my full test table. It has **89 tests: 65 pass and 24 fail**. Every fail was fixed and retested until it passed.
- `Techstack_assement_test_table.docx`: the same tests with **64 screenshots**.

Each test has a number, subject, description, expectation, result, pass/fail and comments. When a test failed, I wrote down what I would change, fixed it and ran the test again until it passed. Examples:
- Logo: tests 3–7.
- Nav bar: tests 8–12.
- Contact banner: tests 17–20.
- Footer: tests 49–51.
- Contact form success message: tests 52–54.

### Tests by feature

| Feature / area | Tests | Outcome |
|---|---|---|
| Page layout, logo and nav bar | 1, 3–12 | ✅ Pass after fixes (logo passed at 7, nav bar at 12) |
| F03 Keyword search | 2, 58, 59, 62 | ✅ Pass, including a no-match search showing "result not found" (59) |
| F13 Contact page and form | 13–33, 52–54 | ✅ Pass after fixes |
| F13 About page | 55–57 | ✅ Pass |
| Links between pages | 34–37 | ✅ Pass |
| Footer | 38–41, 49–51 | ✅ Pass after fixes |
| Project cards and extra projects | 42–48, 60, 61, 63, 72 | ✅ Pass after fixes (images not loading at 60, fixed at 61) |
| F09 Sign up / login | 64, 65, 77 | ✅ Pass at 77 (the sign up page did not work at 64 and 65) |
| F04 Filtering and sorting | 66 | ✅ Pass |
| F01 Homepage | 67 | ✅ Pass |
| F02 Category browsing | 68 | ✅ Pass |
| Privacy policy | 69, 70 | ✅ Pass |
| Same nav bar on login / sign up | 71 | ✅ Pass |
| F05 Project details page | 73, 74 | ✅ Pass |
| F15 Cost and materials breakdown | 75 | ✅ Pass |
| F08 Responsive navigation | 76, 86, 87 | ✅ Pass at 87: on a phone the hamburger did not show at first (86) because the pages had no viewport tag. I added it to all 12 pages and it works |
| Accessibility (Lighthouse) | 88, 89 | ✅ Pass at 89: Chrome Lighthouse accessibility scores went from 87–95 (average 93) to **100 on all 12 pages** (Google, n.d.) |
| F06 Share a tip | 78 | ✅ Pass, including the form not sending with an empty title |
| F07 Photo gallery | 79 | ✅ Pass: viewer, next/previous and category buttons |
| F10 User profile | 80 | ✅ Pass, including the "please log in" message when logged out |
| F11 Comments | 81 | ✅ Pass |
| F12 Ratings, likes and helpful votes | 82 | ✅ Pass: stars, like/unlike and helpful votes |
| F14 Before and after slider | 83 | ✅ Pass |
| F19 Safety and accessibility | 84 | ✅ Pass: page, footer link and a Stay safe box on every project |
| F20 Report a project | 85 | ✅ Pass, including not sending without a reason |

### Error and edge cases

As well as normal use, I tested what happens with wrong or missing input:
- **Contact form:** the form does not send with an empty name (25), an empty email (26), an email without "@" (27) or an empty message (28). This uses the browser's built-in form validation (`required` and `type="email"`) (MDN Web Docs, n.d.-a).
- **Search:** a random word that matches nothing shows "result not found" instead of a project (59).
- **Images:** when 2 project images did not load (60), I fixed the file names and retested (61).
- **Share a tip and report:** the forms do not send with an empty title (78) or with no reason picked (85).
- **Profile:** visiting the profile while logged out asks you to log in instead of showing an empty page (80).


## Known issues and limitations

| Issue | Effect | Planned fix |
|---|---|---|
| Data is only in `localStorage` | Comments, tips, votes and the account are only in one browser, and are lost if browser data is cleared | Back end and database (see below) |
| Password stored as plain text | Not secure; demo only | Hash passwords on a server (OWASP Foundation, n.d.-b) |
| One account per browser | Signing up again replaces the old account | `users` table in the database |
| Ratings and likes start from example numbers | Votes are not shared between people | `ratings` and `likes` tables |
| Bootstrap loads from a CDN | Pages need an internet connection to look right | Keep a local copy of Bootstrap |
| Reports are not sent anywhere (F20) | The report form is a mock | `reports` table and a moderator page |


## Troubleshooting and common issues

- **Login and other code stopped working on some pages**
  - Cause: the search code ran on every page, but only the homepage has a search box, so it crashed and stopped the rest of `script.js`.
  - Fix: the search code now only runs if the search box exists on the page.
- **Project details page showing the wrong project / nothing**
  - Cause: every project lives on one page (`project_details.html`) and is hidden.
  - Fix: the page reads `?project=...` from the link and only shows that project. When adding a new project, it must also be added to the `allProjects` list in `script.js`.
- **Comments/tips showing broken HTML**
  - Cause: user text was put straight into the page.
  - Fix: the `safeText()` function in `script.js` turns `<` and `>` into plain text so people cannot inject HTML.
- **Data disappears**
  - Everything is saved in `localStorage`, so clearing browser data or using a different browser starts fresh.

If something does not work, open DevTools (F12) and check the Console for errors.


## Project plan summary (how I iterated)

1. Initial setup: navbar, logo, search bar, contact page and basic CSS.
2. About, contact, login and sign up pages.
3. Filtering and sorting on the projects page, and a backup of the original files.
4. Homepage with featured projects (F01) and category browsing (F02).
5. Privacy policy, added more projects so each category has at least 2.
6. Project details page (F05) and cost & materials breakdown (F15).
7. Responsive mobile navigation (F08) and a fix for the search bug.
8. Share a tip (F06), gallery (F07), user profile (F10).
9. Comments (F11), ratings/likes/helpful votes (F12), before-and-after slider (F14).
10. Safety guidance (F19) and reporting (F20).

Notes: I did not build a backend for this submission. Bookmarks, Q&A, tradesperson recommendations, personalised recommendations and AI search are listed below as future work.


## User journeys

- **Guest:** opens the homepage, searches or clicks a category, browses projects, opens a project to read the steps and costs.
- **Sign up:** creates an account → taken to their profile → navbar now shows "My profile".
- **Login:** enters email and password → if they match the saved account, goes to the profile.
- **Profile:** sees name, email, member since date, edits their bio, logs out.
- **Read a project:** reads the guide, checks the cost and materials table, drags the before-and-after slider.
- **Take part:** leaves a comment, marks other comments as helpful, gives a star rating and likes the project.
- **Share a tip:** fills in the form on Share a tip → the tip appears in the list and on the homepage.
- **Report:** clicks Report on a project, picks a reason and sends it → sees a thank you message.


### Visual user journey

```mermaid
flowchart LR
    A([Visitor opens Home]) --> B{How do they look?}
    B -->|Search box| C[Search results F03]
    B -->|Category button| D[Projects page F02]
    B -->|Featured project| F
    B -->|Gallery| G[Photo gallery F07]
    D --> E[Filter and sort F04]
    C --> F[Project details F05]
    E --> F
    G --> F
    F --> H[Before/after F14<br>Cost table F15<br>Stay safe F19]
    H --> I{Logged in?}
    I -->|No| J[Sign up / Login F09]
    J --> K[Profile F10]
    K --> F
    I -->|Yes| L[Comment F11<br>Rate, like, helpful F12<br>Report F20]
    K --> M[Share a tip F06]
    M --> A
```


## Legal and ethical notes

- **Copyright:** project photos are used for a student project only. In a real site, users would need to confirm they own the photos they upload.
- **Privacy:** user data is stored only in the user's own browser. There is a Privacy Policy page explaining this. This is a prototype – do not use real passwords.
- **Safety:** DIY can be dangerous, so there is a Safety & Accessibility page (F19) with safety advice and reminders to use a qualified tradesperson for gas and electrical work.
- **Moderation:** users can report a project (F20). In this demo nothing is actually sent; a real site would need moderators and a review process.
- **Accessibility:** every page has `lang="en"`, a `<main>` area, headings in the right order, labels linked to their form boxes, alt text on images and a labelled menu button. All 12 pages score 100 in Chrome Lighthouse’s accessibility check (tests 88–89).


## Risk assessment

Likelihood and impact: Low / Medium / High.

| # | Risk | Likelihood | Impact | Mitigation | Status |
|---|---|---|---|---|---|
| R1 | Someone types HTML or script into a comment or tip (XSS) | Medium | High | All user text goes through `safeText()` before it is shown (OWASP Foundation, n.d.-a). | ✅ Done |
| R2 | A bug on one page stops the rest of `script.js` running | Medium | High | Each feature only runs if its elements are on the page (e.g. the search fix, 19 Nov). | ✅ Done |
| R3 | Users think the demo login is real and use a real password | Medium | High | Privacy Policy explains data stays in the browser. Future: hashed passwords on a server (OWASP Foundation, n.d.-b). | 🟡 Partly |
| R4 | Someone follows unsafe DIY advice (gas, electrics, ladders) | Medium | High | Safety & Accessibility page, a "Stay safe" box on every project, and a "use a Gas Safe engineer / qualified electrician" warning (Gas Safe Register, n.d.; Health and Safety Executive, n.d.). | ✅ Done |
| R5 | Harmful or spam content is posted | Medium | Medium | Report button and form on every project (F20). Future: moderator queue. | 🟡 Mock |
| R6 | Data is lost when browser data is cleared | High | Medium | Clearly a prototype. Future: PostgreSQL database. | 🟡 Accepted for SA1 |
| R7 | Copyright on photos | Medium | Medium | Image credits section below. Future: uploaders confirm they own their photos. | 🟡 Partly |
| R8 | Site unusable on phones or for disabled users | Medium | High | Bootstrap responsive grid, alt text, form labels, labelled menu button (W3C, 2023). | ✅ Done |
| R9 | Losing work or breaking the site while adding features | Medium | High | Git commits for every feature, pushed to GitHub, plus `original_backup/` copies (Chacon & Straub, 2014). | ✅ Done |
| R10 | Running out of time before the deadline | Medium | High | Gantt chart, features built in order of importance, documentation in the final week. | ✅ Done |


## Real-world use-cases

- A community website for DIY and home improvement fans to share projects.
- A local hardware shop or builders' merchant sharing guides with customers.
- A college construction/trades course sharing student projects.


## Good software attributes in this project

- **Simplicity:** no build step, only Bootstrap from a CDN.
- **Modularity:** each feature in `script.js` is in its own labelled section (e.g. `// COMMENTS AND DISCUSSION (F11)`) and only runs on the page it is needed; filtering is in its own file `filter.js`.
- **Reuse:** helper functions like `loadList()`, `saveList()`, `safeText()`, `todayText()` and `findProject()` are used by many features.
- **Readability:** simple comments explain what every part of the code does.
- **Responsive:** works on desktop and mobile.


## Scaling / next steps to make it production-ready

1. Add a backend API (e.g. Node/Express) with a PostgreSQL database (see the comparison above) so all users share comments, tips and votes.
2. Secure login with hashed passwords and sessions, and allow more than one account.
3. Let users upload their own project photos, stored in cloud storage.
4. Finish the remaining features: bookmarks (F16), questions and answers (F17), product and tradesperson recommendations (F18), personalised recommendations (F21) and AI search/tagging (F22).
5. Make reports actually go to a moderator dashboard.


## Comparative Analysis: Tech Stack and Framework Choices

### Why not React / Vue / Angular?

| Criterion | Vanilla JS + Bootstrap | React | Vue |
|---|---|---|---|
| **Setup time** | None – just open the files | Needs Node, npm and a build tool | Needs Node and npm |
| **Learning curve** | Built-in browser features | JSX, components, hooks, state | Templates, reactivity |
| **For this project** | ✅ Fast, easy to mark | ❌ Too much for a mostly static site | ❌ Too much for a mostly static site |
| **Big real site** | ❌ Gets messy as it grows | ✅ Good ecosystem | ✅ Good ecosystem |

**Decision:** for an assessment with simple data saved in `localStorage`, vanilla JS with Bootstrap was the quickest to build and the easiest for someone to read line by line.

### Planned backend: Node/Express vs Python/Flask

| Criterion | Node/Express | Python/Flask | Java/Spring |
|---|---|---|---|
| **Same language as frontend** | ✅ JavaScript | ❌ | ❌ |
| **Learning curve** | Easy | Easy | Harder |
| **Libraries** | npm – huge | pip – good | Heavy, enterprise |
| **For this project** | ✅ Best choice | OK | ❌ Overkill |

**Decision:** Node.js with Express (OpenJS Foundation, n.d.-a; OpenJS Foundation, n.d.-b), because the frontend is already JavaScript, so I would not need to switch languages, and the same code (for example the `allProjects` data) could move to the server. JavaScript is also the most used language in the Stack Overflow (2024) Developer Survey, so help and libraries are easy to find. Flask (Pallets, n.d.) would also work, but it adds a second language.

### Planned database: comparison

| Criterion | PostgreSQL | MySQL | MongoDB | SQLite |
|---|---|---|---|---|
| **Type** | Relational (SQL) | Relational (SQL) | Document (NoSQL) | Relational, single file |
| **Fits HomeHub's linked data** (users → projects → comments → ratings) | ✅ Foreign keys keep links correct | ✅ | 🟡 Links must be managed in code | ✅ |
| **Many users writing at once** | ✅ | ✅ | ✅ | ❌ One writer at a time (SQLite, n.d.) |
| **Flexible extra data** (tags, materials lists) | ✅ `JSONB` columns | 🟡 `JSON` columns | ✅ | 🟡 |
| **Free hosting options** | ✅ | ✅ | ✅ | Not for a live site |
| **For this project** | ✅ **Chosen** | Good alternative | OK | Good for local testing only |

**Decision:** PostgreSQL (PostgreSQL Global Development Group, n.d.). HomeHub's data is clearly related: a comment belongs to one project and one user, and a rating is one user's score for one project. A relational database with foreign keys stops "orphan" comments and duplicate votes. MongoDB (MongoDB, Inc., n.d.) is flexible, but those rules would have to be written by hand. SQLite is ideal for a quick local version (Post-MVP PM9), but it is not designed for many people writing at the same time (SQLite, n.d.).

### Data model (how today's `localStorage` would become tables)

| Now in `localStorage` | Future table | Main columns |
|---|---|---|
| `userName`, `userEmail`, `userPassword`, `userBio`, `memberSince` | `users` | id, name, email (unique), password_hash, bio, created_at |
| `allProjects` (in `script.js`) and the HTML | `projects` | id, title, category, image_url, description, cost_total, needs_professional |
| Cost tables (F15) | `materials` | id, project_id → projects, item, price |
| `homehubPosts` (F06) | `tips` | id, user_id → users, type, category, title, text, created_at |
| `homehubComments` (F11) | `comments` | id, project_id, user_id, text, created_at |
| `myRatings`, `myLikes` (F12) | `ratings`, `likes` | project_id, user_id, stars / liked (one per user per project) |
| `helpfulVotes` (F12) | `helpful_votes` | comment_id, user_id |
| Report form (F20) | `reports` | id, project_id, reason, details, status (new / reviewed) |

### Integration: how the frontend would talk to the backend

The frontend stays as it is, but the `loadList()` / `saveList()` functions in `script.js` would be replaced by `fetch()` calls to a REST API that sends and receives JSON (MDN Web Docs, n.d.-c).

| Method and URL | Used by | What it does |
|---|---|---|
| `POST /api/signup`, `POST /api/login`, `POST /api/logout` | F09 | Create an account (password hashed with bcrypt), start/end a session |
| `GET /api/me`, `PUT /api/me` | F10 | Read and update the logged-in profile |
| `GET /api/projects?category=&sort=&q=` | F02, F03, F04 | Search, filter and sort on the server |
| `GET /api/projects/:id` | F05, F15 | One project with its materials |
| `GET/POST /api/projects/:id/comments` | F11 | Read and add comments |
| `PUT /api/projects/:id/rating`, `PUT /api/projects/:id/like` | F12 | Save a rating or like (one per user) |
| `GET/POST /api/tips` | F06 | Read and share tips |
| `POST /api/reports` | F20 | Send a report to the moderators |

**Security when it goes live:**
- Passwords stored only as bcrypt hashes, never plain text (OWASP Foundation, n.d.-b).
- All user text checked on the server as well as escaped when shown, to stop XSS (OWASP Foundation, n.d.-a).
- HTTPS only.
- Users' personal data handled under UK GDPR, with a way to delete an account (Information Commissioner's Office, n.d.).

### Deployment plan

| Part | Option | Why |
|---|---|---|
| Frontend (HTML, CSS, JS) | GitHub Pages or Netlify | Free static hosting straight from the GitHub repo |
| Backend (Express API) | Render or Railway | Free/low-cost Node hosting that redeploys on every `git push` |
| Database | Managed PostgreSQL (e.g. Neon or Supabase) | Backups and updates are handled for you |
| Photos | Cloud storage (e.g. Cloudinary or Amazon S3) | Keeps large files out of the database |
| Secrets | Environment variables | Database passwords never go into Git |


## Site Map (Text Layout)

```
HomeHub (index.html)
├── Home (index.html)
│   ├── Keyword search
│   ├── Category buttons
│   ├── Featured projects
│   ├── Latest community tips
│   └── Sign up / Login call to action
│
├── Projects (projects_page.html)
│   ├── Filter by category
│   ├── Sort (newest, oldest, A–Z, Z–A)
│   └── Project Details (project_details.html?project=...)
│       ├── Step-by-step guide
│       ├── Cost & materials breakdown
│       ├── Before-and-after slider
│       ├── Star rating & likes
│       ├── Comments + Helpful votes
│       └── Report project (pop-up)
│
├── Gallery (gallery.html)
├── Share a tip (submit_tip.html)
├── Safety & Accessibility (safety_guide.html)
│
├── Account
│   ├── Sign up (sign_up.html) → Profile
│   ├── Login (login.html) → Profile
│   └── Profile (profile.html)
│       ├── Details & member since
│       ├── Edit bio
│       └── Log out
│
└── Information
    ├── About (about.html)
    ├── Contact (contact.html)
    └── Privacy Policy (privacy_policy.html)
```


## Comparative Table: HomeHub vs Similar Platforms

| Feature | HomeHub (MVP) | Instructables | Pinterest |
|---|---|---|---|
| **Project guides** | ✅ Steps + photos | ✅ Very detailed | 🟡 Mostly links to other sites |
| **Cost & materials breakdown** | ✅ On every project | 🟡 Supplies list only | ❌ |
| **Before-and-after slider** | ✅ | ❌ | ❌ |
| **Comments** | ✅ With helpful votes | ✅ | ✅ |
| **Ratings / likes** | ✅ Stars + likes | ✅ Favourites | ✅ Saves |
| **Safety guidance** | ✅ Dedicated page | 🟡 Per project | ❌ |
| **Reporting** | 🟡 Demo pop-up | ✅ | ✅ |
| **Bookmarks** | ❌ Future work | ✅ | ✅ |
| **Backend** | None (static) | Full | Full |

**What makes HomeHub different:**
- **Cost and materials breakdown** on every project so people know the budget before they start.
- **Before-and-after slider** to clearly see the result.
- **Safety first** – a dedicated safety and accessibility page.
- **Lightweight** – runs fully in the browser with no backend.

### Critical gaps (before production)
1. **No secure login** – plain-text password in `localStorage`.
2. **No database** – data is only in one browser.
3. **No photo uploads** – project photos are fixed files.
4. **5 MVP features not done** – F16, F17, F18, F21, F22.

### How future work fixes the gaps
1. Express + PostgreSQL backend to replace `localStorage`.
2. Hashed passwords or Google login.
3. Photo uploads to cloud storage.
4. Build bookmarks and Q&A first (easiest), then recommendations and AI tagging.


## In-code documentation (where to look)

- `script.js`
  - `allProjects` – the list of all projects (id, title, category, image, tags).
  - `loadList()` / `saveList()` / `loadObject()` – save and load data in `localStorage`.
  - `safeText()` – stops HTML being injected into the page.
  - Keyword search (F03) – `runSearch()`.
  - Login and sign up forms (F09).
  - Submit a tip (F06) – `postCard()`, `showPosts()`, saved as `homehubPosts`.
  - Photo gallery (F07).
  - Navbar login button and profile page (F10).
  - Comments (F11) – `showComments()`, saved as `homehubComments`.
  - Ratings, likes, helpful votes (F12) – `showVotes()`, saved as `myRatings`, `myLikes`, `helpfulVotes`.
  - Before-and-after slider (F14) – `setUpCompareBox()`.
  - Report a project (F20).
- `filter.js` – category filter and sorting on the projects page (F04), `updateProjects()`.
- `style.css` – my own styles on top of Bootstrap.


## Reflections and Timeline Changes

### What went well
- I got 17 features working, one more than the 16 needed, and they all link together so a user can go from the homepage to a project, comment on it, rate it and share their own tip.
- Testing after every small change worked well for me. Fails like the logo being too big (tests 3–7) and the nav bar being jumbled (tests 8–12) showed me exactly what to fix next, and I kept going until each one passed.
- Using Bootstrap saved me a lot of time. The grid, cards, hamburger menu and pop-ups all came ready made, so I could spend my time on the features instead.

### What changed from my plan
- At first I was going to make a separate page for every project. I changed it to one details page that shows the right project from the link (`?project=garden`). This was much easier to keep up to date, because I only had to change the layout once.
- I added 3 more projects so every category had at least 2. With only 1 project in a category, the filter and category buttons didn't really show they were working.
- I kept all my JavaScript in `script.js` (apart from `filter.js`) so everything is in one place and is easier for me to explain.
- I didn't do F16, F17, F18, F21 and F22. Once I had 16 features, I decided it was better to spend my time on testing and the README than on more features.
- Reporting (F20) was added later, on 24 Nov, after the main build, to take me past 16 features.

### Challenges and how I solved them
- **Search breaking other pages:** the search code ran on every page, but only the homepage has a search box. It crashed and stopped the rest of `script.js`, which meant login and sign up stopped working (tests 64 and 65 failed). I fixed it by only running the search code when the search box is on the page, and sign up and login then passed (test 77).
- **Images not loading:** two project photos didn't show (test 60) because the file names in my code didn't match the real files. I fixed the names and they loaded (test 61).
- **Keeping every page the same:** the navbar and footer are copied into every page, so any change (like the hamburger menu or the footer links) had to be made 12 times. In the future I would use a framework or templates so it only has to be written once.
- **No real database:** everything is saved in `localStorage`, so comments, tips and votes only stay in one browser, and the password is not secure. I learned why a real site needs a back end, which is why I planned Express and PostgreSQL for next semester.

### What I would do differently
- Set up my test table with feature numbers from the start, so every feature has its tests and screenshots as I build it, not at the end.
- Start the README earlier instead of leaving most of it to the last week.
- Use my own photos, or free ones from sites like Unsplash, so I don't have to worry about copyright.

### Use of AI
- I used AI (Claude) to help me with code, debugging, the README and my Gantt chart. It helped me understand things like `localStorage` and reading the link with `URLSearchParams`, but I had to test everything myself and fix the things that didn't work.

### Timeline (from my Git history)
- Week 6 (5–8 Nov) = got the brief on Thursday, planning, MVP list, repo setup, logo.
- Week 7 (9–15 Nov) = navbar, search bar, contact and about pages, page layout, login and sign up pages.
- Week 8 (16–22 Nov) = filtering and sorting, homepage, categories, privacy policy, project details, cost breakdown, responsive navbar, share a tip, gallery, profile, comments, ratings and likes, before-and-after slider, safety guide.
- Week 9 (23–29 Nov) = reporting feature, README, wireframes and site map.
- Week 10 (30 Nov – 2 Dec) = test table and screenshots, back end plan, references, image credits, Gantt chart, then hand in on Wed 2 Dec.


## References (APA 7th edition)

Anthropic. (2026). *Claude* (Opus 5.5) [Large language model]. https://claude.ai/

Bootstrap Team. (n.d.). *Bootstrap 5.3 documentation*. Retrieved December 1, 2026, from https://getbootstrap.com/docs/5.3/getting-started/introduction/

Chacon, S., & Straub, B. (2014). *Pro Git* (2nd ed.). Apress. https://git-scm.com/book/en/v2

Gas Safe Register. (n.d.). *Gas Safe Register*. Retrieved December 1, 2026, from https://www.gassaferegister.co.uk/

Google. (n.d.). *Lighthouse accessibility scoring*. Chrome for Developers. Retrieved December 1, 2026, from https://developer.chrome.com/docs/lighthouse/accessibility/scoring

Health and Safety Executive. (n.d.). *Working at height*. Retrieved December 1, 2026, from https://www.hse.gov.uk/work-at-height/

Information Commissioner's Office. (n.d.). *UK GDPR guidance and resources*. Retrieved December 1, 2026, from https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/

Instructables. (n.d.). *Instructables*. Retrieved December 1, 2026, from https://www.instructables.com/

Intellectual Property Office. (2014). *Exceptions to copyright*. GOV.UK. https://www.gov.uk/guidance/exceptions-to-copyright

MDN Web Docs. (n.d.-a). *Client-side form validation*. Mozilla. Retrieved December 1, 2026, from https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation

MDN Web Docs. (n.d.-b). *Window: localStorage property*. Mozilla. Retrieved December 1, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

MDN Web Docs. (n.d.-c). *Using the Fetch API*. Mozilla. Retrieved December 1, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

MDN Web Docs. (n.d.-d). *URLSearchParams*. Mozilla. Retrieved December 1, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams

MongoDB, Inc. (n.d.). *MongoDB documentation*. Retrieved December 1, 2026, from https://www.mongodb.com/docs/

Nielsen, J. (1994). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

OpenJS Foundation. (n.d.-a). *Express*. Retrieved December 1, 2026, from https://expressjs.com/

OpenJS Foundation. (n.d.-b). *About Node.js*. Retrieved December 1, 2026, from https://nodejs.org/en/about

OWASP Foundation. (n.d.-a). *Cross site scripting prevention cheat sheet*. Retrieved December 1, 2026, from https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

OWASP Foundation. (n.d.-b). *Password storage cheat sheet*. Retrieved December 1, 2026, from https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

Pallets. (n.d.). *Flask documentation*. Retrieved December 1, 2026, from https://flask.palletsprojects.com/

Pinterest. (n.d.). *Pinterest*. Retrieved December 1, 2026, from https://www.pinterest.com/

PostgreSQL Global Development Group. (n.d.). *PostgreSQL documentation*. Retrieved December 1, 2026, from https://www.postgresql.org/docs/current/

Python Software Foundation. (n.d.). *http.server — HTTP servers*. Retrieved December 1, 2026, from https://docs.python.org/3/library/http.server.html

SQLite. (n.d.). *Appropriate uses for SQLite*. Retrieved December 1, 2026, from https://www.sqlite.org/whentouse.html

Stack Overflow. (2024). *2024 developer survey*. https://survey.stackoverflow.co/2024/

W3C. (2023). *Web content accessibility guidelines (WCAG) 2.2*. https://www.w3.org/TR/WCAG22/


## Gantt Chart / Project Timeline

My Gantt chart is in the Excel file **`HomeHub_Gantt_Chart.xlsx`**. Open it in Excel to see it:
- **Gantt Chart** tab: the chart, with a bar for every task from 5 Nov to the deadline on 2 Dec.
- **Task List** tab: every task with its start and end date, status and the Git commit it came from.
- **Progress Summary** tab: how many tasks and features are done.
- **Timeline Changes** tab: how my plan changed as I went.

The dates come from my Git commit history. I got the brief on Thursday 5 Nov (Week 6) and the deadline is Wednesday 2 Dec at 12:00 (Week 10).

| Week | Phase | Dates | What happened |
|---|---|---|---|
| Week 6 | Planning and setup | 5 – 8 Nov | Got the brief, picked my MVP from the PRD, set up the GitHub repo, made the logo |
| Week 7 | Layout and core pages | 9 – 15 Nov | Navbar, search bar (F03), Contact and About pages (F13), layout and CSS, login and sign up (F09) |
| Week 8 | Core MVP features | 17 Nov | Filtering and sorting (F04), homepage (F01), categories (F02), project details (F05), cost breakdown (F15), responsive nav (F08) |
| Week 8–9 | Community features | 19 – 24 Nov | Search bug fix, share a tip (F06), gallery (F07), profile (F10), comments (F11), ratings and likes (F12), before-and-after (F14), safety guide (F19), reporting (F20) |
| Week 9–10 | Documentation and testing | 24 Nov – 1 Dec | README, wireframes, site map, test table and screenshots, back end plan, references |
| Week 10 | Hand in | Wed 2 Dec, 12:00 | Zip and upload to Moodle |

Most features were done by the end of Week 8. The last week went on reporting (F20), testing and documentation.


## Site Map (Figma)

![My Figma Site Map](figma_site_map.png)

Made in FigJam. Blue = Explore, yellow = Community, purple = Account, grey = Information.

- Home (`index.html`)
  - Projects (`projects_page.html`) → Project Details (`project_details.html`)
  - Gallery (`gallery.html`)
  - Share a tip (`submit_tip.html`)
  - Safety & Accessibility (`safety_guide.html`)
  - About / Contact / Privacy Policy / Login / Sign up / Profile


## Wireframes (Figma)

Low-fidelity grey-box wireframes made in Figma before styling. The navbar, footer and project card are Figma components, so they are the same on every page.

### Home – desktop
![Home desktop wireframe](wireframes/home_desktop.png)

### Projects – desktop (filter, sort and project grid)
![Projects desktop wireframe](wireframes/projects_desktop.png)

### Project details – desktop
Shows the before-and-after slider (F14), cost and materials table (F15), safety box (F19), ratings and likes (F12), comments (F11) and the report button (F20).

![Project details desktop wireframe](wireframes/project_details_desktop.png)

### Report pop-up (F20)
![Report modal wireframe](wireframes/report_modal.png)

### Profile – desktop (F10)
![Profile desktop wireframe](wireframes/profile_desktop.png)

### Mobile – home page and open menu (F08)
<p>
  <img src="wireframes/home_mobile.png" alt="Home mobile wireframe" width="300">
  &nbsp;&nbsp;
  <img src="wireframes/mobile_menu_open.png" alt="Mobile menu open wireframe" width="300">
</p>


## Implemented mitigations

- **Search crash fix:** search code only runs on the page that has the search box, so it no longer breaks login and other code (`script.js`).
- **HTML injection:** all user text (tips, comments) goes through `safeText()` before it is shown (`script.js`).
- **Backups:** original files kept in `original_backup/` with restore instructions.
- **User guidance:** Privacy Policy and Safety pages explain how data is stored and how to do DIY safely.


## Image credits

I found the photos with a Google Images search. They belong to their owners and are copyrighted.

| File | Used for | Source | Free or copyrighted? |
|---|---|---|---|
| `logo.jpg` | HomeHub logo | Google Images search | Copyrighted |
| `garden_makeover.jpg` | Garden makeover | Google Images search | Copyrighted |
| `drywall_shelves.jpg` | Dry wall Shelves | Google Images search | Copyrighted |
| `bedroom_painting.jpg` | Painting my bedroom | Google Images search | Copyrighted |
| `kitchen_renovation.jpg` | Kitchen Renovation | Google Images search | Copyrighted |
| `laminating_floor.jpg` | Laminated floor | Google Images search | Copyrighted |
| `vegetabe_garden.jpg` | Vegetable Garden | Google Images search | Copyrighted |
| `bathroom_renovation.jpg` | Bathroom Renovation | Google Images search, from Designthusiasm (watermark on the photo) | Copyrighted |
| `painting_fence.jpg` | Painting the Fence | Google Images search | Copyrighted |
| `building_ikea.jpg` | Building IKEA Shelves | Google Images search | Copyrighted |
| Before/after photos (F14) | Vegetable Garden slider | Google Images search | Copyrighted |

**Why this is okay for now:**
- HomeHub is a student prototype for this assessment. It is **not a live website** and makes no money.
- The photos are only mock content to show how the site would look.
- UK copyright law allows limited use of other people's work for private study and for illustration for instruction (Intellectual Property Office, 2014).
- Names in "Shared by" (e.g. Peter Parker, Miles Morales) are made up, and no real personal information is shown.

**Before going live:** I would swap these for my own photos, or free-to-use photos (for example from Unsplash or Pexels), and give each one a proper credit. Real users would also have to confirm they own any photos they upload.


## AI USE ACKNOWLEDGMENT

I used generative AI (Claude by Anthropic, used through Claude Code in VS Code) (Anthropic, 2026) to:
- **Help write and debug code.** AI helped write and fix the HTML, CSS and JavaScript. It also found and helped fix the bug where the search code stopped login working.
- **Explain things I didn't understand**, such as `localStorage`, reading the link with `URLSearchParams`, and Bootstrap's grid and pop-ups.
- **Draft parts of this README**, including the MVP justification, testing summary, back end and database plan, risk assessment, image credits, references and reflections.
- **Make my Gantt chart, run tests 86–89 (phone and Lighthouse) and fix mobile and accessibility issues.**

**What I did myself:**
- I chose the project idea, the design and the features.
- I tested my features in the browser, filled in my test table and took the screenshots for tests 1–85.
- I checked the AI's code and text, and changed anything that was wrong or didn't fit my project.
- I made all my Git commits.
- I made the wireframes and site map in Figma.

# Dot Bookstore: Website Overhaul Proposal

Author: Wessal Ayman · Group <3> · 1 January 2027

## 1. Today's site: what it has, and 3 problems from your audit

The Dot Bookstore page today is one static page: a hero header with the shop name and a line of description, a "Book of the week" card with a price and an Order button, and a footer. It is plain HTML and CSS published with GitHub Pages, and every change is a commit to the repository. The page is fast and accessible, but the audit found three problems.

- No meta description in the head of index.html, so a search engine has nothing to show under the link (SEO 90).
- The browser asks for favicon.ico and gets a 404, which logs a console error and leaves the tab without an icon (Best practices 96).
- style.css is served with a short cache lifetime, so a returning visitor downloads it again (Performance diagnostic).

## 2. Lighthouse audit: category, score, top finding, fix

| Category | Score | Top finding | Fix |
| --- | --- | --- | --- |
| Performance | 100 | Nothing blocking; style.css is served with a short cache lifetime | Serve static files with a long Cache-Control header on the new host |
| Accessibility | 100 | Nothing flagged on this page | Keep alt text on every book cover in the new catalogue |
| Best practices | 96 | favicon.ico returns 404 and logs a console error | Add favicon.svg and link it in the head |
| SEO | 90 | The document has no meta description | Add a description that names the shop, the city and the offer |

Audit run on 1 January 2027 with Lighthouse 12 on Mobile. The missing meta description and the favicon 404 are already fixed on the live page; the short cache lifetime needs a host where we control the headers.
![Lighthouse scores before the overhaul](images/lighthouse-before.png)

## 3. Goals

1. Performance 90 or more on Mobile, with Largest Contentful Paint under 2.5 seconds on a 4G connection.
2. Accessibility 100 on every page, with alt text on every book cover and a text contrast ratio of at least 4.5:1.
3. A working "Notify me" form, where a visitor submits an email and the owner sees it in a list, and catalogue search answers in under one second for 1,000 books.

## 4. Proposed site: pages and features

The new site is a hybrid: static pages where the content rarely changes, and a full-stack app where it does.

- **About page: static.** It is one page of text and photos that changes a few times a year, so HTML and CSS on GitHub Pages is enough, and it stays fast and free to serve.
- **Catalogue: full-stack.** Books change every week, customers need to search and filter, and the list has to come from one place, so it needs a front end, an API and a database.
- **Notify me form: full-stack.** It has to store an email against a book and let the owner read the list later, which a static page cannot do on its own.
- **Home page: static.** It stays HTML and CSS, and takes the Book of the week from the API once the app is ready.

## 5. Tools

- **Front end:** HTML, CSS and JavaScript. No framework at first, because the pages are small.
- **API:** Node.js with Express.
- **Database:** PostgreSQL, with one table for books and one for notify requests.
- **Version control and review:** Git and GitHub, with a branch and a pull request for every change.
- **Hosting:** GitHub Pages for the static pages, a Node-capable host for the API, and HTTPS on both.

## 6. Plan: phases 1, 2 and 3

- **Phase 1, the static shell.** Rebuild the home and About pages, fix everything the audit found (meta description, favicon, alt text, HTTPS), and show the catalogue as a list read from one JSON file. Ships: a fast, accessible site that already shows the right books.
- **Phase 2, the catalogue app.** Add the API and the PostgreSQL database, move the books out of the JSON file, and build search and book detail pages. Ships: a catalogue the owner can update in one place.
- **Phase 3, the Notify me form.** Add the form, store each request against its book, and give the owner a private list of them. Then run Lighthouse again and compare the scores with the goals in section 3. Ships: the feature the owner asked for, on top of a catalogue that is already correct.

The order follows the dependencies: phase 1 removes the problems that hurt customers today and ships in the first week, phase 2 gives the book data one home, and phase 3 needs that home before it can store a request.

## 7. How we work: branches, pull requests and reviews

Nobody commits to main. Every change starts on a branch named after the work, such as feature/catalogue-search or fix/alt-text.

Every branch is pushed and opened as a pull request, which uses the repository's template: what changed, and how to check it.

One other developer reviews the pull request, leaves at least one comment on a line, and requests a change if something is wrong. The author pushes the fix to the same branch, so the comment and the fix stay together.

The reviewer merges after approval, and main deploys automatically, so main is always a state that could go live.

Before merging, the author pulls main into the branch and resolves any conflict there, never on main.

## 8. Risks

- **The catalogue goes out of date again.** The owner's complaint today is that the book list is edited by hand. Once the database is the only place the books live and the owner edits them in one screen, there is nothing left to fall behind, and we compare the list with the shop's stock every week for the first month.
- **The Notify me form collects personal data.** We store only the email and the book it belongs to, say next to the field what it will be used for, delete a request when the person asks, and keep the list visible to the owner only.

## Part A answers

**1. Static site or full-stack app.**

The About page is best as a static page, because it is text and photos that change a few times a year, and HTML and CSS on GitHub Pages serves it fast and free. The catalogue needs a full-stack app, because books change every week and customers have to search them, which means one database behind an API instead of a hand-edited file. The Notify me form also needs the full-stack side, since it has to store an email against a book and let the owner read the list. So the site is a hybrid, with static pages kept where nothing has to be stored.

**2. The three most important problems on the old site.**

The first is Performance 38 with a 7.8 second Largest Contentful Paint, caused by a 2.4 MB hero photo, and it hurts every phone customer on a weak connection, who leaves before the page appears; the fix is to compress that photo to under 200 KB and lazy-load the covers below it. The second is Accessibility 72, from light grey text on white and covers with no alt text, which hurts low-vision readers and anyone using a screen reader; the fix is a contrast ratio of at least 4.5:1 and a real description on every cover. The third is Best Practices 75 from loading over http://, which hurts everyone, because browsers mark the page as not secure and anything typed into it can be read in transit; the fix is HTTPS with a redirect from http.

**3. Build order, and how the team uses Git and GitHub.**

First the static shell, because it removes the problems that hurt customers today and can ship in the first week. Second the API and database, so the books have one home before anything depends on them. Third the Notify me form, which needs that database before it can store a request. The team never commits to main: every change gets a branch and a pull request, one other developer reviews it and asks for changes, the author pushes the fix to the same branch, and the reviewer merges, so nobody overwrites anyone else's work.

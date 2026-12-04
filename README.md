# GIMSUGA Ebonyi State chapter: website prototype

> **Retired 1 November 2026.** The demo is no longer published. Every address under
> https://gimsuga.github.io/prototypes/, old links included, now sends visitors to the chapter's live site
> (`redirect/`, published by `.github/workflows/pages.yml`). The demo's source below is kept so it can be
> rebuilt if the chapter ever looks at the paid version again: restore the Hugo build steps from the
> workflow's history.

A clickable prototype of the chapter website, shown to the chapter executive and members. It follows the
real site: visitors see Meetings, Our work, Officers, How to join and the businesses members chose to show
the public (each with its own page). Members sign in to see every member's business, keep their profile
(choosing who sees each detail) and list their own businesses. Admins also see Manage: personal registration
links, registrations to check, drafts waiting for a second officer, and taking a business down. Register
shows the page a new member reaches from their personal link; there is no public application form.

Not published. https://gimsuga.github.io/prototypes/ now redirects to the chapter's live site at
https://gimsuga.github.io/ (the chapter site went live 2026-12-04). This repository is archived.

## Rules for everything in this repository

This repository is public, and git history is permanent. Everything here must be safe to publish forever.

- **Made-up people only.** Every name, business and meeting is invented. No real member, officer or
  photograph of a real person, ever.
- **Nothing leaves the browser.** Signing in needs no password: "Sign in" offers a member account and an
  admin account. Anything typed is kept in the visitor's own browser storage.
- **Hidden from search engines** on every page (`noindex`); the build fails if a page is missing it.
- **No tracking, cookies or embeds.** No WhatsApp links; the build fails if one appears.
- **Nothing from the planning workspace comes in:** no research notes, questionnaire responses, contact
  details, secrets, `.env` files or machine paths.
- **Footer:** "© <year> GIMSUGA Ebonyi State chapter", year from the build.

## How it is built

- [Hugo](https://gohugo.io/) 0.166.0, built and published by GitHub Actions (`.github/workflows/pages.yml`).
  Nothing is built on a developer's machine.
- Chapter facts, people, businesses, meetings and navigation live in `data/`. Templates never repeat them. Public business pages are generated from `data/people.yaml` by a content adapter (`content/businesses/_content.gotmpl`).
- The "Get started" tour uses [Driver.js](https://driverjs.com/) 1.8.0 (MIT), vendored in
  `assets/vendor/driver/` with its licence and source record.
- Mobile first: a tab bar at the bottom on phones, a top menu from 900px.

Built with AI-assisted development (Claude Code).

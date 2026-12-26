# Igor Kulikov — Personal Portfolio

Static, responsive personal portfolio website built with
HTML, CSS and vanilla JavaScript.

## Current version

V9 — Warm Retro Design

Release date: 2026-12-23

## Production

https://igor-kulikov-2026.github.io/

Hosted on GitHub Pages.

## Languages

- English — default language at `/`
- Hebrew — `/he/`, with RTL support
- Floating language switcher

## V9 changes

- New retro-style color portrait.
- Enlarged and centered profile photo.
- Rounded-square profile photo frame.
- Color portrait thumbnail in the header.
- Warm cream, beige and muted lavender background gradient.
- Coordinated hero panel background and shadow.
- Dedicated `assets/css/design-v9.css` stylesheet.
- Existing content, navigation and responsive layout preserved.

## Run locally

From the project root:

    python3 -m http.server 8009 --bind 127.0.0.1

Open:

- English: http://127.0.0.1:8009/
- Hebrew: http://127.0.0.1:8009/he/

## Assets

- Profile photo: `assets/images/profile.jpg`
- Social preview: `assets/images/og-image.png`
- PDF resume: `assets/documents/CV_Igor_Kulikov.pdf`

## V9 acceptance tests

- EN Desktop — PASS
- HE Desktop (RTL) — PASS
- EN Mobile — PASS
- HE Mobile (RTL) — PASS
- Language switching — PASS
- Page sections and footer — PASS
- CV download and navigation — PASS

Total: 7/7 PASS.

## Repository

https://github.com/igor-kulikov-2026/igor-kulikov-2026.github.io

Production branch: `main`.

## Notes

- No build process or external framework is required.
- Both language versions share CSS, JavaScript and image assets.
- Keep contact details and resume up to date.
- Verify both language versions before publishing changes.

## Portfolio V11 — Professional Experience & CV Enhancement

- English and Hebrew portfolio content expanded with verified technical experience:
  Kafka and event-driven workflows, Kubernetes modernization, PostgreSQL high availability,
  CI/CD, enterprise integration, and high-level design.
- Clarifies leadership of significant feature and modernization workstreams and
  management of a six-person team (4 developers and 2 QA engineers).
- English proficiency: Full professional proficiency.
- Updated English and Hebrew PDF CVs and editable DOCX sources under
  `assets/documents/source/`.
- The legacy PDF URL `assets/documents/CV_Igor_Kulikov.pdf` remains an exact
  copy of the English CV.
- V9 visual design, language navigation and V10 CV download URLs are unchanged.

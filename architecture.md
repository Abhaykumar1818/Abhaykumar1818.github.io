# Architecture & design

## Product structure

- Static, dependency-free single-page portfolio served from the project root.
- `index.html` contains accessible semantic sections; `styles.css` owns responsive presentation; `script.js` handles mobile navigation, active-section state, and event filtering. E-Shram Connect remains the dominant case study, followed by compact water-dispenser, XAI research, and DBMS project cards.
- The user's supplied portrait is stored as `assets/profile.jpg` and shown in its original 3:4 proportions.
- No server or database is needed: there is no login, data collection, or app behavior requiring persistence.
- `/manus-routes.json` advertises the single `/` page route.

## Design direction: Electric Signal

- **Design movement:** Technical editorial, using an ink-dark foundation and an electric-blue accent with precise typographic contrast.
- **Core principles:** Project-first storytelling; clear ownership of individual versus team work; readable evidence over invented metrics; accessible, responsive layouts.
- **Color philosophy:** Near-black and graphite keep attention on the narrative. Electric blue signals links, focus, and the matching workflow; soft white and cool gray protect legibility.
- **Layout paradigm:** Offset two-column introduction, a full-width featured-project “case file,” then compact evidence-led bands for skills, education, and community work. On small screens, these become a single natural reading column.
- **Signature elements:** Thin blue route lines and numbered section markers; outlined data chips; blueprint-style flow panels that explain the worker/employer matching sequence; an original electric bolt motif around the portrait.
- **Interaction philosophy:** Navigation remains simple; a mobile menu and filter chips make content easier to scan without requiring a framework or obscuring information.
- **Animation:** Keep opacity/translate reveals restrained; use a brief, low-frequency double flash of blue-white SVG lightning at the portrait edge. Hide the bolt when `prefers-reduced-motion: reduce` is active; never flash rapidly or use motion to convey essential information.
- **Typography system:** System sans-serif for body copy with a bold condensed-style system stack for display headings; monospaced labels for section numbers, dates, and technical tags.
- **Brand essence:** An early-career computer science portfolio connecting an ML job-matching project to community involvement. Personality: thoughtful, practical, community-minded.
- **Brand voice:** Direct and reflective. Example: “A project built around better matches.” “Research, teamwork, and technology with people in view.”
- **Wordmark & logo:** Compact `AK / PORTFOLIO` typographic signature, with a small electric-blue index mark.
- **Signature brand color:** Electric blue `#3B82F6`.

## Implementation notes

Use plain HTML, CSS, and JavaScript with Python's standard-library static server on port 3000. Avoid external dependencies and remote asset requirements. The E-Shram live app link is user-supplied; side-project and research-paper details are grounded in the peer portfolio and the linked paper, with Abhay's stated roles kept distinct. Do not invent evaluation scores, hiring outcomes, or certificates.


## Certificate archive extension

- Preserve source files under `certificates/files/`; generate separate view-only preview artifacts under `certificates/previews/` and keep the machine-readable gallery index in `certificates/catalog.json`.
- Render PDF page 1 only for card thumbnails; the modal uses the original PDF, and each card links to the original download.
- Use local OCR for title/issuer/year suggestions and conservative deterministic image normalization/tone/sharpening for display copies. Never synthesize certificate content; keep originals byte-for-byte untouched.
- Search, category, and file-type filters plus the modal viewer run in the static client. Additional visitor-selected files are stored in browser IndexedDB only, not uploaded to the server. No new managed backend is required.

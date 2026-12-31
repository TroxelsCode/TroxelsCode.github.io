# Writing section

**Read this file before** touching `writing/`, the "---- writing ----" block in
`css/style.css`, or adding a new piece.

- `writing/index.html` is the list. Each piece is `writing/<slug>/index.html`, linked
  root-relative as `/writing/<slug>/`. Newest first.
- **There is no generator.** Pages are hand-maintained HTML with the same nav, footer and
  icon block as the rest of the site. A nav change now touches four files: `index.html`,
  `resume/index.html`, `writing/index.html` and every piece.
- **To add a piece**: copy an existing piece's directory; change the title, description,
  `og:*` tags, date and body; add an entry to `writing/index.html`. A piece's title and
  description therefore appear in both files - change them together.
- **The body text is the user's.** Do not reword, trim or correct it without asking.

## Approved exception to the employer/client rule

The user approved the text of `writing/ai-agents-across-it-systems/index.html` for
publication in full (2026-12-30), as an exception to the employer and client specifics rule
in `AGENTS.md`. It covers that page only. Do not strip details from it as a rule violation,
do not add to them, and do not treat it as precedent: any new piece needs its own approval.

# Dmitriy Sannikov — CV

Printable one-page CVs, using the original shared styling:

| Page | Source | Focus |
| --- | --- | --- |
| https://sannikovmatt.github.io/CV/ | `src/cv.html` | General full-stack |
| https://sannikovmatt.github.io/CV/frontend/ | `src/frontend/index.html` | Frontend |
| https://sannikovmatt.github.io/CV/ai/ | `src/ai/index.html` | Full-stack / AI applications |
| https://sannikovmatt.github.io/CV/web3/ | `src/web3/index.html` | Web3 |

The specialist pages remain unlisted. All four share core experience, dates and languages. The AI and Web3 versions add one relevant Neovate bullet, and Web3 includes additional confirmed blockchain technologies. The title, introduction and skill order also vary. Styling lives in `src/assets/cv.css`.

Run `npm run build` to generate `dist/`. Publish its files over the existing `gh-pages` tree, preserving `.nojekyll`, legacy routes and unrelated assets. A source push to `main` alone does not publish the site.

Use browser Print → Save as PDF. Check each variant stays on one A4 page after editing.

## Application tailoring

The job tracker's `jt cv` reads `src/ai`, `src/frontend` and `src/web3` directly. New applications can tailor the role line, profile and Skills; experience, dates and languages stay locked. Every application-specific version still requires its own preview and approval.

The reviewed bases were updated on 2026-12-10. Existing approved PDFs and historical application records are unchanged. Older rendered drafts are not previews of these new bases: rerender and review before adopting the new content. The tracker currently does not include base HTML/CSS in its editable-content hash.

Portfolio: https://sannikovmatt.github.io/

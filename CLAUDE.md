# CLAUDE.md — tma-orgchart

## Project Overview

This repository contains a **single-file static HTML organizational chart** for the
美容醫學案例審認、課程訓練暨診所認證委員會 (Committee for Cosmetic Medicine Case
Review, Training, and Clinic Certification), under the
中華民國醫師公會全國聯合會 (Republic of China National Federation of Medical Associations).

---

## Repository Structure

```
tma-orgchart/
└── index.html    # The entire project — 220 lines of HTML + embedded CSS
```

There are no build tools, package managers, frameworks, or configuration files. The
project is intentionally minimal: a single self-contained document.

---

## Technology Stack

| Concern      | Choice                                    |
|--------------|-------------------------------------------|
| Markup       | HTML5                                     |
| Styling      | CSS3 (embedded `<style>` block)           |
| Scripting    | None                                      |
| Fonts        | Noto Serif/Sans CJK TC, Microsoft JhengHei (system/CDN) |
| Build        | None — open `index.html` directly         |
| Dependencies | None — fully self-contained               |

---

## index.html Structure

The file is split into two logical sections:

### CSS (lines 5–118)
- CSS custom properties defined in `:root` for the color palette:
  - `--gold`, `--gold-light`, `--gold-pale` — gold accent family
  - `--ink`, `--ink-mid`, `--ink-light` — dark ink family
  - `--cream`, `--cream-dark` — background family
  - `--red-seal` — accent red
  - `--gray-line` — connector lines
- Traditional Chinese calligraphy-inspired aesthetic
- `.node-top` — styles the top-level committee node (dark ink gradient, gold text)
- `.node-card` + `.card-inner` — styles the four working group cards
- `.card-a` through `.card-d` — distinct color themes per working group:
  - `card-a`: Blue (`#1A3A5C`)
  - `card-b`: Teal (`#1A5F6B`)
  - `card-c`: Brown (`#4A3520`)
  - `card-d`: Red (`#8B1A1A`)
- `.connector-v`, `.h-bar` — tree connector lines

### HTML (lines 120–220)
Organizational hierarchy:

```
委員會 (Main Committee, ≥29 members)
  └── 承辦單位：全聯會秘書處 (Secretariat)
        ├── 工作小組一：審查小組     (Review Team)
        ├── 工作小組二：課程小組     (Training Team)
        ├── 工作小組三：認證標準小組 (Certification Standards)
        └── 工作小組四：認證執行小組 (Certification Execution)
```

---

## Development Conventions

### Editing

- **All changes happen in `index.html`** — there is no separate CSS file or JS file.
- CSS is in the `<style>` block (lines 5–118); HTML content starts at line 120.
- When adding new working groups or nodes, follow the existing `.node-card` + `.card-inner` pattern and assign a new `card-X` color class.
- When changing colors, update the CSS custom property in `:root` rather than hardcoding values throughout.

### Language

- All visible text content is in **Traditional Chinese (繁體中文)**.
- HTML `lang` attribute is set to `zh-TW`.
- Preserve `letter-spacing` and `line-height` values — they are critical for CJK readability.

### Layout

- The chart uses **CSS Grid** (`grid-template-columns: 1fr 1fr`) for the four working group cards.
- Vertical connectors use `.connector-v`; horizontal bars use `.h-bar`.
- Do not add JavaScript for layout — keep it CSS-only.

---

## Viewing the Project

```bash
# Open directly in a browser — no server needed
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

Or serve via any static file server:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## Git Workflow

- Default branch: `master` / `main`
- Feature branches follow the pattern: `claude/<description>-<session-id>`
- Commit messages should be descriptive and in English (repository convention from initial commit was "Add files via upload")

---

## No Tests / No Linting

This project has no test suite, linter, or formatter. There is nothing to run before committing. Manual visual inspection in a browser is the only verification step.

---

## Key Content Notes (for AI assistants)

- The committee name is marked **名稱未定** (name not yet finalized) in the UI — do not remove this annotation unless the name has been officially decided.
- The legal basis cited in the footer: 衛生福利部特管辦法第27條之一、第27條之三及115年2月12日說明會決議.
- Member count: **at least 29 members**, appointed by 全聯會理事長.
- Working group duties are enumerated lists (`<ul class="duty-list">`) — preserve the `◆` bullet marker (defined via CSS `::before`).

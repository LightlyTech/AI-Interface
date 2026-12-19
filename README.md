# AI Interface · Chat Is the Interface

A **single-file** AI chat tool. You ask a question, and instead of dumping a wall of text, the AI builds **a page you can actually look at**: headings, charts, tables, timelines and diagrams already laid out — rendered while it is still being written, and downloadable as a standalone web page when it's done.

Open `index.html` and you're in. No install, no build step, no backend.

---

## How it differs from ordinary AI chat

| Typical chat tool | AI Interface |
| --- | --- |
| Answers are prose; charts live in your head | Every answer is a laid-out page with real charts and structure |
| You read Markdown or raw code | You see the finished page; the source stays hidden |
| Copy-paste to keep anything | One-click download to a standalone HTML file |
| Nested scrollbars inside the page | No inner scrollbars — the whole page opens up |

---

## Features

### 1. Every answer is a page, built as it streams

Each reply is a complete HTML page. It doesn't wait until the last token to show something — **it renders as it arrives**. The palette and skeleton appear first, then headings, conclusions and charts settle into place, so you watch a page take shape.

- Missing closing tags are filled in automatically, so any mid-stream snapshot is a valid, openable document
- No white box or empty frame flashes before content exists — the page expands only once there is something to show
- While generating, the view stays pinned to the bottom; no manual scrolling

### 2. Pages are built to be looked at

The output spec requires at least two visual elements per page — donut, line chart, bar chart, timeline, flow diagram, KPI cards, tree structure — chosen to fit the content: share of a whole becomes a donut, trends become a line, sequences become a timeline, hierarchy becomes a tree. Even a purely textual answer comes back with structure.

### 3. Download the finished page

When a page finishes, a download icon appears at its bottom-right. One click saves that page as a standalone file — double-click to open it in any browser, send it to someone, or drop it on any static host.



## Output spec

Page generation follows the rules in `html-auto-output-v1.1-Skill.md`: complete structure, styles kept together, transparent background, linear top-to-bottom output, sample data used only where it genuinely helps and always labeled as such. To change *what kind of page the AI should draw*, edit that spec — the main file doesn't need to change.

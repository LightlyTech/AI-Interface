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

When a page finishes, a download icon appears at its bottom-right. One click saves that page as a standalone `.html` file — double-click to open it in any browser, send it to someone, or drop it on any static host.

### 4. Broad model coverage

23 built-in provider presets plus 3 API protocols, which together cover most compatible services:

- **International**: OpenAI, Anthropic Claude, Google Gemini, xAI Grok, Mistral, Groq, OpenRouter (hundreds of models behind one key)
- **China**: DeepSeek, Kimi (Moonshot), Qwen (Alibaba Cloud Bailian), Zhipu GLM, Volcano Ark (Doubao), Tencent Hunyuan, Baichuan, iFlytek Spark, StepFun, 01.AI, MiniMax, SiliconFlow
- **Local / private**: Ollama, LM Studio, Azure OpenAI, any custom endpoint

Each provider remembers **its own** endpoint, key and model, so switching back and forth never means retyping anything.

### 5. Bilingual interface

The globe icon in the top-right switches between English and Chinese. **English is the default.** Your choice is remembered across sessions. The interface language does not affect the content of the conversation.

### 6. Calm, light Fluent styling

A light Fluent look: translucent panels, a single restrained accent color, layered soft shadows, 4–8px radii. The sidebar holds your conversations; the main area holds nothing but the message stream and the input. No extra toolbars, badges or explanatory labels.

### 7. A demo that needs nothing

With no key configured at all, press **Demo** and watch the full loop — question, then a page assembling section by section. It's the fastest way to decide whether this fits how you think.

### 8. Local-first

Conversations, endpoint settings and language preference all live in your own browser. Nothing passes through an intermediary server; the page talks only to the endpoint you configured. There is no analytics, no tracking, no third-party script.

---

## Getting started

1. Open `index.html`
2. Click the settings icon in the top-right, pick a provider, paste your API key (stored only in this browser)
3. Ask something in the input box — for example, "Explain how inflation actually works, with charts"
4. When the page finishes, click the download icon at its bottom-right if you want to keep it

---

## Everyday controls

| Action | What it does |
| --- | --- |
| `Enter` | Send |
| `Shift + Enter` | New line |
| **Stop** while generating | Aborts the current generation; what has already arrived stays as a page |
| Globe icon (top-right) | Switch English / Chinese |
| **New chat** in the sidebar | Start a fresh conversation; older ones are saved automatically |
| Settings icon (top-right) | Configure provider, endpoint, key, model, temperature, how many past turns to carry |

---

## FAQ

**I get a CORS / Failed to fetch error.**
Some providers refuse to be called directly from a web page. Switch to a provider that allows it, or serve this folder over a local static server and open the page from `http://localhost` — opening the file directly gives the browser an origin of `null`, which many APIs reject.

**The model didn't return a page.**
That reply shows "the model did not return HTML as agreed" along with whatever it actually sent, so you can switch models or rephrase.

**Can a downloaded page be viewed offline?**
Yes — each download is a complete standalone file. If that particular page pulled in an external charting library, its charts may not render offline; pages favor inline SVG and pure CSS, so most of them are fully self-contained.

**How safe is my key?**
The key is written only to this browser's local storage and travels with that browser profile. A different machine, a different browser, or cleared site data means re-entering it. Sharing `index.html` with someone else does not carry your key along.

---

## Output spec

Page generation follows the rules in `html-auto-output-v1.1-Skill.md`: complete structure, styles kept together, transparent background, linear top-to-bottom output, sample data used only where it genuinely helps and always labeled as such. To change *what kind of page the AI should draw*, edit that spec — the main file doesn't need to change.

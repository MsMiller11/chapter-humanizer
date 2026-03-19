# Chapter Humanizer — Word Add-in

> A Microsoft Word task-pane add-in that rewrites AI-generated paragraphs to sound natural and human.

**[→ View Live Demo Page](https://yourusername.github.io/chapter-humanizer)**

---

## What It Does

Chapter Humanizer sits inside Word as a sidebar. Place your cursor in any paragraph, click **Humanize**, and it rewrites the text using the Claude API — removing the statistical fingerprints that make AI-generated writing feel synthetic.

Every rewrite shows a before/after humanizer score and explains exactly which patterns were removed. You accept or dismiss each suggestion without leaving your document.

---

## The Problem

AI-generated text has fingerprints. Certain words appear far too often — *leverage*, *pivotal*, *seamless*, *robust*, *furthermore*. Sentences get stitched together with em dashes. Importance gets inflated with phrases like "represents a paradigm shift" or "serves as a testament to."

Individually these patterns are minor. Together they make text feel synthetic — readable, but hollow. Editors, publishers, and AI detectors notice them.

Chapter Humanizer removes them systematically, one paragraph at a time, while keeping your meaning, length, and technical accuracy intact.

---

## Features

- **Humanize Paragraph at Cursor** — no selection needed, just place your cursor and click
- **Humanize Selection** — highlight any span of text to rewrite just that portion
- **Live before/after score** — humanizer score (7–94) calculated client-side for both versions
- **Flag explanations** — see exactly which banned words and AI phrases were detected
- **Accept or Dismiss** — every rewrite is a suggestion, never an automatic replacement
- **Sample text button** — insert a heavily AI-patterned paragraph to test the flow instantly

---

## Patterns Removed

| Category | Examples |
|---|---|
| Banned vocabulary | delve, leverage, robust, seamless, pivotal, tapestry, vibrant, foster, furthermore, moreover, groundbreaking, realm, navigate, landscape |
| Punctuation | Em dashes (—) replaced with commas or periods |
| Significance inflation | "represents a paradigm shift", "serves as a testament", "marks a pivotal moment" |
| Copula avoidance | "serves as / stands as / boasts" → "is / are / has" |
| Tacked-on phrases | "...underscoring its importance", "...highlighting the need for X" |
| Negative parallelism | "It's not just X; it's Y" rewritten as a single direct statement |
| Hedging and filler | "it is worth noting", "experts say", "in today's rapidly evolving world" |

---

## Requirements

- **Node.js** v18 or later
- **Microsoft Word** desktop (macOS or Windows) — not Word Online
- An **Anthropic API key** (`sk-ant-...`)

---

## Setup

### 1. Clone and install

```bash
git clone https://github.com/yourusername/chapter-humanizer.git
cd chapter-humanizer
npm install
```

### 2. Install local HTTPS certificates

Word requires HTTPS even for local add-ins. Run this once:

```bash
npm run install-certs
```

> macOS: you may be prompted for your system password.  
> Windows: accept the UAC prompt.

### 3. Start the server

```bash
npm start
```

You should see:

```
✓ Chapter Humanizer running at https://localhost:3000
```

### 4. Sideload the add-in into Word

**macOS and Windows:**

1. Open Word
2. Go to **Insert → Add-ins → My Add-ins → Upload My Add-in**
3. Browse to `manifest.xml` in this folder and click **Upload**

The **Chapter Humanizer** panel will appear in the right sidebar.

### 5. Add your API key

Enter your Anthropic API key in the panel and click **Save**. The key is stored only in the browser's `localStorage` for the Word add-in — it is never logged or persisted on disk.

---

## Stopping the Server

```bash
npm run stop
# or Ctrl+C in the terminal running npm start
```

---

## Project Structure

```
chapter-humanizer/
├── manifest.xml        # Office Add-in manifest (points to localhost:3000)
├── package.json
├── server.js           # Express HTTPS server + /api/humanize proxy endpoint
└── src/
    ├── taskpane.html   # Add-in UI
    ├── taskpane.js     # Office.js logic
    └── taskpane.css    # Styles
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Could not load dev certificates` | Run `npm run install-certs` first |
| Add-in shows a blank panel | Make sure `npm start` is running before opening Word |
| `NET::ERR_CERT_AUTHORITY_INVALID` in Word | Visit `https://localhost:3000` in your browser and accept the security warning |
| API key error | Make sure your key starts with `sk-ant-` and hasn't expired |

---

## Roadmap

- [ ] Multi-LLM backend — swap Claude for OpenAI, Gemini, or a local Ollama model
- [ ] Ollama support — run fully offline, no API key required
- [ ] Chrome extension — bring the rewrite flow to Google Docs, Notion, and any contenteditable field
- [ ] Windows testing — currently verified on macOS + Word 16.x
- [ ] Batch mode — rewrite an entire document section-by-section with bulk accept/dismiss
- [ ] Custom word list — add your own banned words on top of the defaults
- [ ] Score history — track average before/after scores across a session

---

## Credits

The humanization rules, pattern taxonomy, and core philosophy in this project are built on the work of **[Siqi Chen (@blader)](https://github.com/blader)** and his original [humanizer](https://github.com/blader/humanizer) Claude Code skill (9.8k ★, MIT licensed).

> *"LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases."*  
> — Siqi Chen

This project wraps those ideas into a Microsoft Word add-in with a live before/after scoring UI.

---

## License

MIT

# 🧠 Qwen2.5-Coder 3B — Browser Coding Assistant

A **fully client-side, privacy-first AI coding assistant** that runs the
**Qwen2.5-Coder 3B** model entirely in your browser using **WebGPU** —
no server, no API key, no data leaving your machine.

Built on top of [`@mlc-ai/web-llm`](https://github.com/mlc-ai/web-llm),
with persistent chat history, universal file parsing, and offline-capable
model caching.

> **Made by [Vanta-Forge](https://github.com/Vanta-Forge) — Archisman Sakhari, a Class 10 student.**
> This project is **open source** — you are free to use, modify, and
> distribute it in any way you want.
>
> 🌐 **Live demo (hosted on GitHub Pages):**
> **https://vanta-forge.github.io/localaicode/**

---

## ✨ Features

| Category | Highlights |
|---|---|
| **🤖 Local AI** | Runs Qwen2.5-Coder 3B (4-bit) via WebGPU — 100% on-device |
| **🔒 Private** | Zero network calls for inference; no telemetry, no API keys |
| **💬 Chat** | Streaming responses, per-session memory, code-friendly output |
| **📎 Universal Parser** | PDF, DOCX/DOC, XLSX/XLS/ODS, HTML, images (OCR), and all common text/code formats |
| **🕵️ Invisible Attachments** | Parsed file text is injected into the outbound prompt — never shown in the input box |
| **🗂️ History** | Auto-saved sessions in **IndexedDB**, with JSON export/import |
| **📦 Offline Model Cache** | Weights cached in **IndexedDB** via WebLLM — instant on subsequent loads |
| **📱 Responsive UI** | Dark theme, mobile-friendly layout |

---

## 🌐 Live Demo

The site is hosted on **GitHub Pages** and can be viewed directly:

> **🔗 https://vanta-forge.github.io/localaicode/**

GitHub Pages serves over HTTPS automatically, which is required for WebGPU.

---

## 🚀 Quick Start

Because **WebGPU requires a secure context**, you cannot open the file
directly via `file://`. Serve it through `localhost` or HTTPS.

### Option 1 — Local static server

```bash
# Any one of these works:
npx serve .
python3 -m http.server 8000
php -S localhost:8000
```

Then open **http://localhost:8000** in a WebGPU-capable browser.

### Option 2 — Deploy to a static host

Upload the single `index.html` to:

- **GitHub Pages**
- **Netlify**
- **Vercel**
- **Cloudflare Pages**

All of these serve over HTTPS out of the box — required for WebGPU.

---

## ✅ Requirements

| Requirement | Details |
|---|---|
| **Browser** | Chrome 113+ or Edge 113+ (desktop recommended) |
| **API** | WebGPU enabled (on by default in modern Chrome/Edge) |
| **RAM** | 8 GB minimum · 16 GB comfortable |
| **GPU VRAM** | ~2–2.5 GB free for the 4-bit 3B model |
| **Disk** | ~1.7 GB for the cached model weights |
| **Network** | Only for the first model download |

> ⚠️ **Mobile note:** WebGPU on phones is less mature. Speeds are
> significantly lower than on a laptop, and some Android devices may fail
> to initialize the model entirely.

---

## 🧭 How to Use

### 1. Chat normally
Type a coding question and press **Enter** (or **Send**).
Responses stream token-by-token.

### 2. Attach a file
Click **📎 Attach file** and pick any supported document.

- The file is parsed **locally** — it never leaves your browser.
- A small **chip** appears above the input: `📄 filename.txt ✕`
- The extracted text is **not** shown in the input box and **not**
  displayed in the chat — it is silently injected into the next message.

### 3. Ask about the file
Type a prompt (or leave it empty) and hit **Send**.

**What the model receives:**

```text
File: notes.pdf
Content: <full parsed text>

Prompt: Summarize the key points
```

**What appears on screen:** only `Summarize the key points`.

If you send **with an empty prompt**, the model still receives the
file block, and the chat bubble shows a placeholder `(file only, no prompt)`.

### 4. Manage history
Open the **History** tab to:

- **⬇ Download History (JSON)** — exports all sessions
- **📁 Import JSON File** — merge sessions from a file
- **Paste JSON** — merge sessions from raw text
- **Open / Delete** any individual session

History is persisted in **IndexedDB** (`qwen-coder-db` → `sessions`)
and survives reloads, browser restarts, and offline use.

---

## 📂 Supported File Types

| Type | Extensions | Parser |
|---|---|---|
| **PDF** | `.pdf` | PDF.js |
| **Word** | `.docx`, `.doc` | Mammoth.js |
| **Spreadsheets** | `.xlsx`, `.xls`, `.ods` | SheetJS |
| **HTML** | `.html`, `.htm` | DOMParser (tags stripped) |
| **Images** | `.png`, `.jpg`, `.jpeg`, `.gif`, `.bmp`, `.webp`, `.tiff` | Tesseract.js OCR (lazy-loaded) |
| **Text / Code** | `.txt`, `.md`, `.csv`, `.json`, `.xml`, `.yaml`, `.js`, `.ts`, `.py`, `.java`, `.c`, `.cpp`, `.go`, `.rs`, `.sql`, `.css`, `.sh`, and many more | UTF-8 decode |
| **Filenames without extension** | `Dockerfile`, `Makefile`, `README` | UTF-8 decode |
| **Unknown binary** | any other extension | Text-decode heuristic (extracts if >85% printable) |

---

## 🗄️ Storage Architecture

Everything is stored **locally in your browser**.

| Data | Storage | Approx. size |
|---|---|---|
| Chat sessions (titles, messages, timestamps) | **IndexedDB** → `qwen-coder-db` → `sessions` | KB – MB |
| Model weights (WebLLM) | **IndexedDB** (managed by WebLLM, via `useIndexedDBCache: true`) | ~1.7 GB |
| OCR language data (first image parse only) | Browser HTTP cache | ~15 MB |

> 🧹 **Clearing site data** wipes both your chat history *and* the cached
> model. The next load will re-download the model.

> 💡 **Model weights live in IndexedDB, not Cache API.** You can verify
> this in DevTools → *Application* → **IndexedDB**. The **Cache Storage**
> section will not contain the model entries.

---

## 🧩 How the Invisible Attachment Works

The attachment pipeline has three stages:

1. **Parse** — on upload, the file is parsed into plain text and stored in
   memory as `{ name, text, charCount }`.
2. **Display** — only a small chip shows the **filename** and character
   count. The content is never rendered in the input or chat bubbles.
3. **Send** — `buildOutboundPrompt()` wraps the content into the message:

```text
File: <name>
Content: <parsed text>

Prompt: <user prompt>
```

This outbound string is what goes to the model — the visible chat bubble
only ever shows the user's typed prompt (or `(file only, no prompt)`).

The **history** stores only the visible text, keeping the JSON export
compact and preventing stale file content from being re-injected into
future turns.

---

## 🛠️ Tech Stack

| Layer | Library |
|---|---|
| **Inference** | [`@mlc-ai/web-llm`](https://github.com/mlc-ai/web-llm) |
| **Model** | `Qwen2.5-Coder-3B-Instruct-q4f16_1-MLC` |
| **PDF parsing** | [PDF.js](https://mozilla.github.io/pdf.js/) |
| **DOCX parsing** | [Mammoth.js](https://github.com/mwilliamson/mammoth.js) |
| **Spreadsheets** | [SheetJS](https://sheetjs.com/) |
| **OCR** | [Tesseract.js](https://tesseract.projectnaptha.com/) (lazy-loaded) |
| **Storage** | IndexedDB (sessions + model weights) |
| **UI** | Vanilla HTML / CSS / JavaScript (no build step) |

---

## 📁 Project Structure

```text
.
├── index.html     # Everything: UI, logic, parsers, storage
└── README.md      # This file
```

A single-file deployment — drop `index.html` anywhere static.

---

## 🧪 Troubleshooting

| Symptom | Fix |
|---|---|
| **"Failed to load model"** | Use Chrome/Edge 113+ and serve via `localhost` or HTTPS. Check `chrome://gpu` for WebGPU support. |
| **Model loads slowly on every visit** | The ~1.7 GB download is cached in IndexedDB. If it re-downloads each time, your browser may be clearing site data — check storage settings. |
| **OCR is slow on first image** | Tesseract downloads ~15 MB of English language data on first use. Subsequent OCR is fast. |
| **`.doc` files fail** | Legacy `.doc` is not fully supported; convert to `.docx` for best results. |
| **Chat history disappeared** | Browser storage was cleared, or you're in a private/incognito window. Use the JSON export/import to back up. |
| **Blank page on mobile** | WebGPU support is limited on phones. Desktop is recommended. |

---

## 🎯 Performance Notes

Typical token generation speed for **Qwen2.5-Coder 3B (4-bit)**:

| Device | Expected throughput |
|---|---|
| Laptop with dedicated GPU | ~40–60+ tokens/s |
| Laptop with integrated GPU | ~15–30 tokens/s |
| Desktop (WebGPU) | ~40–80 tokens/s |
| iPhone 15 Pro | ~30–50 tokens/s |
| Mid-range Android | ~5–15 tokens/s (if WebGPU works at all) |

---

## 🔐 Privacy

- **No server** — inference runs in your browser.
- **No API keys** — nothing to leak.
- **No telemetry** — no analytics, no tracking.
- **No uploads** — files are parsed locally and never transmitted.
- The only network requests are the **one-time** downloads of the model
  weights and CDN libraries.

---

## 📜 License & Usage

This project is **open source** and provided as-is. You are free to use,
modify, distribute, and build upon it **in any way you want** — personal,
educational, or commercial. No permission is needed.

Third-party libraries retain their respective licenses
(WebLLM, PDF.js, Mammoth.js, SheetJS, Tesseract.js).

---

## 👤 Author

**Archisman Sakhari** — Class 10 student
**Organization:** [Vanta-Forge](https://github.com/Vanta-Forge)

---

## 🙏 Acknowledgements

- [MLC AI](https://mlc.ai/) for **WebLLM** and the prebuilt model weights
- [Qwen team](https://qwenlm.github.io/) for **Qwen2.5-Coder**
- The open-source parsers that make universal file support possible

---

**Made with ❤️ for local-first, private AI — by Vanta-Forge.**
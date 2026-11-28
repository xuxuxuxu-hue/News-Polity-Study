# Wenti · News, Textbook, Questions

> **The next exam question is hidden in the news.**

[简体中文](README.md) · English

Wenti is a study app that connects **what is happening in the news** to **Chinese textbook concepts, source annotations, and exam-style answers**. It is not a generic news reader, and it is not a quiz bank. It answers two questions:

1. Where does this news map to in the textbook?
2. How can this material become an exam question and an answer?

The project runs locally with Python and includes a responsive web app, PWA support, an Android WebView shell, and an iOS SwiftUI / WKWebView project.

<p>
  <img src="docs/assets/home.png" width="250" alt="Wenti home">
  <img src="docs/assets/quiz.png" width="250" alt="Wenti quiz">
  <img src="docs/assets/notes.png" width="250" alt="Wenti notes">
</p>

<p>
  <img src="docs/assets/desktop.png" width="760" alt="Wenti desktop layout">
</p>

## Features

- **Daily news feed** — the last 7 days of Chinese and international news, with refresh, archive and search.
- **Bilingual sources** — China News Service and UN News Chinese; UN News, NPR and CGTN in English.
- **Textbook mapping** — PEP (人教版) grades 1–12, 25 textbook indexes and 79 core points.
- **International courses** — sample concept banks for A-Level (8), AP (8) and IB (9), matched to English news.
- **Source annotations** — annotate names and phrases in the article, then open the textbook location, passage summary, explanation and answer frame.
- **Textbook passages** — short “key point” summaries for locating and reciting concepts. They are not full textbook text.
- **Study notes** — long-press an annotation to save only the textbook passage and its location. Notes stay in the browser and are never uploaded.
- **Quiz** — choose all points or one unit, take 5 / 10 auto-generated material multiple-choice questions, then review the score, wrong answers, textbook locations and explanations.
- **Party history** — 1840–2021, five periods and 49 events with key figures and exam-ready significance.
- **Responsive layout** — phone single column, tablet wider type, desktop two-column news / three-column video; no fixed 9:16 canvas.

## Quick start

Requirements: **Python 3.10+** and internet access on first run (to install `lxml` and fetch news).

### Windows

1. Install [Python 3.10+](https://www.python.org/downloads/) and enable **Add Python to PATH**.
2. Double-click **`start-windows.bat`**.
3. The script creates `.venv`, installs dependencies, starts the server and opens `http://127.0.0.1:4173/`.

### macOS

1. Install Python 3.10+ from [python.org](https://www.python.org/downloads/macos/) or Homebrew.
2. Make the launcher executable once:

   ```bash
   chmod +x start-mac.command
   ```

3. Double-click **`start-mac.command`**. If macOS blocks it, right-click → Open.

### Linux

```bash
chmod +x start-linux.sh
./start-linux.sh
```

### Manual start (all platforms)

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python run.py
```

The server listens on `127.0.0.1:4173` by default. If the port is busy, it automatically tries the next free port.

## Access from a phone

Run:

```bash
python run.py --lan
```

The log prints `http://<your-computer-ip>:4173/`. Connect the phone and computer to the same Wi-Fi, then open that address.

On Windows, allow Python on **Private networks** when the firewall prompt appears.

## Commands

```bash
python run.py --check          # check Python, lxml and static files
python run.py --port 8080      # use a specific port
python run.py --no-browser     # do not open a browser
python run.py --lan            # listen on 0.0.0.0 for a phone on the LAN
python tests/smoke_test.py     # start the server and check /api/health + homepage
```

## Mobile

### Android

- Source: `android/` — a Java WebView shell.
- Emulator default: `http://10.0.2.2:4173/`.
- Physical device: run `python run.py --lan` and set the computer's LAN URL in the app.
- The APK is a prototype build; it is not an offline app and is not ready for an app store.
- See [Android guide](android/README.md) and [mobile notes](docs/MOBILE.en.md).

### iOS

- Source: `ios/Wenti.xcodeproj` — SwiftUI + WKWebView.
- Requires macOS + Xcode and a signing team.
- Simulator default: `http://127.0.0.1:4173/`.
- Physical device: run the server with `--lan` and enter the computer's LAN URL.
- No signed `.ipa` is included. A PWA “Add to Home Screen” option works without a Mac.
- See [iOS guide](ios/README.md) and [mobile notes](docs/MOBILE.en.md).

## Project structure

```text
.
├── run.py                     # cross-platform launcher
├── start-windows.bat
├── start-mac.command
├── start-linux.sh
├── requirements.txt
├── web/                       # front end + Python server
│   ├── server.py
│   ├── index.html
│   ├── app.css
│   ├── app.js
│   ├── curriculum.js
│   ├── party-history.js
│   └── icons/
├── docs/
│   ├── PROJECT.md / .pdf / .docx
│   ├── DEPLOY.md
│   ├── ARCHITECTURE.md
│   ├── MOBILE.en.md
│   └── assets/
├── ios/                       # Xcode project
├── android/                   # WebView source
└── tests/smoke_test.py
```

## Technology

- **Front end:** plain HTML / CSS / JavaScript, no build step and no Node runtime.
- **Back end:** Python `ThreadingHTTPServer` + `lxml` for RSS and article parsing.
- **Media:** images and videos are proxied through `/api/image` and `/api/media`; video supports byte ranges for seeking.
- **Matching:** deterministic rules and keyword matching, not an LLM.
- **Storage:** grade, course, language, cached feed and notes are stored in `localStorage`. There is no account system.

## Known limits

- Textbook passages are **key-point summaries**, not full textbook text. Textbook indexes and lesson numbers should be checked against the edition used by the school.
- A-Level / AP / IB content is a sample concept bank, not a complete official syllabus, past-paper bank or mark scheme.
- Automatic annotations and quiz questions are rule-generated study aids; they are not official exam questions and do not replace a teacher.
- News, images and videos remain the property of their original publishers. Source links are kept.
- The current prototype has no account system, cloud sync, or offline news pack.
- iOS builds must be signed on macOS with Xcode; this repository does not include an `.ipa`.

## Documentation

- [Full project introduction (Chinese)](docs/PROJECT.md) · [PDF](docs/PROJECT.pdf) · [Word](docs/PROJECT.docx)
- [Deployment](docs/DEPLOY.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Mobile guide (English)](docs/MOBILE.en.md)
- [Android guide](android/README.md)
- [iOS guide](ios/README.md)

## License

Source code is released under the MIT License. News articles, images and videos belong to their original publishers. The project introduction and screenshots under `docs/` are for project documentation.

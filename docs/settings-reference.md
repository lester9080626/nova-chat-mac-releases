# Settings Reference (macOS)

Click the Nova Chat icon in your Mac's menu bar and choose **Settings…** (or right-click the chat window if your menu bar icon is hidden).

- **Top Mode Banner:** Always shows your current App Mode, a **Tutorial** button to replay that mode's guided spotlight tour, and a **Switch Mode…** button.
- **Bottom Bar:** Shows your version (`Nova Chat 2.0.1 is up to date.` or `Version X.Y.Z is available.`), an **Update** button, **Cancel** (reverts unsaved live previews), and **Save**.
- **Adaptive Sidebar:** Nova hides Settings tabs that aren't used by your current App Mode so things stay tidy. Switch to **❖ All Features** to view all **16** macOS Settings pages at once.

---

## All 16 macOS Settings Pages Explained

| # | Page | Shown In | What You Can Customize |
|---|---|---|---|
| 1 | **AI model** | All modes | Choose **On this Mac** (local Gemma 4 model, install/pick `.gguf`/change download URL/delete model) or **Online API** (`OpenAI`, `Anthropic (Claude)`, `Google Gemini`, `OpenRouter`, `Groq`, or `Other` + Base URL, API key, and editable auto-fetched **Model** dropdown). |
| 2 | **Appearance** | All modes | **Text size** (`9–24 pt`, default `13 pt`), **Font** (System default or any Mac font), **Bold / Italic / Underline** (Underline applies to replies), separate opacity sliders for **Window** (`40%`), **Chat bubble** (`60%`), and **Input box** (`60%`), **Animated tray icon** (in supported modes), **Hide tray icon** (requires a Show/Hide shortcut), and **Reset to defaults**. *Live previewed.* |
| 3 | **Layout** | All modes | **Window position** (`Top`, `Center`, `Bottom`), **Window position mode** (`Fixed` or `Dynamic`), **Reply bubble width** (`50–100%`, default `70%`), **Reply bubble alignment** (`Left`, `Center`, `Right`), **Reply bubble position mode** (`Fixed` or `Dynamic`), and **Reset to defaults**. *(Locked to Fixed in Conversation mode.)* |
| 4 | **Input** | Speech-enabled modes | Choose **Typing**, **Speech**, or **Speech only**. Configure **Listen to** (`Sound playing on this Mac` [macOS 14.2+] or `A microphone`), **Device**, **Language spoken** (`Detect automatically` + 11 languages), **Speech model** (`Small`, `Medium`, `Large` [macOS default]), **Responsiveness** (`Immediate`, `Balanced`, `Patient`), **Custom words** (up to 300 chars), **Live captions** + **Translate captions to**, and **Meeting Notes → Save full transcript**. |
| 5 | **Voice** | Read Aloud modes | Turn **Read replies aloud** `On`/`Off`, pick **System voice** (installed macOS `/usr/bin/say` voices) or **Kokoro AI (Local Neural)** (optional ~135 MB on-demand download with 53 offline voices across 9 languages, language filter, Cancel/Resume/Delete), click **▶ Test voice** for a live preview, and slide **Speed** from **`-2` (Very slow)** to **`+2` (Very fast)** (default `0` Normal). |
| 6 | **Vision** | Vision-enabled modes | Choose **Mode** (`Off`, `Live (On-Ask)`, `Live Watch`), **Capture area** (`Full screen`, `Active window only`, or `Selected region`), **Capture method** (`Quiet capture (Recommended)` to keep *"Nova Chat is capturing your screen"* out of the menu bar vs. `Fast direct capture`), **Snap & Explain** (`Instant capture (Recommended)` vs. `Drag to snip region first` — solves or explains what is on screen in one press, plus a customizable **Default prompt** up to 300 chars that adapts automatically to your active App Mode when left blank), **Only attach screen when prompt asks about it** (with `/see` override), **Attach before & after frames**, **Include 1:1 zoomed crop around mouse cursor**, **Supplement screenshots with local OS text recognition (OCR)** (Apple Vision), **Image detail** (`512–1600 px`, default `1024 px`), **Online API image detail** (`Auto`/`Low`/`High`), **Live Watch** cooldown, **Custom focus** goal, **Pause during fullscreen video or apps**, Online API min cooldown & hourly cap, **Privacy guard** (excluded apps & title keywords with Reset), local vision projector (`mmproj`) status + **Choose mmproj file...** / **Reset to auto**, and an **Open Screen Recording Settings** button if permission isn't granted yet. *(When Chain Models are configured, On-Ask, `/see`, attachments, pinned/snipped frames, and Snap & Explain follow your **Chain flow** mode: every stage receives screenshots in **Message + previous reply**, or only the first upstream model in **Previous reply only**.)* |
| 7 | **Shortcut** | All modes *(sections filtered per mode)* | Customize every global shortcut (`⌥ Option`, `⌃ Control`, `⇧↑`/`⇧↓`, `⌘ Command`, `⌃⌥V`, `⌃⌥E` Snap & Explain, `⌃⌥F`, `⌃⌥Q` + Quick Ask default preset, `⌃⌥S`, and Flow Radar's Brain Dump shortcut, away minutes, energy check-in hours, and Golden Window alerts), plus **Use the defaults**. Every active shortcut must be unique. |
| 8 | **Instructions** | All modes | Edit custom **Instructions** specifically for your **current App Mode** (each mode keeps its own instructions!). Toggle **Base AI model — Read uploaded files** or click **Use the default instructions**. |
| 9 | **Files** | File-enabled modes | Add or remove reference files (PDF, Word, PowerPoint, Excel, OpenDocument, HTML, Markdown, CSV, JSON, text), adjust **Source budget** (`12,000–48,000 chars`, default `12,000`), and control **Model file access** per model (Base + chained models). |
| 10 | **Chain** | All modes | Dedicated macOS page for **Model Chaining** (up to 6 extra models before the Base model): choose **Chain flow** (`Message + previous reply` — every model sees your message and screenshots, or `Previous reply only` — only the first model sees your message and screenshots), then **Add model…**, **Edit…**, or **Remove** (`On this Mac` or `Online API`, optional instructions, and per-model **Read uploaded files**). |
| 11 | **Activity** | Activity-enabled modes | Toggle **Track my activity** (asks for consent first), view the local `activity` path, toggle **Capture window titles** (notes Screen Recording requirement), toggle **Let the AI use my activity when I ask about it** (Smart Intent), slide **Polling interval** (`1–60 s`) and **Keep records for** (`1–365 d`), view Screen Recording status (+ **Open Screen Recording settings** button), and **Delete all activity data…**. |
| 12 | **Focus** | Focus-enabled modes | Toggle **Enable Focus Buddy** *(managed ON in Focus & Habits & Boss Arena)*, **Session length** (`5–90 min`, default `25 min`), **Nudge delay** (`1–30 min`, default `3 min`), **Nudge style** (`Gentle`, `Snarky`, `Drill Sergeant`), **Distraction apps** list, **Post an AI recap**, plus **Morning Brief** `On`/`Off` and 24-hour **Brief time** (default `08:00`). |
| 13 | **Play** | Play-enabled modes | Toggle individual Play & Mastery features across **Game Layer**, **Productivity & Flow**, **Skill Builders**, and **Fun & Companion** (including opt-in **Commitment Contracts** and **Nova Cameos** with daily cap `1–5`). Mode-locked tools display `(Managed by <Mode>)`. |
| 14 | **System** | All modes | Toggle **Run at startup** (`On` by default for fresh installs). Shows live macOS Login Items status and an **Open Login Items settings** button if macOS requests approval (or a friendly note if Nova isn't in `/Applications` yet). |
| 15 | **Other** | All modes | **App Mode** card (**Switch Mode…** + `Remember my choice`). **Product Tour** hub (`X of 11 mode tours completed`, first-visit toggle, **Tutorial**, **Reset all mode tours**). **Speech processing** (`GPU` Apple Metal vs. `CPU`). **Show achievements** toggle. |
| 16 | **About** | All modes | Displays version (`v2.0.1`), **Owned by VLT** badge, feature highlights, platform/runtime details, open-source credits (including `llama.cpp`, `Whisper`, `Kokoro-82M`, `sherpa-onnx`, and `eSpeak NG`), plus one-click **Copy system info** and **Open data folder** (reveals `~/Library/Application Support/NovaChat` in Finder!). |

---

## Updating Nova Chat on macOS

Every time you open **Settings**, Nova automatically checks the public macOS releases repository:
- If you're current, the bottom bar says **`Nova Chat 2.0.1 is up to date.`**
- When a new version is out, click **Update**:
  1. Nova prefers the native `NovaChat-<version>-arm64.pkg` installer (falling back to `-arm64.dmg` if needed) and launches macOS Installer directly for you.
  2. Follow the guided installer steps—it gracefully closes your running copy and updates `Nova Chat.app` while keeping your chats, settings, and downloaded models completely untouched.
  3. Open the updated Nova Chat from Applications (approve Gatekeeper once if prompted—see **[Troubleshooting](troubleshooting-and-faq.md)** if shortcuts need a quick permission refresh after updating).

---

*Previous: **[Shortcuts & Commands](shortcuts-and-commands.md)** &nbsp;|&nbsp; Next: **[Privacy & Data →](privacy-and-data.md)***

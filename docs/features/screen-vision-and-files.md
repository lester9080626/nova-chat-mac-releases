# Live Screen Vision & Reference Files (macOS)

Give Nova Chat real-world context by letting it **see what's on your Mac screen** or **read your own PDFs, Office documents, and notes**—privately on your Mac by default.

---

## 1. Live Screen Vision

Available in **Conversation**, **Study & Screen**, **The Sparring Ring**, **Brain Arcade**, **Flow Radar**, and **All Features**.

> **One-time macOS Permission:** Live Screen Vision requires **Screen Recording** permission (`System Settings → Privacy & Security → Screen Recording`). If it isn't enabled yet, open **Settings → Vision** and click **Open Screen Recording Settings**.

### How to Turn Screen Vision On or Off
1. Click the **👁 Eye button** next to the message box (or beside the microphone while listening).
2. Press **`⌃⌥V`** (`Control + Option + V`) from any app.
3. Click the Nova menu bar icon → **See Screen ▸** to choose your mode, capture area, or quick actions:
   - **Mode:** **Off**, **Live (See on Ask & Speech)** *(On-Ask)*, or **Live Watch (Proactive Commentary)** (watches for meaningful screen changes and offers helpful commentary automatically, respecting your cooldown and rate limits).
   - **Capture area:** **Capture Full Screen**, **Capture Active Window Only**, or **Capture Selected Region**.
   - **Quick actions:** **Snap & Explain** (`⌃⌥E`), **Snip Screen Region...**, and **Pin Current Screen** *(flips to **Unpin Screen** when active)*.

*(First-time local download: With Nova's local Gemma 4 model, turning on Vision automatically downloads the matching ~945 MB `mmproj` file once to `~/Library/Application Support/NovaChat/models`.)*

### Snap & Explain (One-Press Solve-First Screen Action)

Need an instant answer or solution to a visible question, math/coding problem, exercise, error message, chart, or slide without switching Spaces or typing a prompt?

1. Press **`⌃⌥E`** (`Control + Option + E`) from any app—or click the Nova menu bar icon and choose **See Screen ▸ Snap & Explain**.
2. Nova treats the attached screenshot itself as the primary prompt:
   - **Solve-first intelligence:** Nova directly solves or answers any visible question, math/coding problem, exercise, or error (including in **Conversation** mode with concise talking points), and clearly identifies/explains what is shown when there is nothing to solve—while obeying all of your active **Settings → Instructions**.
   - **Direct answers on normal prompts too:** When you type or speak your own question with Screen Vision active (outside Snap & Explain), screenshots and local Apple Vision OCR are placed ahead of your question so Nova answers your exact prompt directly using the screen as context rather than defaulting to narrating the screen.
   - **Works even when See Screen is Off:** Snap & Explain never alters your saved See Screen mode (`Off`, `On-Ask`, or `Live Watch`).
   - **Preserves your draft:** Any unfinished text already in Nova's input box stays untouched.
   - **Respects Click-Through focus:** When **Click-Through** is turned on, Snap & Explain reveals the chat window—and returns from region snipping—without stealing keyboard focus from the app you're working in.
   - **Instant capture vs. Drag to snip:** Open **Settings → Vision → Snap & Explain** to pick **Instant capture (Recommended)** (uses your configured **Capture area** and **Capture method**—including **Quiet capture**—to solve or explain what is on screen in one press) or **Drag to snip region first** (opens the region-snip overlay and sends as soon as you release the mouse).
   - **Mode-aware & custom Default prompt:** Leave **Default prompt** blank in **Settings → Vision** to automatically tailor the solve-first prompt to your active App Mode (for example, step-by-step problem solving in **Study & Screen**, solve + concise talking points in **Conversation**, pushback & talking points in **The Sparring Ring**, solve + quick recall check in **Brain Arcade**, or resolving blockers + next step in **Flow Radar**)—or enter your own prompt (up to 300 characters).
   - **Shortcut, permissions & privacy checks:** Customize or clear the shortcut in **Settings → Shortcut** (with automatic conflict checks). Snap & Explain uses macOS **Screen Recording** permission and automatically honors **Privacy Guard**, **Hide from Screen Sharing**, and the one-time Online API cloud notice (including when an online **Chain Model** receives screenshots). *(If your local base model handles vision and you haven't loaded vision yet in this session, turn on **See Screen** once so the local `mmproj` vision projector downloads and loads—unless an online or external vision Chain Model is handling images first.)*

### Region Snipping, Pinned Screens, Image Paste & `/see`

- **Snip Screen Region (`See Screen ▸ Snip Screen Region...`):** Opens a translucent crosshair overlay over your active display (excluded from screen sharing). Drag a rectangle over any chart, formula, code block, or slide—press **`Esc`** or **right-click** to cancel. Nova immediately attaches the snipped region to your next message and remembers the rectangle for **Selected region** mode.
- **Pin Current Screen (`See Screen ▸ Pin Current Screen`):** Captures your current view once and pins it as a **`📌 Screen pinned ×`** chip above the message box so you can switch windows or Spaces and keep asking follow-up questions about that pinned frame until you click **`×`** or **Unpin Screen**.
- **Paste or Drag-and-Drop Images (Up to 3):** Press **`⌘V`** to paste a screenshot from your clipboard—or drag and drop `.png`, `.jpg`, `.jpeg`, `.webp`, or `.bmp` files straight onto the message box. A removable **`🖼 N image(s) attached ×`** chip appears above the input box. *(Pressing `Return` with images attached and an empty prompt automatically asks Nova to describe and help with the attached image(s).)*
- **Force Screen Attachment (`/see`):** Start any message with **`/see`** (e.g., `/see check this layout`)—or send **`/see`** alone—to always include a live screen capture even when *"Only attach screen when prompt asks about it"* is checked.
- **Chain Model Vision Routing & Automatic Fallback:** When **Chain Models** are configured in **Settings → Chain**, screenshots and images from **Live (On-Ask)**, `/see`, pasted/dropped images, pinned screens, region snips, and **Snap & Explain** follow your **Chain flow** setting:
  - In **Message + previous reply** *(default)*, every chain stage and your base model receive your message, the prior reply, and any attached screenshots.
  - In **Previous reply only**, only the **first (furthest upstream) chain model** receives your message and screenshots, passing its visual findings down to downstream models and your base model without duplicating image uploads.
  - If a stage doesn't support images, Nova automatically retries it as text-only (and falls back to the base model when needed, without false warnings if an earlier chain model already inspected the screen). *(**Live Watch** stays fast on your base model, and setups without chain models send all screenshots directly to your base model.)*
- **Online API Notice & Text-Only Fallback:** The first time you send a screenshot or image to any Online API stage receiving screenshots (your base model and/or online Chain Models), Nova displays a one-time notice listing those services. If no receiving model supports images, Nova retries automatically using text only and notes it at the top of the reply.

### Customizing Vision in **Settings → Vision**

| Setting | Default | What It Does |
|---|---|---|
| **Capture area** | `Full screen` | Choose **Full screen**, **Active window only — sharper text and more private**, or **Selected region — capture only the area you snip**. |
| **Capture method** | `Quiet capture (Recommended)` | Choose **Quiet capture (Recommended)** (uses macOS's built-in screenshot tool so the menu bar does **not** display *"Nova Chat is capturing your screen"*) or **Fast direct capture** (captures directly in memory via CoreGraphics for lower CPU and faster frame grabs, while macOS shows *"Nova Chat is capturing your screen"* in the menu bar). |
| **Snap & Explain behavior** | `Instant capture (Recommended)` | Choose **Instant capture (Recommended)** to capture your configured capture area and solve or explain what is on screen in one press, or **Drag to snip region first** to draw a box around the exact area you want before sending automatically on release. |
| **Snap & Explain default prompt** | *(Blank — adapts per mode)* | Optional custom prompt (up to 300 characters) sent whenever you trigger **Snap & Explain**. Leave blank to automatically adapt to your active App Mode. |
| **Only attach screen when prompt asks about it** | **ON** | Smart filter! Skips attaching screenshots on unrelated chats so replies stay fast, and attaches automatically when your prompt refers to what's on screen (including multilingual visual cues) or starts with **`/see`**. |
| **Attach before & after frames** | **ON** | Captures both before and after views if your screen changes mid-sentence while typing or speaking. |
| **Include 1:1 zoomed crop around mouse cursor** | **OFF** | Adds a magnified 1:1 crop right around your pointer—great for tiny numbers, formulas, or code! |
| **Supplement screenshots with local OS text recognition (OCR)** | **OFF** | Opt-in local OCR powered by Apple's built-in **Vision framework** (`VNRecognizeTextRequest`). Extracts tiny code, numbers, and error text directly on your Mac without uploading extra data. |
| **Image detail (max edge)** | `1024 px` *(512–1600 px)* | Higher pixels read smaller text; lower pixels reply faster. |
| **Online API image detail** | `Auto` | *(Shown for Online APIs)* Choose **Auto**, **Low — faster & cheaper**, or **High — sharper text** to balance token cost and text clarity. |
| **Live Watch cooldown** | `6 s` *(3–30 s)* | Minimum seconds between proactive messages in **Live Watch** mode. |
| **Custom focus (optional)** | *(Blank, up to 300 chars)* | Tell **Live Watch** what to watch for (e.g., *"Only alert me when a compiler error or new quiz question appears"*). |
| **Pause Live Watch during fullscreen video or apps** | **ON** | Automatically pauses proactive commentary while watching fullscreen videos or using fullscreen apps. |
| **Online API min cooldown & hourly cap** | `20 s` *(5–120 s)* / `30/hr` *(5–120/hr)* | *(Shown for Online APIs)* Protects against runaway API costs during proactive **Live Watch** monitoring. |
| **Privacy guard** | **ON** | Automatically pauses screen capture whenever a sensitive app or private window is active. Customize comma-separated **Excluded apps** (pre-filled with password managers & macOS credential apps like `1Password`, `Bitwarden`, `KeePass`, `KeePassXC`, `LastPass`, `Dashlane`, `ProtonPass`, `NordPass`, `RoboForm`, `Enpass`, `Keychain Access`, `Passwords`, `AuthSessionAgent`) and **Excluded title keywords** (`InPrivate`, `Incognito`, `Private Browsing`, `Private Window`, `.env`, `Password`, `Passkey`, `2FA`, `Authenticator`), with **Reset** buttons. |
| **Local vision projector (`mmproj`)** | Auto-resolved | Automatically matches the built-in Gemma 4 projector or a compatible local projector for custom GGUF models (preventing crashes from mismatched projectors). Click **Choose mmproj file...** to pick a specific `.gguf` projector manually, or **Reset to auto**. |

### Privacy Guarantee
- Captured frames and local Apple Vision OCR text are discarded immediately after the reply—they are never saved to chat history.
- Nova Chat's own floating windows (including the region-snip overlay) are excluded from capture automatically, and **Privacy Guard** pauses capture for password managers and private windows.

---

## 2. Reference Files & Sources

Available in **Everyday Chat**, **Conversation**, **Study & Screen**, **The Sparring Ring**, **Brain Arcade**, **Flow Radar**, **Companion Lounge**, and **All Features**.

### Supported File Formats

| Category | Supported Extensions |
|---|---|
| **Documents & Slides** | `.pdf` *(selectable text)*, `.docx` *(Word)*, `.pptx` *(PowerPoint — slide-ordered)*, `.xlsx` *(Excel — sheet-ordered)*, `.odt`, `.odp`, `.ods` *(OpenDocument)* |
| **Web Pages** | `.html`, `.htm` *(visible text extracted cleanly)* |
| **Plain & Structured Text** | `.txt`, `.md`, `.csv`, `.json`, `.yaml`, `.yml`, `.xml`, `.properties`, `.log`, and other plain-text files |

*(Not supported: scanned image-only PDFs without selectable text, and legacy binary `.doc`/`.ppt`/`.xls` files—re-save those as `.docx`/`.pptx`/`.xlsx`.)*

### Step-by-Step: Adding & Managing Files
1. Open **Settings → Files** → click **Add files...** and pick files from Finder.
2. Nova checks each file immediately and shows its character count/status.
3. **Live updates:** Any edits you save to those files on your Mac are automatically re-read before your very next message!
4. **Source budget (`12,000` – `48,000` chars, default `12,000`):** When your combined files exceed the budget, Nova's **Source Librarian** automatically splits them into passages and pulls only the **most relevant passages** for your current question (also unlocking the **Source Scholar** achievement!).
5. **Model file access:** Toggle **Read uploaded files** individually for your **Base AI model** and each **Chained model** in **Settings → Files** (or **Settings → Chain**).
6. Click **Save**.

---

*Previous: **[Speech, Captions & Read Aloud](speech-and-audio.md)** &nbsp;|&nbsp; Next: **[All 11 App Modes Overview →](../modes/README.md)***

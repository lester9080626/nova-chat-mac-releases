# Getting Started on macOS

This guide takes you from downloading the native macOS installer (`.pkg`) to having your first conversation on your Mac—usually in under 5 minutes.

---

## 1. System Requirements

| Requirement | Details |
|---|---|
| **Mac Hardware** | **Apple Silicon Mac** (M1, M2, M3, M4 or newer — `arm64`). Apple Silicon automatically accelerates both the local AI and Whisper speech recognition with **Apple Metal**. |
| **macOS Version** | **macOS 14.0 Sonoma or newer** (including **macOS 15 Sequoia**). <br>*(Important: Listening to **Sound playing on this Mac**—for calls, videos, or Meeting Notes—requires **macOS 14.2 or later**. Microphone listening works on any macOS 14.0+.)* |
| **Disk Space** | **~5 GB** for the default local AI model (plus **~575 MB** for the default Large Whisper model, or ~190 MB for Small, **~945 MB** if you turn on local Screen Vision, and **~135 MB** if you install optional Kokoro AI neural voices). With an **Online API**, Nova Chat needs less than 200 MB. |
| **Internet** | Needed only for downloading Nova Chat, first-time local model downloads, updates, or if you choose an Online API. Once set up locally, Nova Chat works **100% offline**. |

---

## 2. Download & Install Nova Chat

1. Download **`NovaChat-2.0.0-arm64.pkg`** (or the latest release) from the [Nova Chat for macOS Releases page](https://github.com/lester9080626/nova-chat-mac-releases/releases/latest).
2. Open the `.pkg` installer to walk through the 5-step setup:
   - **Welcome:** Overview of Nova Chat and what the installer sets up.
   - **License:** Plain-language End-User License Agreement & Privacy Summary (**Agree** to continue).
   - **Install Scope:** Choose **Install for me only** (`~/Applications/Nova Chat.app`, no password needed) or **Install for all users of this computer** (`/Applications/Nova Chat.app`, prompts for admin password).
   - **Optional Add-Ons (Customize):** All optional AI and voice add-ons are **unchecked by default** so the installer stays fast. Check any add-ons you want queued for first launch:
     - **Local AI Engine (`llama.cpp`)** (~35 MB)
     - **Default Local AI Model (`Gemma 4 E4B`)** (~5 GB; automatically selects Local AI Engine)
     - **Kokoro-82M Neural Voice Pack** (~135 MB)
     - **Whisper Speech-to-Text Model (`Large + Silero VAD`)** (~575 MB)
     - **Launch Nova Chat when I sign in** (checked by default on fresh installs; upgrades preserve your existing choice)
   - **Install & Summary:** Installs `Nova Chat.app` (and gracefully closes any running copy when upgrading while keeping your chats, settings, and models safe).
3. Open **Nova Chat** from your **Applications** folder (or Spotlight).
   - **No Dock icon:** Look at the top-right **menu bar** of your Mac (near the clock and Wi-Fi icon) for the Nova Chat icon.

### First-Time macOS Gatekeeper Message (Unsigned Open-Source Build)
Because independent builds aren't notarized by Apple yet, macOS may block opening an unsigned `.pkg` on double-click:
1. **Right-click (or Control-click)** the downloaded `.pkg` file in Finder and choose **Open** → **Open** (or double-click it once, click **Done**, then open **System Settings → Privacy & Security → Open Anyway**).
2. Confirm with your Mac password or Touch ID to launch the macOS Installer.

*(Using a legacy `.dmg` release? Double-click the `.dmg`, drag **Nova Chat** onto **Applications**, and allow it in **System Settings → Privacy & Security → Open Anyway**, or run `xattr -dr com.apple.quarantine "/Applications/Nova Chat.app"` only on official downloads from `lester9080626/nova-chat-mac-releases`.)*

---

## 3. Launch Experience: Splash Screen & Mode Picker

### A. Constellation Card Splash Screen
A floating dark cosmic card appears centered on your display with swirling stars assembling the Nova icon and a progress ring (`0% → 100%`) as Nova loads settings and syncs Login Items.
- **In a hurry?** Click anywhere on the card or press **`Esc`** to skip immediately.
- Respects macOS **Reduce Motion** and **Increase Contrast** Accessibility settings, and honors **Hide from Screen Sharing** from frame one.

### B. Choose a Mode (Mode Picker)
On a fresh install, **Nova Chat — Choose a Mode** lets you pick the workspace that fits what you're doing right now (for example, **✦ Everyday Chat** to start simple, or **◉ Conversation** for a live call).
- Click any mode card and click **Launch** (or double-click the card).
- **Take tour after launching:** Checked on your first visit to a mode for a quick 4–5 step spotlight tour.
- **Remember my choice (don't ask at startup):** Check this to skip the Mode Picker on future launches. (You can always switch modes later from the menu bar!)

---

## 4. First-Launch Add-Ons & AI Setup

- **Minimal install (all optional add-ons unchecked):** Nova Chat opens **directly into the chat window** without interrupting you with a 5 GB download prompt. You can connect an online AI provider or install Local AI, Kokoro voices, or Whisper speech anytime in **Settings**.
- **Optional add-ons selected during install:** Nova Chat opens a compact download window on first launch to fetch only the add-ons you checked (`llama.cpp`, Gemma 4 E4B, Kokoro-82M, or Whisper + Silero VAD) with full pause/resume support.

If you later open **Settings → AI model** (or trigger Local AI setup manually), the **Welcome to Nova Chat** window offers three easy choices:

### Option 1: Install the Private On-Device AI *(Default & Recommended for Offline Privacy)*
Nova Chat installs two items automatically:
1. **`llama.cpp` (local AI engine):** Installed via Homebrew (`brew install llama.cpp`) if you have Homebrew, or downloaded automatically from GitHub (~30 MB) to `~/Library/Application Support/NovaChat/llama.cpp`.
2. **The local AI model (`Gemma 4 E4B`, ~5 GB):** Downloaded from Hugging Face to `~/Library/Application Support/NovaChat/models`.

Click **Install**. If your Wi-Fi drops, click **Resume** later—progress is saved! Once both show a checkmark (**✔**), Nova loads the model automatically.

### Option 2: Use an Online AI Service *(Skip the 5 GB Download)*
1. Click **Use an online API...**.
2. Settings opens to **AI model** with **Online API** selected.
3. Choose your **Service** (`OpenAI`, `Anthropic (Claude)`, `Google Gemini`, `OpenRouter`, `Groq`, or `Other`), paste your **API key**, pick a **Model** (Nova even fetches the available model list automatically!), and click **Save**.

### Option 3: Already Have a `.gguf` File?
Click **I have the model...** and pick your `.gguf` file on disk.

---

## 5. Understanding macOS Permissions (Quick Guide)

macOS protects your privacy by asking permission the first time an app uses shortcuts, audio, or screen capture. Nova Chat only asks for permissions when you actually use a feature that needs them:

| Permission (**System Settings → Privacy & Security**) | Needed For |
|---|---|
| **Input Monitoring** | Global shortcuts (`⌃ Control`, `⌥ Option`, `⌘ Command`, etc.) and Dynamic click-dodging while you are in other apps. *Starts working automatically as soon as you toggle it on—no restart needed!* |
| **Accessibility** | **Quick Ask (`⌃⌥Q`)** (reads highlighted text in other apps safely) and letting global shortcut combos avoid passing keys through to the active app. |
| **Screen Recording** | **Live Screen Vision (`⌃⌥V`)**, **Snap & Explain (`⌃⌥E`)**, and capturing **window titles** in Activity Tracking. *(App names work without it.)* |
| **Microphone** | Listening to your own voice (Microphone Speech, Brain Dump voice capture, Sparring Ring). |
| **System Audio Recording Only** *(macOS 14.2+)* | Listening to **Sound playing on this Mac** (Conversation mode, Mac Audio speech, and Record Meeting). |

> **Run at Startup (Login Items):** Fresh installs default **Run at startup** to **On** in **Settings → System**. If macOS asks for Login Items approval, click **Open Login Items settings** right inside **Settings → System** to approve Nova Chat.

---

## 6. Your First 5 Minutes on Mac

1. **Send a message:** Type in the box at the bottom and press **`Return`** to send (**`Shift + Return`** for a new line; **`Esc`** stops a reply mid-stream).
2. **Explore the Menu Bar icon:** Click the Nova icon in the top-right menu bar to switch modes, open past chats, toggle audio/vision, or open **Settings…**.
3. **Hide & slide back (`⌃ Control`):** Tap **`⌃ Control`** by itself in any app to glide Nova smoothly off the screen edge—tap **`⌃ Control`** again (or click the edge tab) to slide it back! *(Remember: pressing `⌘Q` quits Nova completely; tap `⌃ Control` to hide it instead.)*
4. **Click right through Nova (`⌥ Option`):** Tap **`⌥ Option`** by itself so your clicks pass straight through Nova to Safari, Notes, or Slack behind it. Tap **`⌥ Option`** again to interact with Nova.
5. **Check the Screen-Share Safety Dot:** Look at the bottom-right pill under the message box—a **🟢 green dot (`Hidden from screen sharing`)** confirms Zoom, Teams, Meet, and screenshots cannot see Nova!

---

*Previous: **[Documentation Hub](README.md)** &nbsp;|&nbsp; Next: **[Everyday Basics →](everyday-basics.md)***

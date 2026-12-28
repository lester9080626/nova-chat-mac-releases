# AI Models & Model Chaining (macOS)

Nova Chat lets you choose **how** your AI thinks—private and offline right on your Mac (accelerated by Apple Metal), connected to a cloud service like OpenAI or Claude, plugged into Ollama / LM Studio, or even **chaining up to 7 AI models together** through the dedicated **Settings → Chain** tab.

---

## 1. Option A: Private Local AI (**On this Mac**)

By default, Nova Chat runs **`Gemma 4 E4B`** through **`llama.cpp`** locally on your Apple Silicon Mac (`-ngl 99` offloads all layers to Apple Metal for smooth, responsive generation).

### Managing Your Local Model
Open **Settings → AI model** and select **On this Mac — private, works offline**:
- **Install:** Installs `llama.cpp` (via Homebrew if installed, or GitHub fallback) and downloads Gemma 4 E4B (~5 GB) to `~/Library/Application Support/NovaChat/models`.
- **Switch to a different GGUF model:** Paste any Hugging Face GGUF download URL into **Model download URL** and click **Install**.
- **Use a model file...:** Pick any `.gguf` file you already have on your Mac.
- **Delete model:** Stops `llama-server` and deletes the `.gguf` file to free up disk space.

### Using Ollama or LM Studio on Mac
Already running **Ollama** (`http://127.0.0.1:11434/v1`) or **LM Studio** (`http://127.0.0.1:1234/v1`)?
1. Start your local server and load your model.
2. Open **Settings → AI model** → select **Online API → Other (enter the URL)**, paste the local URL (`http://127.0.0.1:11434/v1` or `1234`), leave the API key blank (or enter `local`), pick/type your model name, and click **Save**.

---

## 2. Option B: Online AI Services (**Online API**)

1. Open **Settings → AI model**.
2. Select **Online API — OpenAI-compatible service, needs an API key**.
3. Pick your **Service** from the dropdown—the **Base URL** fills in automatically:

| Service | Automatic Base URL | Example Model IDs |
|---|---|---|
| **OpenAI** | `https://api.openai.com/v1` | `gpt-4o`, `gpt-4o-mini` |
| **Anthropic (Claude)** | `https://api.anthropic.com/v1` | `claude-sonnet-4-20250514`, `claude-3-5-haiku-latest` |
| **Google Gemini** | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-2.5-flash`, `gemini-2.5-pro` |
| **OpenRouter** | `https://openrouter.ai/api/v1` | `openai/gpt-4o-mini`, `anthropic/claude-sonnet-4` |
| **Groq** | `https://api.groq.com/openai/v1` | `llama-3.3-70b-versatile` |
| **Other (enter the URL)** | *(type your custom endpoint)* | *(your server's model ID)* |

4. Paste your **API key** (saved with strict `0600` user-only permissions—no macOS Keychain nagging!).
5. Choose your **Model** from the editable dropdown—Nova automatically fetches available models from `/models` and shows the count!
6. Click **Save**.

> **Note on Vision with Online APIs:** If you enable **Live Screen Vision**, choose a vision-capable model (such as GPT-4o, Claude Sonnet, or Gemini Flash/Pro).

---

## 3. Model Chaining (**Settings → Chain**)

Available in **all 11 App Modes**, macOS gives Model Chaining its own clean sidebar page: **Settings → Chain**. Add **up to 6 extra models** (7 total with your Base model) so every message flows through a custom pipeline before your Base model replies.

```mermaid
flowchart LR
    U["Your Message"] --> MLast["Last Added Model<br/>(e.g., Translator)"]
    MLast --> MPrev["Previous Added Model<br/>(e.g., Fact-Checker)"]
    MPrev --> Base["Base Model<br/>(AI model page)"]
    Base --> Out["Final Reply Shown<br/>& Saved in Chat"]
```

### How the Chain Runs
- Your message goes to the **last model added first**.
- Each model hands its output to the model added before it.
- The **first model added** passes its reply to your **Base model**, which writes the final reply displayed and saved in your chat.

### Choosing a **Chain flow**
- **Message + previous reply — every model sees your message and screenshots** *(Recommended)*: Every chain model and your Base model receive your original message, the previous model's reply, and any attached screenshots (including **Snap & Explain**), with smart handoff guidance when multiple stages inspect the same screen.
- **Previous reply only — only the first model sees your message and screenshots**: Only the first (furthest upstream) model in the pipeline sees your original message and screenshots; downstream chain models and your Base model work strictly from the previous reply.

### Step-by-Step: Adding a Chained Model
1. Open **Settings → Chain**.
2. Click **Add model…**.
3. Pick **On this Mac** (Nova's `llama-server` at `http://127.0.0.1:8080/v1`, Ollama, or LM Studio) or **Online API**.
4. Enter **Base URL**, optional **API key**, **Model**, and **Instructions for this model** (for example: *"Translate into crisp English"* or *"Find logic flaws in 3 bullets"*).
5. Check or uncheck **Read uploaded files** depending on whether this step should see your reference documents.
6. Click **Done**, then **Save** at the bottom of Settings. Use **Edit…** or **Remove** anytime.

### How Screen Vision Works With Model Chaining
When you have one or more chained models configured in **Settings → Chain**, screenshots and images from **Live (On-Ask)**, `/see`, pasted/dropped images, pinned screens, region snips, and **Snap & Explain** follow your **Chain flow** setting consistently:
- **`Message + previous reply`:** Every chain model and your Base model receive your message, the prior model's reply, and any attached screenshots, with updated handoff guidance when multiple stages inspect the same screen.
- **`Previous reply only`:** Only the **first (furthest upstream) chain model** (the last model you added) receives your message and screenshots, passing its visual findings down to downstream models and your Base model without duplicating image uploads.
- **Mixed online/local chains & clean fallbacks:** Online API cloud warnings and local `mmproj` vision checks cover every stage that actually receives screenshots—so mixed online+local chains aren't blocked when only non-vision stages lack a local projector. If a stage doesn't support images, Nova retries it cleanly as text-only (falling back to the Base model when needed, without false warnings if an earlier chain model already inspected the screen). *(If you remove chain models while **See Screen** is on, Nova reloads local vision automatically.)*
- **Live Watch stays fast:** Proactive **Live Watch** checks always go directly to your Base model, and setups without chain models send all screenshots directly to your Base model as before.

> **Keep in mind:** Each chained model adds the time of one extra reply before your Base model starts streaming. Activity commands (`/analyze`) bypass the chain and go directly to the Base model.

---

*Next: **[Speech, Captions & Read Aloud →](speech-and-audio.md)***

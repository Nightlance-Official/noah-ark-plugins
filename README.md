<p align="center">
  <b>English</b> | <a href="README_TH.md">ภาษาไทย</a>
</p>

# Noah Ark Official Plugins

**Official standalone `.zip` add-on plugins for [Noah Ark AI Chat](https://github.com/Nightlance-Official/noah-ark-ai-chat) on Windows — 100% free, offline-friendly local storage, isolated subprocess execution, and zero background RAM usage when closed.**

- **Download Free Plugins (`.zip`):** [Latest Plugin Releases](https://github.com/Nightlance-Official/noah-ark-plugins/releases/latest)
- **Host Application (Required, Free Forever):** [Noah Ark AI Chat](https://github.com/Nightlance-Official/noah-ark-ai-chat)
- **Official Website & Plugin Hub:** [nightlance.pages.dev/#plugins](https://nightlance.pages.dev/#plugins)
- **Official Page & Support:** [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial)

---

## Standalone Free Plugins (Download Here)

Download the `.zip` packages directly from the [Releases page](https://github.com/Nightlance-Official/noah-ark-plugins/releases/latest) (**do not extract the `.zip` manually**—select it directly inside Noah Ark AI Chat):

### 1. Ark Daily Toolkit (15 Tools)
A local personal productivity & utility suite stored strictly offline in SQLite on your PC:
- **Tasks, Appointments & Timed Reminders:** Create, update, complete, filter, and search to-do items and scheduled reminders (`HH:MM` alerts integrate directly with Noah Ark AI Chat's **Live Banner & Timed Reminders** without running any background service when the app is closed).
- **Personal Income & Expense Ledger:** Record daily income and expenses by category, update or review transactions, and calculate monthly or custom date-range totals and balance summaries.
- **Smart QR Code Generator (Inline Chat Preview):** Generate crisp `.png` QR codes rendered directly inside your chat room—supporting **Thai PromptPay** (phone number or 13-digit ID with optional exact amount), **Wi-Fi auto-connect** (`WPA`/`WEP`/open), **vCard digital business cards**, and standard URLs or plain text.

### 2. Ark YouTube Transcript (3 Tools)
Extract and search spoken content from public YouTube videos without downloading large video files:
- **Inspect Available Captions:** List available manual and auto-generated subtitle languages (such as Thai and English) for any YouTube URL or video ID.
- **Fetch Timestamped Transcript:** Retrieve clean, timestamped transcript segments ready for AI summarization, translation, or study notes.
- **Keyword Timestamp Search:** Locate exact `MM:SS` / `HH:MM:SS` moments where specific topics or keywords are spoken inside long videos, lectures, or podcasts.

---

## Companion Desktop App Bridges (Bundled with Sister Apps)

If you use Nightlance companion desktop applications, their AI Chat bridge plugins are **already bundled inside each app's `{app}\plugin\` installation folder** (simply select that `.zip` inside **Noah Ark AI Chat -> Settings -> Plugins -> Install Plugin (`.zip`)** — no separate download required):

- **[Ark Image Gen](https://github.com/Nightlance-Official/ark-image-gen) Bridge (6 Tools):** Check local Vulkan/model readiness, generate or refine images locally for free, run `2x`/`4x` ESRGAN upscaling, perform ONNX face swaps with inline chat previews, plus an opt-in Cloud generation tool (disabled by default with confirmation gates).
- **[Nightlance Downloader Pro](https://github.com/Nightlance-Official/nightlance-downloader) Bridge (5 Tools):** Search videos, inspect available stream formats/resolutions, check queue status, download single video/audio files, or batch-queue up to 15 URLs in one chat command.

---

## Security & Architecture

Every official plugin follows the Noah Ark isolated plugin architecture:
- **Opt-In Per Room:** Installing a plugin never activates it globally—you choose which plugins are enabled in each chat room.
- **Tamper & Path Protection:** Verified on install and execution with **Zip-Slip path traversal guards** and **SHA-256 file integrity checks**.
- **Isolated Subprocess Execution:** Plugins execute only when invoked as short-lived, isolated subprocesses communicating via structured JSON—zero persistent background RAM overhead.
- **Safe Local Data Persistence:** Personal records (such as Ark Daily Toolkit tasks and ledgers) live separately inside `%LOCALAPPDATA%`, so updating or reinstalling a `.zip` plugin never wipes your saved data.

---

## How to Install & Update Plugins

1. Make sure you have [Noah Ark AI Chat](https://github.com/Nightlance-Official/noah-ark-ai-chat/releases/latest) installed on Windows 10 / 11 (64-bit).
2. Download the desired `.zip` plugin file from [Releases](https://github.com/Nightlance-Official/noah-ark-plugins/releases/latest) (**keep it as a `.zip` file**).
3. Open **Noah Ark AI Chat** -> **Settings** -> **Plugins** -> click **Install Plugin (`.zip`)** and select the downloaded `.zip` file.
4. Open any chat room, enable the plugin in the **Tools / Plugins** panel, and ask naturally in **English** or **Thai**.
5. **Updating a plugin:** Download the newer `.zip` and install it over the existing one via **Settings -> Plugins**. All saved local database records are preserved automatically.

---

## License & Contact

All standalone plugins in this repository (`Ark Daily Toolkit` and `Ark YouTube Transcript`) are distributed as **100% freeware** for personal and commercial use alongside Noah Ark AI Chat.

- **Official Website:** https://nightlance.pages.dev
- **Official Facebook Page:** https://www.facebook.com/NightlanceOfficial
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/Nightlance-Official/noah-ark-plugins/issues)

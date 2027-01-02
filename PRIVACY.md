# Privacy Policy — Sadhin (স্বাধীন)

**Effective Date:** December 28, 2026  
**Developer / Publisher:** MD. RAFIZUL HASAN  
**Contact:** https://github.com/rafizulhasan/sadhin-releases/issues

## 1. Core Typing Engine & Word Converter (100% Local & Offline)
**Sadhin** is a desktop Bangla typing utility. All keyboard typing modes — **English**, **Bangla Unicode**, **Phonetic Bangla (Avro-compatible)**, and **Classic Bangla (ANSI)** — along with offline dictionaries, spelling suggestions, ANSI ↔ Unicode text conversion, **Word document (`.docx` / `.doc`) conversion**, and settings operate **100% locally on your device**.

- Sadhin **never logs, records, stores, or transmits your keystrokes** or converted Word documents to any developer server or third party.
- Legacy `.doc` conversion (when explicitly initiated by the user) invokes the locally installed Microsoft Word or LibreOffice with macros and external link updates disabled; zero document data leaves your PC.
- Your configuration (`config.json`) is saved locally in your Windows user profile (`%LOCALAPPDATA%\Sadhin\`) or Linux XDG config directory (`~/.config/sadhin/`).

## 2. Optional Internet-Connected & Local Helper Features (Disabled by Default)
Sadhin includes strictly **opt-in** features that are **OFF by default**:

1. **Optional Real-Time Bangla → English Translation (`Ctrl + Alt + T`):**
   - When enabled and triggered by you, only the specific text you explicitly type or dictate for translation is sent directly from your PC to the translation backend you chose (**Google Translate / MyMemory** or **Google Gemini API** using your own API key).
   - If you provide a personal Gemini API key, it is encrypted at rest using **Windows DPAPI** (tied to your Windows user account) inside `%LOCALAPPDATA%\Sadhin\translate_gemini.key` and is sent strictly over HTTPS only to Google's official Gemini API endpoint.
2. **Optional Bangla Voice Typing (`Ctrl + Alt + M` — Chrome WebSpeech or Offline AI TinyASR):**
   - **Chrome WebSpeech (Online, Default Engine):** When enabled by you, Sadhin opens a local-only helper page on `127.0.0.1` in your browser using the browser's built-in Web Speech API. Audio is processed by your browser's speech recognition service according to your browser's privacy policy. Sadhin does not record or store audio files.
   - **Offline Bangla AI (TinyASR, Optional On-Demand):** When you select **Offline AI (TinyASR)** and click **Download Model** in Settings, Sadhin downloads two open-source Apache-2.0 model data files (`bn.tzf` ~34.2 MiB and `silero_vad.onnx` ~2 MiB) over HTTPS exclusively from allowlisted HuggingFace hosts (`huggingface.co` / `*.hf.co`) into `%LOCALAPPDATA%\Sadhin\models\tinyasr\`. Once downloaded, microphone audio is captured locally via Windows `winmm.dll` (`16 kHz` PCM mono) strictly while you actively dictate (`Ctrl + Alt + M`), processed **100% on-device**, and immediately discarded in RAM — zero audio is saved to disk or sent over the internet. Models automatically unload from RAM after idle timeout (default 180s) and can be deleted anytime in one click from Settings.
   - If you also opt in to **Gemini AI Bangla Polish**, the dictated Bangla text is sent directly to Google's Gemini API using your own API key to add punctuation and standard spelling.
3. **Optional Smart Form Field Auto-Switch & Browser Extension (`v1.9.4+` — Local Only):**
   - **Step 1 (Windows UI Automation):** When enabled, inspects only the focused input element's metadata (`IsPassword`, `Name`, `AutomationId`, `HelpText`, editability) locally to switch between Bangla and English. It **never** reads typed content or sends data over the network.
   - **Step 2 (Optional Browser Extension v1.1.0 + Localhost Bridge on `127.0.0.1:47896`):** Protected by a 256-bit local pairing token (`X-Sadhin-Token`) and extension-only `Origin` checks. The extension stores field pins solely in your browser's local storage (`chrome.storage.local`) and **never** reads `input.value`, page contents you type, or keystrokes. No data leaves your PC.

## 3. Data Collection, Ads & Analytics
- Sadhin contains **no ads**, **no telemetry**, **no analytics SDKs**, and **no user tracking**.
- The developer does **not** operate any backend server that collects personal data.

## 4. Children's Privacy
Sadhin does not knowingly collect personal information from anyone, including children under 13.

## 5. Related Legal Documents
- **End-User License Agreement (EULA):** https://github.com/rafizulhasan/sadhin-releases/blob/main/EULA.md
- **Third-Party Open-Source Licenses:** https://github.com/rafizulhasan/sadhin-releases/blob/main/THIRD_PARTY_NOTICES.md

## 6. Changes to This Policy
Any updates to this Privacy Policy will be published on this page with an updated effective date.

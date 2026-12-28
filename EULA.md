# End-User License Agreement (EULA) — Sadhin (স্বাধীন)

**Effective Date:** December 28, 2026  
**Software:** Sadhin (স্বাধীন) — Windows & Linux Bangla Typing Engine and Desktop Studio  
**Developer / Publisher:** MD. RAFIZUL HASAN (`RAFIZ`)  
**Official Distribution:** https://github.com/rafizulhasan/sadhin-releases & Microsoft Store

By downloading, installing, or using **Sadhin (স্বাধীন)** ("the Software"), you agree to the terms of this End-User License Agreement ("Agreement"). If you do not agree to these terms, do not install or use the Software.

---

## 1. Grant of License
Subject to your compliance with this Agreement, the Developer grants you a free, revocable, non-exclusive, non-transferable license to download, install, and use the Software for both **personal and commercial** purposes on compatible Windows and Linux devices.

You may **not**:
- Rebrand, repackage, or sell the Software as your own commercial product without prior written permission from the Developer;
- Misrepresent the origin of the Software or remove copyright, trademark, or open-source attribution notices;
- Use the Software in any unlawful manner.

*(Note: Certain open-source components bundled inside the Software remain governed by their respective open-source licenses as described in Section 5 and `THIRD_PARTY_NOTICES.md`.)*

---

## 2. Privacy & Offline Operation
All core typing modes (**English**, **Bangla Unicode**, **Phonetic Bangla**, and **Classic Bangla ANSI**), offline dictionaries, spelling suggestions, ANSI ↔ Unicode text conversion, and Word document (`.docx` / `.doc`) conversion run **100% locally on your device**.

- The Software **does not log, collect, or transmit your keystrokes or documents** to the Developer.
- Full details on data handling and optional features are provided in our [Privacy Policy](https://github.com/rafizulhasan/sadhin-releases/blob/main/PRIVACY.md).

---

## 3. Optional Third-Party & AI Services
The Software includes strictly optional, **disabled-by-default** features that connect to third-party services only when explicitly enabled and triggered by you:
- **Real-Time Translation (`Ctrl + Alt + T`):** Uses Google Translate, MyMemory, or the Google Gemini API (using your own API key).
- **Voice Typing Helper (`Ctrl + Alt + M`):** Uses your local web browser's built-in Web Speech API and, if enabled, the Google Gemini API for Bangla punctuation/spelling polish.
- **Smart Form Field Auto-Switch & Optional Browser Extension (`127.0.0.1:47896`):** Operates strictly locally on your device using field metadata or user-pinned rules only; never reads typed text (`input.value`) or sends data to the Developer.

Your use of any third-party service is governed by that provider's own terms of service and privacy policy. You are solely responsible for securing and managing your own API keys, quotas, and any fees charged by third-party API providers.

---

## 4. Document Conversion & Warranty Disclaimer ("AS-IS")
THE SOFTWARE IS PROVIDED **"AS IS"** AND **"AS AVAILABLE"**, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, OR NON-INFRINGEMENT.

- **Document Backups:** Although the Word (`.docx` / `.doc`) converter creates new output files without overwriting originals, you are solely responsible for maintaining backups of important documents and verifying converted text, formatting, or AI-generated translations before professional or legal use.
- **Limitation of Liability:** To the maximum extent permitted by applicable law, the Developer shall not be liable for any indirect, incidental, special, consequential, or data-loss damages arising out of or relating to your use or inability to use the Software.

---

## 5. Open-Source Components & Third-Party Notices
The Software incorporates and builds upon respected open-source components, each governed by its own license:
- **Avro Phonetic Engine & Dictionary (MPL-2.0):** Portions of the phonetic transliteration engine, Bangla word dictionary, suffix rules, and AutoCorrect database are adapted from **Avro Keyboard (`mugli/Avro-Keyboard`)** by **OmicronLab / Mehdi Hasan Khan** under the **Mozilla Public License 2.0 (MPL-2.0)**. Nothing in this Agreement restricts your rights under MPL-2.0 with respect to those covered files.
- **Open-Source Rust & System Libraries:** Includes components licensed under MIT, Apache-2.0, and LGPL-2.1.
- **Bundled Fonts:** Includes the bundled `SutonnyPro` TrueType font styles distributed for Bangla document readability and Classic ANSI compatibility.

Complete copyright notices, license texts, and MPL-2.0 source availability details are provided in [THIRD_PARTY_NOTICES.md](https://github.com/rafizulhasan/sadhin-releases/blob/main/THIRD_PARTY_NOTICES.md).

---

## 6. Updates & Termination
- **Microsoft Store Edition:** Updates are delivered automatically through the Microsoft Store.
- **GitHub Edition:** Optional in-app updates are verified via SHA-256 checksums from the official GitHub Releases repository.
- This license terminates automatically if you breach its terms, upon which you must stop using and uninstall the Software.

---

## 7. Contact
For licensing inquiries, MPL-2.0 covered source requests, or support:  
**Developer:** MD. RAFIZUL HASAN  
**Support & Issues:** https://github.com/rafizulhasan/sadhin-releases/issues

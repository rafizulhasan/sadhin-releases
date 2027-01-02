# Third-Party Open-Source Licenses & Notices — Sadhin (স্বাধীন)

**Sadhin (স্বাধীন)** is developed and maintained by **MD. RAFIZUL HASAN** and respectfully incorporates or dynamically links against the following open-source software components and resources.

---

## 1. Avro Keyboard Phonetic Engine & Dictionary — Mozilla Public License 2.0 (MPL-2.0)

- **Upstream Project:** Avro Keyboard (`https://github.com/mugli/Avro-Keyboard`)
- **Original Authors:** OmicronLab / Mehdi Hasan Khan & Contributors
- **License:** Mozilla Public License Version 2.0 (`https://www.mozilla.org/en-US/MPL/2.0/`)
- **Scope in Sadhin:**
  - The phonetic parsing rules, phonetic regex search, Levenshtein `SimilarSort`, suffix engine (737 rules), AutoCorrect database (2,473 entries), and compressed Bangla word database (159,426 words) located in the ported files `avro.rs`, `avro_dict.rs`, and `data/avro_dict.gz`.
- **MPL-2.0 Notice & Source Availability:**
  - Under Section 3.2 and Section 3.3 of MPL-2.0, these Covered Software files may be combined with Sadhin as a Larger Work while remaining licensed under MPL-2.0.
  - Anyone who receives Sadhin may request the complete source form of the MPL-2.0 covered phonetic engine files and any modifications made to them via our public repository issue tracker: `https://github.com/rafizulhasan/sadhin-releases/issues`.

---

## 2. Rust Crates & Build Dependencies (MIT / Apache-2.0)

Sadhin is built in pure Rust using the following open-source crates:

| Crate | License | Attribution / Repository |
|---|---|---|
| `windows` (`windows-rs`) | MIT OR Apache-2.0 | Microsoft Corporation (`https://github.com/microsoft/windows-rs`) |
| `serde` & `serde_json` | MIT OR Apache-2.0 | Erick Tryzelaar & David Tolnay (`https://github.com/serde-rs/serde`) |
| `regex` | MIT OR Apache-2.0 | The Rust Project Developers (`https://github.com/rust-lang/regex`) |
| `flate2` | MIT OR Apache-2.0 | Alex Crichton & Rust flate2 Contributors (`https://github.com/rust-lang/flate2-rs`) |
| `quick-xml` | MIT | Johann Tuffe & Contributors (`https://github.com/tafia/quick-xml`) |
| `zip` | MIT | Mathijs van de Nes & zip-rs Contributors (`https://github.com/zip-rs/zip2`) |
| `tinyasr` (`v0.2.0`) | Apache-2.0 | Daniil Karaush / TelegramMessenger TinyASR (`https://github.com/dkaraush/tinyasr`) |
| `embed-resource` (build-time) | MIT | nabijaczleweli (`https://github.com/nabijaczleweli/rust-embed-resource`) |
| `cc` (Linux build-time) | MIT OR Apache-2.0 | Alex Crichton & Rust cc-rs Contributors (`https://github.com/rust-lang/cc-rs`) |

---

## 2.1 Optional On-Demand Offline Voice Models (Not Bundled in Installers)

When a user explicitly chooses to download the optional offline Bangla voice typing models from **Settings → Voice**, Sadhin downloads the following open-source model weights over HTTPS directly into `%LOCALAPPDATA%\Sadhin\models\tinyasr\`:

- **TelegramMessenger / TinyASR Bangla Model (`bn.tzf`):** Licensed under **Apache License 2.0** (`https://huggingface.co/TelegramMessenger/TinyASR`).
- **Silero VAD (`silero_vad.onnx`):** Voice Activity Detection model redistributed with TinyASR under **Apache License 2.0** (`https://huggingface.co/TelegramMessenger/TinyASR` / `https://github.com/snakers4/silero-vad`).

These model files are strictly optional data files (never bundled inside Sadhin installers or MSIX packages) and can be deleted anytime in one click from Settings.

---

## 3. Linux System Libraries & Packaging Tools

- **IBus (`libibus-1.0` & GLib `libglib-2.0`):** Dynamically linked on Linux under the **GNU Lesser General Public License v2.1 (LGPL-2.1)** (`https://github.com/ibus/ibus`).
- **Inno Setup (Windows GitHub Installer only):** Used to package the standalone GitHub Windows installer under the Inno Setup License (`https://jrsoftware.org/isinfo.php`).

---

## 4. Bundled Fonts & Layout Acknowledgments

- **SutonnyPro Fonts (`Regular`, `Bold`, `Italic`, `Bold Italic`):** Bundled with Sadhin installers for clean Bangla rendering and Classic ANSI document compatibility.
- **Classic Bangla Keyboard Layout Workflow:** Inspired by the widely used traditional Bangla fixed/ANSI keyboard workflow in Bangladesh (commonly known as Bijoy-style / SutonnyMJ encoding). Sadhin is an independent clean-room implementation and is not affiliated with or endorsed by Ananda Computers, OmicronLab, Microsoft, or Google.

---

## 5. License Text References
- **MPL-2.0:** https://www.mozilla.org/en-US/MPL/2.0/
- **MIT License:** https://opensource.org/licenses/MIT
- **Apache License 2.0:** https://www.apache.org/licenses/LICENSE-2.0
- **LGPL-2.1:** https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

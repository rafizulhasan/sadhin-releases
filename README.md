# স্বাধীন (Sadhin) — Windows 11 Bangla Typing Studio

**স্বাধীন (Sadhin)** হলো Windows 10/11 (64-bit)-এর জন্য তৈরি একটি দ্রুতগতির, নেটিভ বাংলা টাইপিং ইঞ্জিন, ভয়েস টাইপিং ও রিয়েল-টাইম অনুবাদ ডেস্কটপ স্টুডিও।

> **Download:** ডান পাশের **Releases** সেকশন অথবা [Latest Release](https://github.com/rafizulhasan/sadhin-releases/releases/latest) থেকে সর্বশেষ **`Sadhin-Setup-v1.5.0.exe`** ডাউনলোড করে ডাবল-ক্লিক করলেই Desktop ও Start Menu শর্টকাট এবং **SutonnyPro ফন্ট প্যাকসহ** ইনস্টল হয়ে যাবে।

---

## প্রধান ফিচারসমূহ (Key Features)

- **নতুন (v1.5.0) — রিয়েল-টাইম বাংলা → ইংরেজি অনুবাদ (Zero-Bloat Lazy-Start):**
  - ডিফল্টভাবে **OFF** (`0 MB` অতিরিক্ত RAM, `0%` CPU, `0 ms` স্টার্টআপ প্রভাব)।
  - কোনো বাড়তি লাইব্রেরি ছাড়াই বিল্ট-ইন Windows `WinHTTP` দিয়ে তৈরি — **২টি ইঞ্জিন:**
    1. **Free Google Translate** (কোনো API Key ছাড়াই; `gtx` + `clients5` + `MyMemory` ফলব্যাক)
    2. **Gemini AI (API Key)** — সঠিক গ্রামার ও `Natural` / `Formal` / `Casual` টোন, আলাদা `%LOCALAPPDATA%\Sadhin\translate_gemini.key` স্টোরেজ, লাইভ মডেল রিফ্রেশ এবং স্বয়ংক্রিয় Free ফলব্যাক।
  - **Chrome WebSpeech ভয়েস টাইপিং** এবং **ডুয়াল-লাইন নেটিভ Win32 লাইভ অনুবাদ বার (`Ctrl + Alt + T`)** — উভয় জায়গাতেই কাজ করে (`Enter`: ইংরেজি বসাও, `Shift + Enter`: মূল লেখা, `Esc`: বাতিল)।
- **নতুন (v1.4.0) — Chrome WebSpeech রিয়েল-টাইম বাংলা ভয়েস টাইপিং (Zero-Bloat Lazy-Start):**
  - ডিফল্টভাবে **OFF** (`0 MB` অতিরিক্ত RAM, `0%` CPU; চালু করলেই কেবল `127.0.0.1:47895` লোকালহোস্ট ব্রিজ চালু হয়)।
  - প্রতি সেশনে ২৫৬-বিট র‍্যান্ডম `X-Helper-Token`, `Host`/`Origin` যাচাই ও CSP nonce সুরক্ষা।
  - বাংলা যুক্তাক্ষর না ভাঙতে লাইভ ইন্টারিম লেখা শুধু নেটিভ Win32 ওভারলেতে দেখায় — কেবল বাক্য চূড়ান্ত (`isFinal`) হলেই বর্তমান মোড অনুযায়ী **Unicode** অথবা **Classic (বিজয় / SutonnyPro)** `SendInput`-এ নির্ভুলভাবে টাইপ হয় (`Ctrl + Alt + M`)।
- **৪টি টাইপিং মোড ও আধুনিক সিস্টেম ট্রে আইকন:**
  - **English** (নীল গ্রেডিয়েন্ট `E` ট্রে আইকন)
  - **Bangla Unicode** (হলুদ গ্রেডিয়েন্ট `U` ট্রে আইকন)
  - **Bangla Avro Phonetic** (সবুজ গ্রেডিয়েন্ট `অ` ট্রে আইকন)
  - **Bangla Classic / ANSI (SutonnyMJ / SutonnyPro)** (লাল গ্রেডিয়েন্ট `B` ট্রে আইকন)
- **SutonnyPro ফন্ট প্যাক (৪টি স্টাইল):** ইনস্টলার চালালেই `SutonnyPro` (Regular, Bold, Italic, Bold Italic) সরাসরি Windows-এ ইনস্টল হয়ে যাবে।
- **মডার্ন Windows 11 UI (ফ্লোটিং পিল ও লাইভ সাজেশন বার):** চিকুন গ্রিন বর্ডারযুক্ত আধুনিক লাইভ বানান ও শব্দ সাজেশন বার (Unicode ও Classic/বিজয় মোডে কার্সারের উপরে), জিরো-ফ্লিকার ডাবল-বাফার্ড ফ্লোটিং পিল এবং আধুনিক সিস্টেম ট্রে আইকন।
- **ইউনিভার্সাল কাস্টম শর্টকাট:** English, Unicode, Avro, Classic, Voice ও Translate-এর সব ডিফল্ট শর্টকাট অক্ষত রেখেই প্রতিটির পাশে যেকোনো ইউনিভার্সাল বাটন (`F1–F12`, `Insert`, `Pause`, Numpad অথবা `Ctrl + Alt + Z`-এর মতো যেকোনো কম্বো) সেট করা যায়।
- **পূর্ণাঙ্গ অভ্র ফোনেটিক ইঞ্জিন:** ১,৫৯,৪২৬+ বাংলা শব্দের ডিকশনারি, ৭৩৭টি বিভক্তি/সাফিক্স রুল, ২,৪৭৩টি AutoCorrect এবং Windows 11 ডার্ক/লাইট **ভার্টিকাল Preview Window** (`↑` / `↓` / `Tab` / `Space` / `Enter` / `Esc` / ক্লিক)।
- **ইনস্ট্যান্ট কনভার্টার ও অটো-সুইচ:** সিলেক্টেড টেক্সট সাথে সাথে ANSI ↔ Unicode কনভার্ট (`Ctrl+Shift+U`) এবং অ্যাপ অনুযায়ী অটো মোড সুইচ।
- **অ্যাপের ভেতরেই আপডেট (In-App Auto-Updater):** নতুন ভার্সন রিলিজ হলে **Settings → সম্পর্কে (About)** থেকে ১-ক্লিকে ডাউনলোড ও ইনস্টল।

## ডিফল্ট ও ইউনিভার্সাল শর্টকাট কী

| কাজ | ডিফল্ট শর্টকাট | কাস্টম ইউনিভার্সাল কী |
|---|---|---|
| English মোড | `Ctrl + Alt + E` | Settings → শর্টকাট থেকে যেকোনো কী (যেমন `F1`) |
| Bangla Unicode টগল | `Ctrl + Alt + V` | যেকোনো কী (`F1–F12` বা কম্বো) |
| Bangla Avro Phonetic টগল | `Ctrl + Alt + A` | যেকোনো কী (`F1–F12` বা কম্বো) |
| Bangla Classic (ANSI) টগল | `Ctrl + Alt + B` | যেকোনো কী (যেমন `Ctrl + Alt + Z`) |
| সব মোড সাইকেল | `F12` | যেকোনো কী |
| সিলেক্টেড টেক্সট কনভার্ট (ANSI ↔ Unicode) | `Ctrl + Shift + U` | যেকোনো কী |
| যুক্তাক্ষর চিট-শিট ও লেআউট গাইড | `Ctrl + Alt + H` | যেকোনো কী |
| ভয়েস টাইপিং (WebSpeech, চালু থাকলে) | `Ctrl + Alt + M` | যেকোনো কী (যেমন `F4` / `F9`) |
| লাইভ অনুবাদ বার (bn → en, চালু থাকলে) | `Ctrl + Alt + T` | যেকোনো কী |

## ডাউনলোড ও ইনস্টল

1. ডান পাশের **Releases** (অথবা [Latest Release](https://github.com/rafizulhasan/sadhin-releases/releases/latest)) পেজে যান।
2. **`Sadhin-Setup-v1.5.0.exe`** ডাউনলোড করে ডাবল-ক্লিক করুন (অ্যাপ + ৪টি **SutonnyPro** ফন্ট অটো ইনস্টল হবে)।
3. পোর্টেবল ব্যবহার করতে চাইলে **`Sadhin-v1.5.0-Windows-x64-Portable.zip`** আনজিপ করে `Sadhin.exe` চালু করুন (ভেতরেই `data\avro_dict.gz` ও `fonts\` ফোল্ডার আছে)।

---

## Credits & Acknowledgments (কৃতজ্ঞতা ও ক্রেডিট)

এই প্রজেক্টটি তৈরি করতে যাদের কাজ, ওপেন-সোর্স কোড, ডিজাইন অনুপ্রেরণা এবং প্রযুক্তিগত সহায়তা গুরুত্বপূর্ণ ভূমিকা রেখেছে, সবার প্রতি আন্তরিক কৃতজ্ঞতা:

### নির্মাতা ও কন্ট্রিবিউটর (Creator & Contributors)
- **Creator & Maintainer (নির্মাতা ও রক্ষণাবেক্ষণকারী):** **MD. RAFIZUL HASAN (মোঃ রাফিজুল হাসান)** — মূল ভাবনা, প্রোডাক্ট ডিজাইন, ইউজার এক্সপেরিয়েন্স ও রক্ষণাবেক্ষণ · [Telegram](https://t.me/mdrafizulhasan)
- **AI Contributor (এআই কন্ট্রিবিউটর):** **Gemini (Google AI)** — সফটওয়্যার আর্কিটেকচার, Rust / Win32 / Tauri v2 কোডিং, অফিশিয়াল অভ্র ইঞ্জিন পোর্টিং, ডিবাগিং ও GitHub Actions অটোমেশন সহায়তা

### বাংলা টাইপিং ইঞ্জিন ও লেআউট অনুপ্রেরণা (Engines & Layout Inspiration)
- **Avro Keyboard (`mugli/Avro-Keyboard` — OmicronLab / Mehdi Hasan Khan):** অফিশিয়াল ওপেন-সোর্স (**MPL-2.0**) অভ্র ফোনেটিক ইঞ্জিন, ১,৫৯,৪২৬+ বাংলা শব্দের অভিধান (`Database.db3`), ৭৩৭টি সাফিক্স রুল, ২,৪৭৩টি AutoCorrect ডেটাবেস (`autodict.dct`) এবং ভার্টিকাল সাজেশন প্রিভিউ উইন্ডো আর্কিটেকচার।
- **Bijoy / বিজয় বায়ান্ন (Ananda Computers / Mustafa Jabbar):** জনপ্রিয় বাংলা ক্লাসিক/ফিক্সড কিবোর্ড লেআউট ওয়ার্কফ্লো, ANSI (`SutonnyMJ`) টাইপিং অভিজ্ঞতা এবং কমপ্যাক্ট ফ্লোটিং মোড-সুইচার ও সিস্টেম ট্রে ব্যবহারবান্ধব ধারণার অনুপ্রেরণা।

### ওপেন-সোর্স টেকনোলজি ও টুলস (Open-Source Stack)
- **Rust & `windows-rs` (Microsoft):** জিরো-ল্যাগ ৬৪-বিট নেটিভ Win32 কিবোর্ড হুক (`WH_KEYBOARD_LL`), `SendInput`, `WinHTTP` ও মেমোরি-সেফ কোর ইঞ্জিন।
- **Tauri v2:** হালকা ও আধুনিক Windows 11 On-Demand Settings স্টুডিও।
- **Inno Setup (Jordan Russell & Martijn Laan):** সিঙ্গেল-ফাইল ডাবল-ক্লিক Windows ইনস্টলার ও অটো-ফন্ট প্যাকেজিং।

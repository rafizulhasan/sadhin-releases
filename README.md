# স্বাধীন (Sadhin) — Windows 11 Bangla Typing Studio

**স্বাধীন (Sadhin)** হলো Windows 10/11 (64-bit)-এর জন্য তৈরি একটি দ্রুতগতির, নেটিভ বাংলা টাইপিং ইঞ্জিন ও ডেস্কটপ স্টুডিও।

> **Download:** ডান পাশের **Releases** সেকশন অথবা [Latest Release](https://github.com/rafizulhasan/sadhin-releases/releases/latest) থেকে সর্বশেষ **`Sadhin-Setup-v1.2.0.exe`** ডাউনলোড করে ডাবল-ক্লিক করলেই Desktop ও Start Menu শর্টকাটসহ ইনস্টল হয়ে যাবে।

---

## প্রধান ফিচারসমূহ (Key Features)

- **৪টি টাইপিং মোড:**
  - **English** (নীল ট্রে আইকন)
  - **Bangla Unicode** (হলুদ ট্রে আইকন)
  - **Bangla Avro Phonetic** (সবুজ ট্রে আইকন)
  - **Bangla Classic / ANSI (SutonnyMJ)** (লাল ট্রে আইকন)
- **নতুন — লাইভ বানান ও শব্দ সাজেশন বার (Unicode ও Classic/বিজয়):** টাইপ করার সময় কার্সারের ঠিক উপরেই জিরো-ল্যাগ বাংলা একাডেমি প্রমিত বানান সংশোধন ও ১,৫৯,৪২৬ শব্দের অটো-কমপ্লিশন সাজেশন বার (`Tab` · `↑` / `↓` · ক্লিক); Settings ও সিস্টেম ট্রে থেকে যেকোনো সময় অন/অফ করা যাবে।
- **পূর্ণাঙ্গ অভ্র ফোনেটিক ইঞ্জিন:** ১,৫৯,৪২৬+ বাংলা শব্দের ডিকশনারি, ৭৩৭টি বিভক্তি/সাফিক্স রুল, ২,৪৭৩টি AutoCorrect এবং Windows 11 ডার্ক/লাইট **ভার্টিকাল Preview Window** (`↑` / `↓` / `Tab` / `Space` / `Enter` / `Esc` / ক্লিক)।
- **ফ্লোটিং পিল ও সিস্টেম ট্রে:** এক ক্লিকে মোড পরিবর্তন, Settings খোলা এবং ট্রেতে মিনিমাইজ (`—`) করার সুবিধা।
- **ইনস্ট্যান্ট কনভার্টার ও অটো-সুইচ:** সিলেক্টেড টেক্সট সাথে সাথে ANSI ↔ Unicode কনভার্ট (`Ctrl+Shift+U`) এবং অ্যাপ অনুযায়ী অটো মোড সুইচ।
- **অ্যাপের ভেতরেই আপডেট (In-App Auto-Updater):** নতুন ভার্সন রিলিজ হলে **Settings → সম্পর্কে (About)** থেকে ১-ক্লিকে ডাউনলোড ও ইনস্টল।

## শর্টকাট কী (Default Shortcuts)

| কাজ | শর্টকাট |
|---|---|
| Bangla Unicode টগল | `Ctrl + Alt + V` |
| Bangla Avro Phonetic টগল | `Ctrl + Alt + A` |
| Bangla Classic (ANSI) টগল | `Ctrl + Alt + B` |
| সব মোড সাইকেল | `F12` |
| সিলেক্টেড টেক্সট কনভার্ট (ANSI ↔ Unicode) | `Ctrl + Shift + U` |
| যুক্তাক্ষর চিট-শিট ও লেআউট গাইড | `Ctrl + Alt + H` |

## ডাউনলোড ও ইনস্টল

1. ডান পাশের **Releases** (অথবা [Latest Release](https://github.com/rafizulhasan/sadhin-releases/releases/latest)) পেজে যান।
2. **`Sadhin-Setup-v1.2.0.exe`** ডাউনলোড করে ডাবল-ক্লিক করুন।
3. পোর্টেবল ব্যবহার করতে চাইলে **`Sadhin-v1.2.0-Windows-x64-Portable.zip`** আনজিপ করে `Sadhin.exe` চালু করুন (একই ফোল্ডারে `data\avro_dict.gz` রাখুন)।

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
- **Rust & `windows-rs` (Microsoft):** জিরো-ল্যাগ ৬৪-বিট নেটিভ Win32 কিবোর্ড হুক (`WH_KEYBOARD_LL`), `SendInput` ও মেমোরি-সেফ কোর ইঞ্জিন।
- **Tauri v2:** হালকা ও আধুনিক Windows 11 On-Demand Settings স্টুডিও।
- **Inno Setup (Jordan Russell & Martijn Laan):** সিঙ্গেল-ফাইল ডাবল-ক্লিক Windows ইনস্টলার প্যাকেজিং।

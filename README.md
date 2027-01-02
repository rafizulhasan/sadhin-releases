# স্বাধীন (Sadhin) — Windows, Microsoft Store & Linux Bangla Typing Studio

**স্বাধীন (Sadhin)** হলো **Windows 10/11 (64-bit)** এবং **Linux (64-bit · Wayland & X11)**-এর জন্য তৈরি একটি ১০০% পিওর নেটিভ **Rust** বাংলা টাইপিং ইঞ্জিন ও ডেস্কটপ স্টুডিও (**জিরো WebView2, চরম হালকা র‍্যাম**)।

> **Download:** ডান পাশের **Releases** সেকশন অথবা [Latest Release (v1.9.9)](https://github.com/rafizulhasan/sadhin-releases/releases/latest) থেকে আপনার অপারেটিং সিস্টেম অনুযায়ী **Windows**, **Microsoft Store (MSIX)** অথবা **Linux** ভার্সন ডাউনলোড করুন।

---

## ডাউনলোড ও ইনস্টল (Windows, Microsoft Store ও Linux)

| অপারেটিং সিস্টেম | ফাইল | ইনস্টলেশন / আপডেট পদ্ধতি |
|---|---|---|
| **Windows 10/11 (64-bit)** | `Sadhin-Setup-v1.9.9.exe` | ডাবল-ক্লিক করে ইনস্টল/আপডেট করুন (অ্যাপ + ৪টি **SutonnyPro** ফন্ট অটো ইনস্টল), অথবা আগের ভার্সনের **Settings → সম্পর্কে (About)** থেকে ১-ক্লিকে আপডেট করুন |
| **Windows Portable** | `Sadhin-v1.9.9-Windows-x64-Portable.zip` | আনজিপ করে সরাসরি `Sadhin.exe` চালু করুন |
| **Microsoft Store Package** | `Sadhin-v1.9.9-x64.msix` | Microsoft Store (`RAFIZ.sadhin`) প্যাকেজ (`legal\` ও `browser-extension\` বান্ডেলসহ) |
| **Browser Extension (Chrome / Edge / Brave)** | `Sadhin-Browser-Extension-v1.9.9.zip` | আনজিপ করে `Load unpacked` দিয়ে যোগ করুন (অপশনাল স্মার্ট ফর্ম অটো-সুইচ) |
| **Ubuntu / Debian / Mint** | `Sadhin-v1.9.9-Linux-x64.deb` | `sudo apt install ./Sadhin-v1.9.9-Linux-x64.deb && sadhin-linux --setup` |
| **Fedora / Arch / অন্যান্য Linux** | `Sadhin-v1.9.9-Linux-x64.tar.gz` | আনজিপ করে `./install.sh` রান করুন, এরপর `sadhin-linux --setup` |

> **Linux ইনপুট সোর্স যোগ করা:** ইনস্টলের পর **Settings → Keyboard → Input Sources** থেকে **Bangla (Sadhin)** যুক্ত করে নিন।

---

## প্রধান ফিচারসমূহ (Key Features)

### Windows 10/11 (Pure Rust + Win32 + Direct2D / DirectWrite)
- **টেবিল-ফ্রেন্ডলি কাস্টমাইজেবল সাজেশন শর্টকাট — নতুন (v1.9.8):** **Settings → শর্টকাট** থেকে **"সাজেশন / সঠিক বানান গ্রহণ"**-এ যেকোনো কাস্টম কী (`F1`, `F2`, `Ctrl + Space` ইত্যাদি) সেট করলেই `Tab` স্বয়ংক্রিয়ভাবে মুক্ত হয়ে যায়—ফলে সাজেশন বার খোলা থাকা অবস্থাতেই **১ বার `Tab`** চেপে পরের টেবিল ঘরে যাওয়া যায়।
- **নিরাপদ পারমিশন ও Store এক্সটেনশন অটো-সেটআপ (v1.9.7+):** রিড-অনলি `Program Files` কনফিগে অটো ইউজার-প্রোফাইল ফলব্যাক, স্পষ্ট বাংলা অ্যাডমিন মোড নির্দেশনা, এবং Microsoft Store ভার্সনে `%USERPROFILE%\Sadhin\browser-extension`-এ অটো-সেটআপ।
- **সরাসরি Word ফাইল কনভার্টার (`.docx` + `.doc`):** টেবিল, হেডার-ফুটার, ফুটনোট, ফরম্যাটিং ও ইংরেজি টেক্সট অক্ষত রেখে ব্যাচ ড্র্যাগ-এন্ড-ড্রপে সম্পূর্ণ Word ফাইল Unicode ↔ বিজয় (Classic ANSI) কনভার্সন। `.docx` চলে ১০০% অফলাইন পিওর Rust-এ; পিসিতে Microsoft Word বা LibreOffice থাকলে পুরোনো `.doc` ফাইলও স্বয়ংক্রিয়ভাবে কনভার্ট হয়।
- **১০০% পিওর Rust + Direct2D স্টুডিও (জিরো WebView2):** Tauri ও Edge WebView2 সম্পূর্ণ বাদ দিয়ে পুরো Settings স্টুডিওকে নেটিভ **Direct2D + DirectWrite** দিয়ে Soft Tactile 3D ডিজাইনে তৈরি করা হয়েছে — মাত্র **১টি প্রসেস**, ব্যাকগ্রাউন্ডে **~৫ MB** ও Settings খোলা অবস্থায় **~১৫–২৫ MB র‍্যাম**, ইনস্ট্যান্ট ওপেন (<৫০ ms), এবং ছোট উইন্ডো থেকে ফুলস্ক্রিন পর্যন্ত সম্পূর্ণ রেসপনসিভ।
- **সমন্বিত 3D ফ্লোটিং ওভারলে:** **3D ফ্লোটিং পিল**, **3D কার্সার মোড ব্যাজ**, **3D ভয়েস ক্যাপসুল** (৫টি অ্যানিমেটেড ইকুয়ালাইজার বার), **3D অনুবাদ স্ল্যাব** ও **3D লাইভ সাজেশন বার**।
- **টানা বাংলা ভয়েস রেকর্ড ও Gemini AI পলিশ (`Ctrl + Alt + M`):** কথা বলার মাঝে বিরতি দিলেও রেকর্ড জমা হয়ে স্টপ করলে একসাথে পেস্ট হয়; অপশনাল **Gemini AI পলিশ** চালু করলে দাঁড়ি, কমা, সেল্ফ-কারেকশন ও বাংলা একাডেমি প্রমিত বানান ঠিক করে দেয়।
- **রিয়েল-টাইম বাংলা → ইংরেজি অনুবাদ (`Ctrl + Alt + T`):** Free Google Translate ও Gemini AI (গ্রামার + টোন), জিরো-ব্লোট Lazy-Start।
- **ইউনিভার্সাল কাস্টম শর্টকাট, অ্যাপ/ফর্ম অটো-সুইচ ও ১-ক্লিক আপডেট:** ডিফল্ট শর্টকাটের পাশাপাশি নিজের পছন্দের `F1–F12` বা যেকোনো কী, স্মার্ট ফর্ম অটো-সুইচ, এবং **Settings → সম্পর্কে (About)** থেকে SHA-256 ভেরিফায়েড ১-ক্লিক আপডেট।

### Linux (Pure Rust + Native IBus · Wayland & X11)
- **১০০% নেটিভ Wayland ও X11 সাপোর্ট:** অফিশিয়াল `libibus-1.0` ব্রিজের মাধ্যমে GNOME, KDE, Chrome, VS Code, LibreOffice ও Terminal-এ নিখুঁতভাবে বাংলা টাইপ।
- **একই কোর ইঞ্জিন ও ৪টি মোড:** English, Bangla Unicode, অফিশিয়াল **অভ্র ফোনেটিক** (১,৫৯,৪২৬+ শব্দ, ৭৩৭ সাফিক্স, ২,৪৭৩ AutoCorrect) এবং **ক্লাসিক / বিজয় ANSI** (৪২৩+ যুক্তাক্ষর)।
- **নেটিভ IBus সাজেশন, টপ-বার সুইচার ও CLI টুলস:** কার্সারের কাছেই লাইভ অভ্র ও বানান সাজেশন পপআপ (কাস্টমাইজেবল অ্যাক্সেপ্ট কী), GNOME/KDE টপ-বার থেকে ১-ক্লিক মোড সুইচ, CLI টেক্সট ও Word কনভার্টার (`sadhin-linux --convert auto`, `sadhin-linux --convert-docx auto report.docx`, `sadhin-linux --extension-guide`) এবং ৪টি **SutonnyPro** ফন্ট অটো-ইনস্টল।

## ডিফল্ট শর্টকাট কী (Windows ও Linux)

| কাজ | ডিফল্ট শর্টকাট |
|---|---|
| English মোড | `Ctrl + Alt + E` |
| Bangla Unicode টগল | `Ctrl + Alt + V` |
| Bangla Avro Phonetic টগল | `Ctrl + Alt + A` |
| Bangla Classic (ANSI) টগল | `Ctrl + Alt + B` |
| সব মোড সাইকেল | `F12` |
| সাজেশন / সঠিক বানান গ্রহণ | `Tab` *(কাস্টম কী দিলে `Tab` স্বয়ংক্রিয়ভাবে মুক্ত হয়)* |
| সিলেক্টেড টেক্সট কনভার্ট (Windows) | `Ctrl + Shift + U` |
| বাংলা ভয়েস টাইপিং (Windows) | `Ctrl + Alt + M` |
| লাইভ বাংলা → ইংরেজি অনুবাদ (Windows) | `Ctrl + Alt + T` |
| যুক্তাক্ষর চিট-শিট (Windows) | `Ctrl + Alt + H` |

---

## Credits & Acknowledgments (কৃতজ্ঞতা ও ক্রেডিট)

- **Creator & Maintainer (নির্মাতা ও রক্ষণাবেক্ষণকারী):** **MD. RAFIZUL HASAN (মোঃ রাফিজুল হাসান)** · [Telegram](https://t.me/mdrafizulhasan)
- **AI Contributor (এআই কন্ট্রিবিউটর):** **Gemini (Google AI)** — সফটওয়্যার আর্কিটেকচার, পিওর Rust / Win32 / Direct2D / Linux IBus কোডিং, অফিশিয়াল অভ্র ইঞ্জিন পোর্টিং ও GitHub Actions অটোমেশন সহায়তা
- **Avro Keyboard (`mugli/Avro-Keyboard` — OmicronLab / Mehdi Hasan Khan):** অফিশিয়াল ওপেন-সোর্স (**MPL-2.0**) অভ্র ফোনেটিক ইঞ্জিন, ১,৫৯,৪২৬+ বাংলা শব্দের অভিধান, ৭৩৭টি সাফিক্স রুল ও ২,৪৭৩টি AutoCorrect ডেটাবেস
- **Bijoy / বিজয় বায়ান্ন (Ananda Computers / Mustafa Jabbar):** জনপ্রিয় বাংলা ক্লাসিক লেআউট ও ANSI (`SutonnyMJ`) টাইপিং অভিজ্ঞতার অনুপ্রেরণা
- **Open-Source Stack:** Rust, `windows-rs` (Microsoft), Direct2D / DirectWrite, `libibus-1.0` ও Inno Setup

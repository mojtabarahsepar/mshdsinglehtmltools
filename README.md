# MSHD Single HTML Tools — Secure Password Generator, Smart Report Builder & Smart Files Renamer

This repository contains three single-file Persian tools that run **fully offline and locally**; no data is ever sent to a server and all processing happens in your browser (the Persian version follows below):

1. **Secure Password Generator** — create random, memorable and PIN passwords
2. **MSHD Smart Report Builder (MSHDSmartReportBuilder - Works Offline)** — build reports from Excel and CSV files
3. **MSHDSmartFilesRenamerInZIP** — bulk-rename images/files inside ZIP archives from an Excel/CSV mapping table

| App | Live demo | File |
|---|---|---|
| Secure Password Generator | https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDPasswordGenerator.html | `MSHDPasswordGenerator.html` |
| MSHD Smart Report Builder | https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartReportBuilder.html | `MSHDSmartReportBuilder.html` |
| MSHDSmartFilesRenamerInZIP | https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartFilesRenamerInZIP.html | `MSHDSmartFilesRenamerInZIP.html` |

---

## 1) Secure Password Generator

A single-file Persian tool for creating random, memorable and PIN passwords — **fully offline and local**; no parts of your data are sent to a server, and all computations are performed in your browser using `crypto.getRandomValues`.

**Live demo:** https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDPasswordGenerator.html

**Current version:** `1.2.0+__RELEASE_STAMP2__`

**View the file on GitHub:** https://github.com/mojtabarahsepar/mshdsinglehtmltools/blob/main/MSHDPasswordGenerator.html

### Features

- **Three generation modes**
  - Random passwords (length 4–64, generate 1–20 passwords at a time)
  - Memorable passphrases from random words with a custom separator, plus a trailing number and symbol
  - PIN codes (4–12 digits)
- **Per-position character boxes:** one box is shown for every password character, and for each position you can tick exactly which character types it may contain — lowercase (`a`), uppercase (`A`), digits (`1`) and symbols (`!`) — with “apply to all positions” buttons and ready-made patterns (e.g. “first letter uppercase, rest lowercase” and “alternating letters and digits”)
- Character-type controls, removal of ambiguous/confusing characters, custom character exclusion, and ready-made strength profiles (10–32 characters)
- **Live strength meter:** 5-level strength bar, entropy in bits (computed per position), and approximate crack time
- Copy individually or copy all, show/hide passwords, and download passwords as a text file (TXT)
- Optional history (stored only in this browser's local storage, with delete and export)
- `Ctrl + Enter` keyboard shortcut, right-to-left Persian responsive UI (mobile and desktop), security tips and FAQ sections
- Fully offline (embedded Vazirmatn font, no CDN), bilingual Persian/English interface, with User Guide and About sections (author's GitHub profile and update checker)

---

## 2) Smart Report Builder — MSHDSmartReportBuilder - Works Offline

A standalone browser app for reading Excel and CSV files and creating multi-level reports, statistical tables and printable charts — **with no internet required**; the SheetJS (Excel), Chart.js and Vazirmatn variable font libraries are embedded inside the file itself, and the app runs even when the file is opened directly (`file://`) with no server and no internet connection.

**Live demo:** https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartReportBuilder.html

**Current version:** `1.1.2+1405/10/06-22:10`

**View the file on GitHub:** https://github.com/mojtabarahsepar/mshdsinglehtmltools/blob/main/MSHDSmartReportBuilder.html

### Features

- Load Excel and CSV files (`.xlsx`, `.xls`, `.xlsm`, `.csv`) and select the worksheet and columns; Excel is processed in the background with an embedded, offline Web Worker
- Report header details (organization name, report title, preparer and Jalali date), and selection/ordering of display columns
- Sorting and value ordering (including manual/file order), table settings and calculations
- Chart management: chart type, title, source column and layout (multi-column/vertical)
- Multiple outputs: **CSV**, **standalone HTML** (the exported file is also offline, with the embedded font), **Print / PDF**, and **compact print**
- Bilingual Persian/English interface with a language switch at the top of the page
- “User Guide” (step-by-step help) and “About” (app information and the author's GitHub profile) sections
- **GitHub update checker** in the About section: shows the current app version, compares it with the latest published version, and downloads/saves the new file (this only connects to the internet when clicked)

---

## 3) MSHDSmartFilesRenamerInZIP — Bulk Rename Files in ZIP

A single-file Persian tool for bulk-renaming images — as separate files or inside a ZIP archive — from an Excel/CSV/TXT mapping table (national code → educational code); **fully offline**, because the Excel (SheetJS) and ZIP (JSZip) libraries and the Vazirmatn font are embedded in the file itself. A sample mapping file (`MSHDSmartFilesRenamerInZIP.xlsx`, with demo data) is included in this repository next to the app.

**Live demo:** https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartFilesRenamerInZIP.html

**Current version:** `1.5.1+1405/10/06-22:10`

**View the file on GitHub:** https://github.com/mojtabarahsepar/mshdsinglehtmltools/blob/main/MSHDSmartFilesRenamerInZIP.html

### Features

- Load the mapping table as Excel (`.xlsx`/`.xls`), CSV or TXT; the “National code” and “Educational code” columns are detected automatically from the headers (independent of the worksheet name), with a record preview; national-code and student-number columns are also detected intelligently from their data patterns, and any column can be selected manually; step 1 also offers a downloadable sample Excel template and a sample ZIP of test images whose file names match the template's example rows
- Two input modes: bulk-select image files, or upload a ZIP archive; the output is always a downloaded ZIP (`renamed_images.zip`)
- Each image's new name is built from its mapped educational code plus its original extension; images with no match keep their original name, and non-image files inside a ZIP are copied unchanged
- Full processing report in the on-page log (renamed, not found, invalid and duplicate cases)
- Create a new text column from first/last-name columns with a custom template (e.g. “Dear Dr. {نام} {نام خانوادگی}, please come to class.”) and export it as a new Excel file, HTML, TXT, JSON or PDF
- Business-card-style HTML/PDF image report showing each record with its high-quality matching image
- Bilingual Persian/English interface with a language switch at the top of the page and the embedded Vazirmatn font
- “User Guide” (step-by-step help) and “About” (app information and the author's GitHub profile) sections
- **GitHub update checker** in the About section: shows the current version, compares it with the latest published version, and downloads/saves the new file (this only connects to the internet when clicked)

## Running the apps

No build or installation step is required; choose one of these options:

1. Open the pages in your browser:
   - Password generator: [Live demo](https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDPasswordGenerator.html)
   - Smart Report Builder: [Live demo](https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartReportBuilder.html)
   - MSHDSmartFilesRenamerInZIP: [Live demo](https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartFilesRenamerInZIP.html)
2. Or download the file you need (`MSHDPasswordGenerator.html`, `MSHDSmartReportBuilder.html` or `MSHDSmartFilesRenamerInZIP.html`) and open it directly in your browser.
3. Or clone the repository:

```bash
git clone https://github.com/mojtabarahsepar/mshdsinglehtmltools.git
```

Then open the file you need in your browser. For a better experience (e.g. on a phone), you can also serve it with a simple web server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/MSHDPasswordGenerator.html (password generator), http://localhost:8000/MSHDSmartReportBuilder.html (report builder), or http://localhost:8000/MSHDSmartFilesRenamerInZIP.html (rename files)
```

## Privacy & security

- No passwords or data are sent to any server; the pages also work without the internet (the password generator only loads the Vazirmatn font from a CDN, falling back to the system font; the Smart Report Builder is fully self-contained, with its fonts and libraries inside the file itself).
- In the Smart Report Builder, your Excel/CSV files are only read and processed inside your browser and are never uploaded anywhere; the only optional network connection is the “Check for latest version” button in the About section.
- In MSHDSmartFilesRenamerInZIP, images and the mapping file are likewise processed only inside your browser; its only optional network connection is the “Check for latest version” button in its About section.
- If enabled, generated-password history is stored only in this browser's `localStorage` on your own device, and can be deleted at any time.
- Security advice: use a unique password for every account, keep them in a password manager, and enable two-factor authentication (2FA) on important accounts.

## Project structure

```
.
├── MSHDPasswordGenerator.html      # Secure password generator (HTML + CSS + JS in one file)
├── MSHDSmartReportBuilder.html   # MSHD Smart Report Builder — fully offline & self-contained
├── MSHDSmartFilesRenamerInZIP.html     # Bulk rename files in ZIP — fully offline & self-contained
├── MSHDSmartFilesRenamerInZIP.xlsx     # Sample mapping file for the rename tool (demo data)
└── README.md
```

## Author

- GitHub profile: [Mojtaba Rahsepar (@mojtabarahsepar)](https://github.com/mojtabarahsepar)
- Website: https://mshd.ir

## License

This project is published publicly; for reuse, please refer to the repository page on GitHub.

---

## فارسی

### تولیدکننده امن رمز عبور مبتکران، گزارش‌ساز هوشمند و تغییر نام دهنده گروهی هوشمند فایل های مبتکران

این ریپو شامل سه برنامهٔ تک‌فایلی فارسی است که **کاملاً آفلاین و محلی** کار می‌کنند؛ هیچ داده‌ای به سرور ارسال نمی‌شود و همهٔ پردازش‌ها داخل مرورگر شما انجام می‌شوند:

نسخهٔ انگلیسی توضیحات در ابتدای همین فایل آمده است.

1. **تولیدکننده امن رمز عبور مبتکران** — ساخت رمزهای تصادفی، به‌یادماندنی و کد پین
2. **گزارش‌ساز هوشمند مبتکران (MSHDSmartReportBuilder - Works Offline)** — ساخت گزارش از فایل‌های Excel و CSV
3. **تغییر نام دهنده گروهی هوشمند فایل های مبتکران (MSHDSmartFilesRenamerInZIP)** — تغییر نام گروهی تصاویر بر اساس جدول نگاشت Excel/CSV

| برنامه | دموی زنده | فایل |
|---|---|---|
| تولیدکننده امن رمز عبور مبتکران | https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDPasswordGenerator.html | `MSHDPasswordGenerator.html` |
| گزارش‌ساز هوشمند مبتکران | https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartReportBuilder.html | `MSHDSmartReportBuilder.html` |
| تغییر نام دهنده گروهی هوشمند فایل های مبتکران | https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartFilesRenamerInZIP.html | `MSHDSmartFilesRenamerInZIP.html` |

---

### ۱) تولیدکننده امن رمز عبور مبتکران

یک ابزار تک‌فایلی و فارسی برای ساخت رمزهای عبور تصادفی، به‌یادماندنی و کد پین — **کاملاً آفلاین و محلی**؛ هیچ بخشی از داده به سرور ارسال نمی‌شود و تمام محاسبات داخل مرورگر شما با استفاده از `crypto.getRandomValues` انجام می‌شود.

**دموی زنده:** https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDPasswordGenerator.html

**نسخهٔ کنونی:** `1.2.0+__RELEASE_STAMP2__`

**مشاهده فایل در گیت‌هاب:** https://github.com/mojtabarahsepar/mshdsinglehtmltools/blob/main/MSHDPasswordGenerator.html

#### امکانات

- **سه حالت تولید**
  - رمز تصادفی (طول ۴ تا ۶۴، تولید ۱ تا ۲۰ رمز هم‌زمان)
  - رمز به‌یادماندنی (Passphrase) با چند کلمه تصادفی، جداکننده دلخواه، عدد و نماد در انتها
  - کد پین (PIN) از ۴ تا ۱۲ رقم
- **مربع‌های تنظیم هر جایگاه:** به‌ازای هر نویسه رمز یک مربع نمایش داده می‌شود و برای هر جایگاه جداگانه می‌توانید تیک بزنید که شامل حروف کوچک (`a`)، حروف بزرگ (`A`)، عدد (`1`) یا نماد (`!`) باشد؛ به‌همراه دکمه‌های «اعمال به همه جایگاه‌ها» و الگوهای آماده (مثل «حرف اول بزرگ، بقیه کوچک» و «متناوب حرف و عدد»)
- کنترل نوع نویسه‌ها، حذف نویسه‌های مشابه و گیج‌کننده، حذف نویسه‌های دلخواه، و پروفایل‌های آماده قدرت (۱۰ تا ۳۲ نویسه)
- **سنجش زنده قدرت:** نوار قدرت ۵ سطحی، آنتروپی بر حسب بیت (جایگاه‌به‌جایگاه) و زمان شکستن تقریبی
- کپی تکی/همه، نمایش/مخفی‌کردن رمزها، دانلود فایل متنی (TXT)
- تاریخچه اختیاری (فقط در حافظه محلی همین مرورگر، با امکان حذف و خروجی‌گرفتن)
- میانبر صفحه‌کلید `Ctrl + Enter`، رابط فارسی راست‌چین و واکنش‌گرا (موبایل و دسکتاپ)، بخش نکات امنیتی و سوالات متداول
- کاملاً آفلاین (فونت وزیرمتن تعبیه‌شده، بدون CDN)، رابط دوزبانه فارسی/انگلیسی، با بخش‌های «راهنما» و «درباره» (پروفایل گیت‌هاب سازنده و بررسی به‌روزرسانی)

---

### ۲) گزارش‌ساز هوشمند مبتکران — MSHDSmartReportBuilder - Works Offline

برنامه‌ای مستقل سمت مرورگر برای خواندن فایل‌های Excel و CSV و ساخت گزارش‌های چندسطحی، جدول‌های آماری و نمودارهای قابل چاپ — **بدون نیاز به اینترنت**؛ کتابخانه‌های SheetJS (Excel)، Chart.js و فونت متغیر وزیرمتن داخل خود فایل تعبیه شده‌اند و برنامه حتی با بازکردن مستقیم فایل (`file://`) بدون سرور و بدون اتصال اینترنت اجرا می‌شود.

**دموی زنده:** https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartReportBuilder.html

**نسخهٔ کنونی:** `1.1.2+1405/10/06-22:10`

**مشاهده فایل در گیت‌هاب:** https://github.com/mojtabarahsepar/mshdsinglehtmltools/blob/main/MSHDSmartReportBuilder.html

#### امکانات

- بارگذاری فایل‌های Excel و CSV (`.xlsx`، `.xls`، `.xlsm` و `.csv`) و انتخاب برگه و ستون‌ها؛ پردازش Excel در پس‌زمینه با Web Worker (تعبیه‌شده و آفلاین)
- مشخصات سربرگ گزارش (نام سازمان، عنوان گزارش، تهیه‌کننده و تاریخ جلالی)، انتخاب و ترتیب ستون‌های نمایشی
- مرتب‌سازی و تنظیم ترتیب مقادیر (از جمله ترتیب دستی/فایل)، تنظیمات جدول و محاسبات
- مدیریت نمودارها: انتخاب نوع، عنوان، ستون داده و چیدمان (چندستونی/عمودی) نمودارها
- خروجی‌های متنوع: **CSV**، **HTML مستقل** (فایل خروجی هم آفلاین است و فونت تعبیه‌شده دارد)، **چاپ / PDF** و **چاپ فشرده**
- رابط دوزبانه فارسی/انگلیسی با دکمه تغییر زبان در بالای صفحه
- بخش‌های «راهنما» (آموزش گام‌به‌گام) و «درباره» (معرفی برنامه و پروفایل گیت‌هاب سازنده)
- **بررسی به‌روزرسانی از گیت‌هاب** در بخش «درباره»: نمایش نسخه کنونی برنامه، مقایسه با آخرین نسخه منتشرشده و دانلود/ذخیره فایل جدید (این قابلیت فقط هنگام کلیک کاربر به اینترنت متصل می‌شود)

---

### ۳) تغییر نام دهنده گروهی هوشمند فایل های مبتکران — MSHDSmartFilesRenamerInZIP

ابزاری تک‌فایلی و فارسی برای تغییر نام گروهی تصاویر ـ به‌صورت فایل‌های جداگانه یا داخل یک فایل ZIP ـ بر اساس جدول نگاشت Excel/CSV/TXT (کد ملی ← کد آموزشی)؛ **کاملاً آفلاین** و بدون نیاز به اینترنت، چون کتابخانه‌های Excel (SheetJS) و ZIP (JSZip) و فونت وزیرمتن داخل خود فایل تعبیه شده‌اند. فایل نمونهٔ نگاشت `MSHDSmartFilesRenamerInZIP.xlsx` با داده‌های آزمایشی در همین ریپو کنار برنامه قرار دارد.

**دموی زنده:** https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartFilesRenamerInZIP.html

**نسخهٔ کنونی:** `1.5.1+1405/10/06-22:10`

**مشاهده فایل در گیت‌هاب:** https://github.com/mojtabarahsepar/mshdsinglehtmltools/blob/main/MSHDSmartFilesRenamerInZIP.html

#### امکانات

- بارگذاری جدول نگاشت با فرمت Excel (`.xlsx`/`.xls`)، CSV یا TXT و شناسایی خودکار ستون‌های «کد ملی» و «کد آموزشی» از روی عنوان ستون‌ها، به‌همراه پیش‌نمایش رکوردها؛ ستون‌های کد ملی و شماره دانشجویی و کد خروجی به‌صورت هوشمند (از روی عنوان و الگوی داده، بدون وابستگی به نام برگه) شناسایی می‌شوند و در صورت نیاز می‌توانید ستون‌ها را دستی انتخاب کنید؛ قالب Excel نمونه و ZIP نمونه (تصاویر آزمایشی هماهنگ با ردیف‌های نمونه قالب) نیز از بخش ۱ برنامه قابل دانلود است
- دو حالت ورودی: انتخاب گروهی فایل‌های تصویر یا بارگذاری یک فایل ZIP؛ خروجی همیشه یک ZIP دانلودشده (`renamed_images.zip`) است
- نام جدید هر تصویر از کد آموزشی متناظر و پسوند اصلی آن ساخته می‌شود؛ تصاویر بدون تطابق در جدول با نام اصلی باقی می‌مانند و فایل‌های غیرتصویری داخل ZIP بدون تغییر کپی می‌شوند
- گزارش کامل پردازش در لاگ صفحه (تغییرنام‌یافته‌ها، یافت‌نشده‌ها، موارد نامعتبر و تکراری)
- ساخت ستون متنی جدید از روی ستون‌های نام و نام خانوادگی با قالب دلخواه (مثلاً «جناب آقای دکتر {نام} {نام خانوادگی} لطفا به کلاس مراجعه نمایید») و خروجی Excel جدید، HTML، TXT، JSON یا PDF
- گزارش تصویری HTML/PDF به‌شکل کارت ویزیت همراه با تصویر باکیفیت متناظر هر رکورد
- رابط دوزبانه فارسی/انگلیسی با دکمه تغییر زبان در بالای صفحه و فونت وزیرمتن تعبیه‌شده
- بخش‌های «راهنما» (آموزش گام‌به‌گام) و «درباره» (معرفی برنامه و پروفایل گیت‌هاب سازنده)
- **بررسی به‌روزرسانی از گیت‌هاب** در بخش «درباره»: نمایش نسخه کنونی، مقایسه با آخرین نسخه منتشرشده و دانلود/ذخیره فایل جدید (این قابلیت فقط هنگام کلیک کاربر به اینترنت متصل می‌شود)

### اجرا

هیچ مرحله build یا نصبی لازم نیست؛ کافی است یکی از این روش‌ها را انتخاب کنید:

1. صفحات را در مرورگر باز کنید:
   - تولیدکننده رمز عبور: [دموی زنده](https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDPasswordGenerator.html)
   - گزارش‌ساز هوشمند: [دموی زنده](https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartReportBuilder.html)
   - تغییر نام گروهی فایل‌ها در ZIP: [دموی زنده](https://mojtabarahsepar.github.io/mshdsinglehtmltools/MSHDSmartFilesRenamerInZIP.html)
2. یا فایل موردنظر (`MSHDPasswordGenerator.html` یا `MSHDSmartReportBuilder.html` یا `MSHDSmartFilesRenamerInZIP.html`) را دانلود و مستقیم در مرورگر باز کنید.
3. یا ریپو را clone کنید:

```bash
git clone https://github.com/mojtabarahsepar/mshdsinglehtmltools.git
```

و سپس فایل موردنظر را در مرورگر باز کنید. برای اجرای بهتر (مثلاً روی گوشی)، می‌توانید با یک وب‌سرور ساده هم سرو کنید:

```bash
python3 -m http.server 8000
# سپس http://localhost:8000/MSHDPasswordGenerator.html (رمز عبور)، http://localhost:8000/MSHDSmartReportBuilder.html (گزارش‌ساز) یا http://localhost:8000/MSHDSmartFilesRenamerInZIP.html (تغییر نام فایل‌ها) را باز کنید
```

### حریم خصوصی و امنیت

- هیچ رمز یا داده‌ای به هیچ سروری ارسال نمی‌شود؛ صفحات حتی بدون اینترنت هم کار می‌کنند (در تولیدکننده رمز عبور فقط فونت وزیرمتن از CDN بارگذاری می‌شود و در نبود آن، فونت جایگزین سیستم استفاده می‌شود؛ گزارش‌ساز هوشمند کاملاً خودکفاست و فونت و کتابخانه‌هایش داخل خود فایل‌اند).
- در گزارش‌ساز هوشمند، فایل‌های Excel/CSV شما فقط داخل مرورگر خوانده و پردازش می‌شوند و جایی آپلود نمی‌شوند؛ تنها اتصال شبکهٔ اختیاری، دکمهٔ «بررسی جدیدترین نسخه» در بخش «درباره» است.
- در ابزار تغییر نام فایل‌ها در ZIP نیز تصاویر و فایل نگاشت فقط داخل مرورگر پردازش می‌شوند؛ تنها اتصال شبکهٔ اختیاری، دکمهٔ «بررسی جدیدترین نسخه» در بخش «درباره» آن است.
- تاریخچه رمزهای تولیدشده، در صورت فعال‌سازی دستی، فقط در `localStorage` همین مرورگر روی دستگاه خودتان ذخیره می‌شود و هر وقت بخواهید قابل پاک‌کردن است.
- توصیه امنیتی: برای هر حساب یک رمز یکتا بسازید، آن‌ها را در یک مدیر رمز عبور نگه دارید و در حساب‌های مهم تأیید دو مرحله‌ای (2FA) را فعال کنید.

### ساختار پروژه

```
.
├── MSHDPasswordGenerator.html      # تولیدکننده امن رمز عبور مبتکران (HTML + CSS + JS در یک فایل)
├── MSHDSmartReportBuilder.html   # گزارش‌ساز هوشمند مبتکران — کاملاً آفلاین و خودکفا
├── MSHDSmartFilesRenamerInZIP.html     # تغییر نام گروهی فایل‌ها در ZIP — کاملاً آفلاین و خودکفا
├── MSHDSmartFilesRenamerInZIP.xlsx     # فایل نمونهٔ نگاشت برای ابزار تغییر نام (داده‌های آزمایشی)
└── README.md
```

### سازنده

- پروفایل گیت‌هاب: [Mojtaba Rahsepar (@mojtabarahsepar)](https://github.com/mojtabarahsepar)
- وب‌سایت: https://mshd.ir

### مجوز

این پروژه به‌صورت عمومی منتشر شده است؛ برای استفاده مجدد، لطفاً به صفحه ریپو در گیت‌هاب مراجعه کنید.

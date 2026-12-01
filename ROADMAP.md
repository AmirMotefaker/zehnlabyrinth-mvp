# ROADMAP — NEYRO / هزارتوی ذهن (zehnlabyrinth-mvp)

> آخرین به‌روزرسانی: ۲۰۲۶-۱۲-۰۱ · نسخه فعلی: **0.1.1** (`godot/project.godot` — منبع یگانه نسخه)

## وضعیت فعلی (بررسی ۲۰۲۶-۱۱-۳۰)

- ✅ نسخه وب زنده است: [https://amirmotefaker.github.io/zehnlabyrinth-mvp/](https://amirmotefaker.github.io/zehnlabyrinth-mvp/) (Godot Web/PWA — کاننیکال) به‌همراه `/legacy/` و `/phaser/`.
- ✅ مسئله تایپوگرافی فارسی/RTL (#35) با PR #36 حل شده (اعداد فارسی، فونت Vazirmatn، RTL).
- ✅ تاکنون: تولید ۲۲۵هزار مرحله، UX پیشرفت ۵۰۰ مرحله‌ای، پروفایل بازیکن و دستاوردها، صدا، تم روشن/تاریک، QA اسکریپت‌های per-issue.
- 🟡 مهاجرت Godot-only (Issue #29) **هنوز کامل نشده**: سه ران‌تایم موازی (`godot/`، `phaser/`، `index.html` legacy) پابرجاست.
- 🟡 برنچ `feat/rc-finalization-p0` (ریلیز-کنیدیت P0) هنوز merge نشده.
- ⚠️ آخرین کامیت: ۲۰۲۶-۰۹-۱۴ — یازده هفته رکود. ادامه کار با این رودمپ از سر گرفته می‌شود.

## چطور بفهمیم آخرین نسخه روی وب است؟ (الان و آینده)

**الان (روش‌های قابل استفاده همین امروز):**
1. تب [Actions](https://github.com/AmirMotefaker/zehnlabyrinth-mvp/actions): آخرین اجرای «NEYRO Web surfaces build and release» روی `main` باید سبز باشد — هر push جدید به main یعنی دیپلوی جدید روی Pages.
2. مقایسه بایت‌به‌بایت سطح legacy با ریپو:
   `curl -s https://amirmotefaker.github.io/zehnlabyrinth-mvp/legacy/ | diff - index.html` — اگر خروجی خالی بود، سایت دقیقاً با آخرین کامیت هم‌گام است (الان هم‌گام است).
3. تاریخ آخرین build در تب Actions نسبت به آخرین کامیت `main`.

**پس از فاز ۱ (هدف):** نسخه در خود بازی نمایش داده می‌شود (فوتر منوی اصلی) و برچسب git دارد — یعنی «چک نسخه» یک نگاه کافی است.

## فاز ۱ — شفافیت نسخه و انتشار (حداکثر ۱ هفته)
- [x] افزودن `version` به `godot/project.godot` و نمایش نسخه در فوتر منو (وب + دسکتاپ) ✅ v0.1.1
- [x] نمایش نسخه در فوتر هر ۴ سطح وب (Godot/PWA، legacy، phaser، phaser-preview) ✅ v0.1.1
- [x] شروع tagging: `v0.1.0` (بازنشانی به کامیت ۲۰۲۶-۰۹-۱۴) + `v0.1.1` (شفافیت نسخه) + [CHANGELOG.md](CHANGELOG.md)
- [ ] merge برنچ `feat/rc-finalization-p0` پس از QA (اسکریپت‌های `scripts/dev/issue-*.mjs`)
- [ ] بستن issues منسوخ (۳۳ issue باز — یک‌بار housekeeping)

## فاز ۲ — تکمیل مهاجرت Godot-only (Issue #29)
- [ ] پاریتی قابلیت‌های Phaser در Godot (لیست قابلیت‌های `src/core/runtime-engine.ts` ↔ `godot/core/`)
- [ ] حذف تدریجی سطح‌های legacy: اول phaser-preview، بعد phaser، آخر `index.html`
- [ ] CI: تست headless Godot + سنجش پاریتی عددی منطق مرحله بین ران‌تایم‌ها قبل از حذف
- [ ] بستن Issue #29 و ساده‌سازی README به «یک بازی، یک کدبیس»

## فاز ۳ — کیفیت انتشار (PWA + موبایل)
- [ ] PWA واقعی: manifest کامل، آیکون‌ها، نصب‌شدن روی موبایل، حالت آفلاین برای مراحل دانلودشده
- [ ] خروجی Android AAB از `export_presets.cfg` و تست روی دستگاه واقعی
- [ ] بهینه‌سازی حجم اولیه وب (هدف: صفحه اول < ۳MB تا شروع بازی سریع بماند)
- [ ] QA فارسی/انگلیسی کامل (هر دو locale) روی موبایل و دسکتاپ

## فاز ۴ — انتشار عمومی
- [ ] صفحه محصول در Cafe Bazaar (نسخه اندروید)
- [ ] انتشار در itch.io (نسخه وب + دسکتاپ) با صفحه فارسی
- [ ] Google Search Console + ثبت در index موتورهای جست‌وجو
- [ ] لینک بازی به داشبورد [status](https://amirmotefaker.github.io/status/) (الان وصل است ✓)

## اصول ثابت (از README فعلی — حفظ می‌شود)
- RTL واقعی + اعداد فارسی + فونت Vazirmatn؛ هرگز مختصات گیم‌پلی mirror نشود
- پاریتی سه‌گانه هر تغییر: Godot / Web / فارسی
- انتشار عمومی فقط پس از سبز بودن CI + QA

# خروجی لیست کالا

نسخهٔ عمومی فعلی: **۱.۳.۰**

بسته‌های نصب در [آخرین انتشار](https://github.com/amirakbari079/catalog-list-exporter-releases/releases/latest) هستند.

## پیش‌نیازها

| سیستم | پیش‌نیاز | لینک |
|---|---|---|
| Windows 10/11 نسخهٔ ۶۴بیتی | Python 3.14.7 نسخهٔ ۶۴بیتی، با گزینهٔ Add python.exe to PATH | [دانلود Python 3.14.7 x64](https://www.python.org/ftp/python/3.14.7/python-3.14.7-amd64.exe) |
| Windows 7 SP1 نسخهٔ ۳۲بیتی | Python جدا لازم نیست؛ داخل بستهٔ Portable است | [بستهٔ Portable](https://github.com/amirakbari079/catalog-list-exporter-releases/releases/download/v1.3.0/CatalogListExporter-Portable-v1.3.0-Win7-SP1-x86.zip) |

فهرست همهٔ نسخه‌های ویندوز پایتون: [python.org/downloads/windows](https://www.python.org/downloads/windows/).

## نصب ویندوز ۱۰/۱۱

۱. [Python 3.14.7 x64](https://www.python.org/ftp/python/3.14.7/python-3.14.7-amd64.exe) را نصب کنید.
۲. [CatalogListExporter-Setup-v1.3.0-Python314-x64.zip](https://github.com/amirakbari079/catalog-list-exporter-releases/releases/download/v1.3.0/CatalogListExporter-Setup-v1.3.0-Python314-x64.zip) را دانلود و کامل استخراج کنید.
۳. `Install.cmd` را اجرا کنید. کتابخانه‌ها داخل بسته‌اند و نصب آن‌ها آفلاین است.
۴. از میان‌بر دسکتاپ برنامه را باز کنید.

اگر پوشهٔ `%AppData%\CatalogListExporter` خالی باشد، نصب دسته‌های تزئینی و ایرانی و فهرست برندها را هم می‌گذارد.

## نصب ویندوز ۷ SP1 نسخهٔ ۳۲بیتی

[CatalogListExporter-Portable-v1.3.0-Win7-SP1-x86.zip](https://github.com/amirakbari079/catalog-list-exporter-releases/releases/download/v1.3.0/CatalogListExporter-Portable-v1.3.0-Win7-SP1-x86.zip) را کامل استخراج کنید و `Install-Win7-Portable.cmd` را اجرا کنید. `Run-Catalog-Exporter.cmd` برنامه را بدون نصب باز می‌کند. Windows 7 بدون Service Pack 1 پشتیبانی نمی‌شود.

## به‌روزرسانی

از داخل برنامه دکمهٔ «بررسی به‌روزرسانی» را بزنید. دریافت آپدیت نیاز به اینترنت دارد.
تنظیمات و برندهای کاربر حفظ می‌شوند. نسخه‌های قدیمی بدون این دکمه، یک‌بار به نصب نسخهٔ جدید نیاز دارند.
تغییر کتابخانه‌های اصلی ممکن است نیازمند نصب‌کنندهٔ جدید باشد.
Windows 7 و Python 3.8 دیگر به‌روزرسانی امنیتی دریافت نمی‌کنند؛ این کانال فقط برای
سازگاری با دستگاه قدیمی نگهداری می‌شود.

دو فایل `catalog-update.zip` و `catalog-update.json` برای به‌روزرسانی داخل برنامه هستند؛ برای نصب اولیه از بستهٔ Setup استفاده کنید.

این مخزن شامل فایل‌های انتشار است و فایل‌های حسابداری کاربران در آن قرار نمی‌گیرند.

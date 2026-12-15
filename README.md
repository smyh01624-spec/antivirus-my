# my-antivirus

آنتی‌ویروس اندروید با کاتلین و Jetpack Compose، با رابط کاملاً فارسی.

## اصول ایمنی
- هیچ فایلی خودکار حذف نمی‌شود و هیچ فایلی بدون اجازه تغییر نمی‌کند (کد فقط می‌خواند).
- فایل مشکوک فقط گزارش می‌شود (نام + مسیر دقیق + سطح خطر + دلیل).
- تنها فایلی که برنامه پاک می‌کند کپی موقت خودش در کش است (هنگام تحلیل APK انتخاب‌شده با فایل‌پیکر).

## ساخت APK با GitHub
1. یک مخزن جدید به نام `my-antivirus` در GitHub بسازید.
2. در پوشه‌ی پروژه:
   ```
   git init
   git add .
   git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/USERNAME/my-antivirus.git
   git push -u origin main
   ```
3. در تب **Actions** منتظر پایان workflow با نام *Build APK* بمانید.
4. از انتهای صفحه‌ی همان اجرا، فایل **my-antivirus-apk** را دانلود کنید؛ داخلش `my-antivirus.apk` است.

APK با کلید debug امضا می‌شود و مستقیم روی گوشی نصب می‌شود (نصب از منابع ناشناس را فعال کنید).

## بانک ویروس
- در اولین اجرا از `app/src/main/assets/signatures.json` پر می‌شود (فقط فایل تست EICAR).
- فایل `signatures/signatures.json` را با امضاهای واقعی خودتان کامل کنید، در GitHub push کنید و
  آدرس raw آن را در صفحه‌ی «بانک ویروس» برنامه وارد کنید.
- انواع امضا: `sha256` (هش فایل)، `package` (نام بسته)، `hex` و `pattern` (الگوی بایتی/متنی، حداقل ۸ بایت).

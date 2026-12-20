# راه‌اندازی سایت یلدای برق – نسخه کامل

مخزن جدید پیشنهادشده: `yalda-ee-1405-final` (عمداً نامی متفاوت از مخزن قبلی).

## محتویات
- `index.html`: طراحی اصلی پاکت، نامه شورا، فال و فانوس‌ها با همان فونت و عناصر تصویری فایل مرجع
- `yalda.m4a`: موسیقی ارسالی
- `firebase-config.js`: تنها فایل قابل تنظیم پس از ساخت Firebase
- `firestore.rules`: قوانین امنیتی پایگاه داده؛ در سایت اجرا نمی‌شود و باید در Firebase Console قرار بگیرد.

## ۱. ساخت Firebase رایگان
1. https://console.firebase.google.com را باز و **Add project** بزن.
2. نامی مثل `yalda-ee-1405` انتخاب کن؛ Analytics اختیاری و بهتر است خاموش باشد.
3. حتماً پروژه روی **Spark (No cost)** بماند؛ **Blaze/Billing** را فعال نکن.
4. روی آیکون Web (`</>`) و Register app بزن. برای Firebase Hosting تیک نزن.
5. در Project settings > General > Your apps، مقادیر `firebaseConfig` را بردار.
6. `firebase-config.js` را با Notepad یا VS Code باز کن؛ `apiKey`, `authDomain`, `projectId`, `appId` را از آنجا کپی کن. دقت کن کوتیشن‌ها بمانند.
7. داخل Firebase از Build > Authentication > Get started > Sign-in method، **Anonymous** را Enable و Save کن.
8. از Build > Firestore Database > Create database، **Standard** و حالت Production / Locked انتخاب کن. به هیچ‌وجه Test mode برای انتشار عمومی انتخاب نکن. محل دیتابیس را مناسب خودت انتخاب کن.
9. در Firestore > Rules، **تمام متن** `firestore.rules` را کپی، جایگزین متن قبلی و **Publish** کن.

## ۲. انتشار در GitHub Pages
1. در https://github.com/new یک مخزن Public به نام `yalda-ee-1405-final` ایجاد کن.
2. وارد مخزن > Add file > Upload files شو؛ `index.html`, `yalda.m4a`, `firebase-config.js` را از پوشهٔ پروژه انتخاب کن. `firestore.rules` و README را هم برای مستندسازی می‌توان آپلود کرد.
3. حتماً فایل در ریشهٔ مخزن **دقیقاً** `index.html` باشد؛ نه `index (1).html`.
4. Commit changes را بزن.
5. Settings > Pages > Source: Deploy from a branch > Branch: main > /(root) > Save.
6. انتشار را در Actions بررسی کن. آدرس سایت:
   https://eeshora.github.io/yalda-ee-1405-final/
7. اگر Firebase Authentication اخطار دامنه داد، در Authentication > Settings > Authorized domains، دامنه `eeshora.github.io` را اضافه کن.

## ۳. آزمایش
- دکمه موسیقی پخش/مکث و پاکت را امتحان کن.
- فال اول و دکمه فال تازه را تست کن؛ اگر گنجور در دسترس نبود، سایت به نسخه پشتیبان می‌رود.
- در مرورگر A یک جمله آزمایشی ثبت کن و در مرورگر B (Private/Incognito) آسمون بچه‌ها را باز کن. آن فانوس باید قابل خواندن باشد.
- پس از تست، از Firebase Console > Firestore > Data پیام آزمایشی را در صورت تمایل دستی حذف کن.
- Firestore Free محدودیت دارد. در پلن Spark پرداخت خودکار فعال نمی‌شود، اما در صورت عبور از سهمیه ممکن است سرویس موقتاً محدود شود.

## نکات مهم
- در Firebase، هر حساب ناشناس تنها یک ستاره ثبت می‌کند. باز کردن در مرورگر متفاوت ممکن است حساب تازه ایجاد کند و این ضداسپم کامل نیست.
- در این نسخه پیام‌ها **بلافاصله عمومی** می‌شوند؛ حذف موارد نامناسب را باید مدیر دستی از Firestore Data انجام دهد. برای نظارت قبل از انتشار نیاز به طراحی بیشتر داریم.
- `firebase-config.js` شامل پیکربندی عمومی برنامه است؛ **هرگز کلید ادمین، Service account JSON یا رمز شخصی** را داخل مخزن عمومی نگذار.
- فایل `firestore.rules` اگر در GitHub آپلود شود خودبه‌خود روی Firebase اعمال **نمی‌شود**؛ باید جداگانه Publish شود.
- موسیقی ارسال‌شده را تنها در صورتی به‌صورت عمومی منتشر کن که مجوز استفاده و انتشار آن را داشته باشی.

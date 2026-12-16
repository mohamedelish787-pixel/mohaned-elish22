ELISH TECH — موقع الصفحة الواحدة (ستاتيك، من غير build)

الملفات:
  index.html   الصفحة كاملة
  styles.css   التنسيق
  favicon.svg  أيقونة التاب

مهم قبل الرفع:
  الريبو mohaned-elish22 جذره فيه دلوقتي صفحة Elish OCR Pro باسم index.html.
  لو رفعت الملف ده في الجذر، صفحة البرنامج هتتغيّر.

الطريقة الآمنة (مقترحة): ارفع الملفات في فولدر اسمه academy
  1) في GitHub: Add file > Create new file، واكتب الاسم: academy/index.html
     (أو Upload files وانت جوه فولدر academy).
  2) نفس الحاجة لـ academy/styles.css و academy/favicon.svg.
  3) الموقع يفتح على: https://mohamedelish787-pixel.github.io/mohaned-elish22/academy/

الطريقة التانية (لو عايز الأكاديمية تبقى الصفحة الرئيسية):
  1) غيّر اسم صفحة البرنامج القديمة من index.html لـ ocr.html.
  2) ارفع الملفات الثلاثة في الجذر.
  3) بعد كده غيّر لينك «صفحة البرنامج» جوه index.html من
     https://mohamedelish787-pixel.github.io/mohaned-elish22/
     إلى https://mohamedelish787-pixel.github.io/mohaned-elish22/ocr.html

تعديل المحتوى:
  - كل أكاديمية كارت جوه <article class="card academy"> في index.html.
  - المكتبات في قسم id="libraries"، والأدوات في id="tools".
  - الألوان في أول styles.css جوه :root.

ملاحظات تقنية:
  - مفيش React ولا npm ولا build. الصفحة بتفتح بالدبل كليك على index.html كمان.
  - خط Cairo بيتحمّل من Google Fonts، ولو مفيش نت بيفتح بخط النظام.

تحديث v3:
  - قسم جديد id="sources" «مصادر مجانية» بعد المكتبات: ٨ كروت لمصادر رسمية مجانية
    (Microsoft Learn، كورسات جوجل، دروس أدوبي، YouTube for Creators، OpenAI Academy،
    أكاديمية خان بالعربي، مهارة تك، إدراك)، وجواه قسم فرعي «شغلي المجاني» فيه القناة
    وصفحة برنامج OCR Pro.
  - قسم «أدوات ELISH AI» فيه ٤ كروت للـGPTs (Design Studio / Kids / Certificates / Photo)،
    وزرار «اطلب» بيوصل لقسم التواصل في نفس الصفحة (مفيش لينك خارجي للـGPTs).
  - أي لينك جديد يتضاف في <ul class="source-links"> جوه الكارت، والألوان زي ما هي.

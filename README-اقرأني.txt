كيف تضيف خبراً جديداً:
1) انسخ الملف TEMPLATE-article.html وسمّه article-8.html (ثم 9 وهكذا).
2) افتحه في Notepad أو VS Code وغيّر: العنوان، القسم، الوقت، الفقرات.
3) في index.html أضف بطاقة جديدة داخل <section class="grid" id="list"> بنسخ أي بطاقة <article class="card"> وتغيير العنوان والرابط والقسم.
4) أضف رابط الخبر الجديد في sitemap.xml.
5) ارفع المجلد كله على Cloudflare Pages مرة أخرى.

قبل النشر:
- غيّر benimaruo.github.io في sitemap.xml و robots.txt إلى رابط موقعك الفعلي.
- غيّر info@example.com في contact.html إلى بريدك.
- عدّل صفحة من نحن بأسماء فريقك، واستبدل الأخبار التجريبية بأخبار حقيقية.

إضافة صورة لخبر:
1) ضع الصورة في مجلد images (بحجم صغير، أقل من 200 كيلوبايت).
2) في ملف الخبر ضع السطر: <img src="images/اسم-الصورة.jpg" alt="وصف الصورة" loading="lazy">
3) استخدم صوراً تملك حقوقها أو من مواقع مجانية مثل Unsplash أو Pexels، ولا تنسخ صور مواقع أخرى.

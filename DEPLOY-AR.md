# دليل النشر على GitHub Pages

طريقة تخلي البورتفوليو **لايف** ومتاح للكل عبر رابط مجاني.

## الطريقة الأسهل (من المتصفح)

1. سوّي حساب على https://github.com إذا ما عندك.
2. اضغط **New repository** وسمّه بالضبط:
   ```
   USERNAME.github.io
   ```
   (بدّل `USERNAME` باسم حسابك في GitHub — مثلاً `fahadalhanbot`)
3. افتح المستودع → **Add file → Upload files**، وارفع كل محتويات مجلد `portfolio`:
   - `index.html`
   - `fahad-portrait.jpg`
   - `Fahad-Al-Hanbot-CV.pdf`
   - `Fahad-Al-Hanbot-CV.docx`
   - `README.md`
4. اضغط **Commit changes**.
5. روح **Settings → Pages** وتأكد أن المصدر **Deploy from a branch** والفرع `main`.
6. انتظر دقيقة، وموقعك يصير شغّال على:
   ```
   https://USERNAME.github.io
   ```

## ملاحظات مهمة

- **اسم المستخدم في الروابط**: داخل `index.html` والسيفي مكتوب `github.com/fahadalhanbot-jpg`. إذا اسم حسابك مختلف، استبدله. (ابحث عن `fahadalhanbot` وبدّله باسمك)
- **رابط مشروع العملات**: البورتفوليو يشير إلى `github.com/fahadalhanbot-jpg/crypto-market-data-pipeline`. سوّي مستودع بهذا الاسم وحط فيه ملف `README.md` الجاهز اللي أعطيتك إياه + ملف workflow من n8n.
- **تحديث السيفي**: إذا عدّلت السيفي لاحقاً، ارفع نسخة PDF بنفس الاسم `Fahad-Al-Hanbot-CV.pdf` عشان زر التحميل يبقى شغّال.

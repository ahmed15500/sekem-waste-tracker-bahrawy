# متتبع مخلفات مجتمع سيكم | SEKEM Community Waste Tracker

تطبيق ويب للطلاب: جولة 24 نقطة تجميع مخلفات — صورة مباشرة + موقع GPS + وقت + تقييم لكل نقطة،
وإرسال في الخلفية لجوجل فورم (الطالب لا يرى الفورم أبدًا)، وفي النهاية تقرير PDF ومشاركة واتساب.

Student web app: a 24-point waste-collection round — live photo + GPS + timestamp + rating
per point, submitted in the background to a Google Form (students never see the form),
ending with a PDF report shared to WhatsApp.

## الاستخدام | How it works
1. الطالب يسجّل دخول Google بإيميل الجامعة (@hu.edu.eg) في نفس المتصفح — الفورم مقيد بإيميلات HU
   ويسجّل الإيميل الموثّق مع كل استجابة. | Student signs in to Google with the university
   email in the same browser — the form is restricted to HU emails and records the verified
   email with every response.
2. يدخل اسمه وإيميله الجامعي والرقم الجامعي ويبدأ الجولة. | Enters name, university email
   and university ID, starts the round.
3. لكل نقطة: تفعيل الموقع + التقاط صورة بالكاميرا، ثم التقييم
   (ممتاز | Excellent، جيد | Good، مقبول | Acceptable، سيء | Bad) وحفظ —
   تُرسل النقطة فورًا للفورم في الخلفية (استجابة واحدة لكل نقطة).
   Per point: enable location + capture a camera photo, rate it, save — the point is
   submitted to the form immediately in the background (one response per point).
4. بعد 24/24: معاينة التقرير، حفظ PDF (ملخص + جدول + صفحات صور)، ومشاركة واتساب.
   After 24/24: report preview, save PDF (summary + table + photo pages), WhatsApp share.

## ملاحظات | Notes
- الصورة نفسها لا تُرفع للفورم (قاعدة جوجل للنماذج الخارجية) — الفورم يستقبل اسم ملفها
  ووقتها وموقعها وتقييمها، والصورة تكون في تقرير الـ PDF.
  The photo file itself is not uploaded to the form (Google restriction) — the form receives
  its file name, timestamp, GPS and rating; the photo lives in the PDF report.
- لازم HTTPS عشان الكاميرا والموقع يشتغلوا على الموبايل. | HTTPS required for camera + GPS.
- البيانات بتتحفظ على الجهاز (localStorage + IndexedDB للصور) — تحديث الصفحة في نص الجولة
  مبيضيّعش حاجة، والإرسال الفاشل بيُعاد تلقائيًا عند رجوع النت.
  Data persists on-device; a mid-round refresh loses nothing, failed submissions auto-retry.
- ربط الفورم في `FORM_CONFIG` أعلى السكربت في `index.html`.
  Form wiring lives in `FORM_CONFIG` at the top of the script in `index.html`.

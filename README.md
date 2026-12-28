# فيرا الذهبي 3.4 | Veyra

برنامج مجاني لتنزيل الفيديو والصوت على لينكس بواجهة عربية وبدون إعلانات. اختر الجودة ومجلد الحفظ من نافذة البرنامج.

**[تنزيل فيرا الذهبي لنظام لينكس](https://github.com/hamdihajiali3-cell/Veyra/releases/download/v3.4.0/Veyra-Desktop-3.4.deb)** · [ملف التحقق SHA-256](https://github.com/hamdihajiali3-cell/Veyra/releases/download/v3.4.0/Veyra-Desktop-3.4.sha256) · [تفاصيل الإصدار](https://github.com/hamdihajiali3-cell/Veyra/releases/tag/v3.4.0)

## التثبيت والتحديث

أغلق البرنامج بعد انتهاء التنزيلات. نزّل الحزمة وملف التحقق إلى نفس المجلد ثم افتح الطرفية فيه ونفّذ

```bash
sha256sum -c Veyra-Desktop-3.4.sha256 && sudo apt install ./Veyra-Desktop-3.4.deb
```

افتح **Veyra Desktop** من قائمة التطبيقات. تحتاج الحزمة إلى نظام يدعم APT وNode.js 22 أو أحدث وPython 3.10 أو أحدث. يتولى APT تثبيت المتطلبات المتاحة في مستودعات نظامك.

## استخدام البرنامج

- الصق رابط فيديو مدعوم واختر MP4 حتى 8K حسب المصدر، أو MP3 حتى 320 كيلوبت بالثانية.
- لحفظ ملف فيديو بصيغته الأصلية، الصق رابط HTTPS مباشرًا. لاختيار ملف متاح من صفحة Internet Archive اضغط «ملفات الفيلم».
- اختر مجلد الحفظ واضغط «بدء التنزيل». استخدم فقط المحتوى المصرّح لك بتنزيله. قد تتطلب بعض المنصات تحققاً أو تقيّد التنزيل.
- يحتاج فحص ClamAV إلى قاعدة توقيعات محدّثة. يفحص البرنامج الملفات من 2 GiB على أجزاء، وقد يفوّت ذلك بعض التهديدات.
- مساعد الجودة المحلي اختياري. نموذج Ollama منفصل عن الحزمة.

## أندرويد

[تنزيل أندرويد 2.1 التجريبي](https://github.com/hamdihajiali3-cell/Veyra/releases/download/v2.1.0-beta/Veyra-2.1.apk) لأجهزة ARM64 بنظام Android 11 أو أحدث. الإصدار 3.4 مخصّص للينكس فقط.

## المكوّنات

[yt-dlp](https://github.com/yt-dlp/yt-dlp) · [FFmpeg](https://ffmpeg.org/) · [ClamAV](https://www.clamav.net/) · [Ollama](https://ollama.com/)

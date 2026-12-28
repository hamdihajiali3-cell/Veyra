# Veyra 2.1 Beta

تنزيل وسائط يوتيوب المصرح بها بواجهة عربية مجانية، بلا إعلانات أو حساب داخل التطبيق.

| النظام | التحميل المباشر |
| --- | --- |
| Android 11+ · ARM64 | [Veyra-2.1.apk](https://github.com/hamdihajiali3-cell/Veyra/releases/download/v2.1.0-beta/Veyra-2.1.apk) |
| Linux | [Veyra-Linux-2.1.zip](https://github.com/hamdihajiali3-cell/Veyra/releases/download/v2.1.0-beta/Veyra-Linux-2.1.zip) |

[SHA256SUMS.txt](https://github.com/hamdihajiali3-cell/Veyra/releases/download/v2.1.0-beta/SHA256SUMS.txt) · [Release notes](../../releases/tag/v2.1.0-beta)

## التشغيل

على أندرويد افتح ملف APK واترك التطبيق مفتوحاً أثناء التحميل. ستجد الملفات في Download/Veyra.

على لينكس فك الضغط وافتح الطرفية داخل مجلد Veyra وشغّل `bash start.sh`. يلزم Node.js 22+ وPython 3.10+ وFFmpeg وffprobe ومتصفح. يُحفظ الناتج في Downloads/Veyra. لتشغيل الاختبارات المحلية استخدم `node test.mjs`.

## حدود التجربة

- MP4 حتى 8K حسب المصدر والتوافق أو MP3 حتى 320 kbps. التحويل لا يرفع جودة المصدر.
- فحص ClamAV على لينكس يحتاج تثبيتاً وقاعدة تواقيع محدّثة. أندرويد يتحقق من نوع الوسائط فقط.
- اقتراح الجودة يعمل بكلمات مفتاحية. يمكن ربط نسخة لينكس بنموذج نصي محلي عبر Ollama. لا تتضمن الحزم أوزان نموذج.
- لم تُختبر هذه النسخة على جهاز أندرويد فعلي أو بتنزيل مباشر من يوتيوب. استخدمها فقط لمحتوى تملك حق تنزيله.

## Components

[yt-dlp](https://github.com/yt-dlp/yt-dlp) · [FFmpeg](https://ffmpeg.org/) · [youtubedl-android](https://github.com/yausername/youtubedl-android)

Use the APK or Linux ZIP above. GitHub's automatic source archives are not installation packages.

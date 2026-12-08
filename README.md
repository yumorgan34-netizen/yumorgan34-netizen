<div dir="rtl">

# مرحبًا، أنا رياض 👋

أنا **رياض**، مترجم ألعاب ومهندس أدوات تعريب. أُعرّب ألعاب Steam إلى العربية: الواجهة، الحوار،
الأسماء، والخطوط، ثم أُعيد بناء ما يعرضه المحرك فعلًا لا ما يعرضه ملف الترجمة فقط.

**العلامة:** The Missing Level — *ألعبني بالعربي* · **يوتيوب:** https://www.youtube.com/@TheMissingLevel
أعمل على Windows وSteam، وأبدأ دائمًا من نسخة من اللعبة لا من مجلد اللعبة نفسه.

درست علوم الحاسب وتخرّجت جامعيًا، وأشتغل على الحدّ الذي يلتقي فيه **الترجمة** بـ**الهندسة العكسية**
و**الخطوط العربية** و**أدوات البناء**. اللعبة التي لا يقبلها محرّكها بالعربية ليست لعبة معرَّبة،
ولو كان ملف الترجمة مكتملًا.

<!-- اختياري: أضف اسم الجامعة وسنة التخرج هنا ليظهرا في السطر أعلاه -->

---

## 🚀 المشروع الأساسي

### UGLA — منظومة تعريب ألعاب Steam إلى العربية

`UGLA` ليست مجموعة ترجمات، بل **مصنع تعريبات**: عقد ثابت، وقاعدة معرفة لكل محرّك، وبوابات آلية
تحجب النشر، ومثبّت يتحقق قبل أن يكتب بايتًا واحدًا.

بدأت من مشكلة واحدة: الترجمة الجيدة تصل إلى اللعبة مقطّعة أو مبتورة أو بمربّعات فارغة،
لأن أحدًا لم يقس ما يعرضه المحرك. فصار القياس بوابةً لا رأيًا.

ما تنجزه المنظومة اليوم:

- جرد شامل لكل حقل نصي في اللعبة، لا قائمة أصناف مختارة
- تعريب محركات مختلفة: Unity (Mono وIL2CPP)، Unreal (`.pak` وIoStore)، Ren'Py، Electron، Tauri/WebView2
- خطوط عربية مضمّنة مع فحص تغطية المحارف المستخدمة قبل البناء
- قياس ملاءمة النص لصندوقه الحقيقي داخل المحرك (TMP وغيره)
- حماية العناصر المحروسة: `{name}`، `%s`، وسوم HTML/TMP — عددًا ونوعًا
- بوابات نبرة وأسلوب ومصطلح وجودة وتغطية، لكل بوابة اختبار يثبت أنها ترفض الخطأ
- مثبّت يحفظ نسخة احتياطية، يقارن SHA-256 قبل وبعد كل ملف، ويستعيد عند أي فشل
- تصنيف ملفات التعريب بعد كل تحديث من Steam: سليم · مُرقَّع · مُحدَّث · مفقود

`C#` · `C++` · `Python` · `Rust` · `PowerShell` · `Reverse Engineering` · `Arabic Typography`

> لا يُوزَّع أي أصل من أصول الألعاب، ولا نسخة كاملة منها، ولا يُتجاوز أي حماية تقنية.
> ما يُوزَّع فرق التعريب فقط، ويُطبَّق على نسخة اللعبة التي يملكها اللاعب.

---

## 🛠 أعمل عليه الآن

### تعريب This War of Mine

لعبة ليست نصًّا فقط: واجهة، وأشياء، وأوصاف، وقوائم تُبنى وقت التشغيل.
أعمل على طبقة الواجهة والأشياء، وأُثبت كل سطح عرض بالجرد قبل أن أعدّه منجزًا.

### UGLA v3 — العقد والأدوات

إعادة بناء أدوات الفحص على أساس واحد (`ugla_core`)، وتحويل كل عيب ظهر مرة واحدة إلى اختبار
يفشل بدونه. الدرس الذي لا اختبار له يبقى مشكلة مفتوحة، لا ذكرى في محادثة.

`Python` · `ugla_core` · `Unity` · `Unreal` · `Windows`

---

## 🌍 التعريب

أشتغل على الأجزاء التي تتقاطع فيها اللغة مع الأنظمة منخفضة المستوى، لأن أغلب مشاكل التعريب
العربي تُولد هناك لا في المعجم.

ما أتعامل معه بانتظام:

- هندسة عكسية لملفات الألعاب وحاوياتها، وتحديد ما يقرأه المحرك فعلًا
- استخراج النصوص من ملفات ثنائية وتسلسلها إلى وحدات قابلة للترجمة
- الترقيع الثابت: لا حقن وقت تشغيل، ولا إدخال اصطناعي، ولا سرقة تركيز
- الخطوط: تغطية المحارف، التشكيل، اتجاه النص، والالتفاف داخل صندوق حقيقي
- سلامة الحفظات: لا كتابة فيها، ولا في الريجستري، ولا خارج نطاق معلن
- بناء المثبّتات وبصمات التحقق والاستعادة
- الفصحى من الإنجليزية بالمعنى، بلا إضافة ولا حذف

### المعايير

- كل تعريب يُسلَّم بحزمة ومثبّت، ولا يُنشر قبل تجربة التثبيت والإزالة والاستعادة
- لا ادعاء اكتمال بلا تغطية مثبتة من مسار العرض
- ما لا يُقاس لا يُدَّعى: الرقم قبل الحكم

---

## 📂 أعمال مختارة

### [Roboquest](https://store.steampowered.com/app/692890/) — 692890

تعريب لعبة أكشن سريعة الإيقاع تحتاج نصوصًا قصيرة تُقرأ في لمح البصر، مع ضغط صندوق العرض.
`Unity` · `حوار وقت القتال` · `ملاءمة صناديق`

### [This War of Mine](https://store.steampowered.com/app/282070/) — 282070

تعريب الواجهة والأشياء: أسماء وأوصاف وقوائم تُبنى وقت التشغيل، لا نصوص ثابتة فقط.
`Unity` · `واجهة` · `مثبّت مستقل`

### [BALL x PIT](https://store.steampowered.com/app/2062430/) — 2062430

تعريب لعبة تُعرض فيها الأسماء والأوصاف في مساحات ضيّقة أثناء اللعب.
`Unity` · `أسماء` · `أوصاف`

### [Curse of Resthaven](https://store.steampowered.com/app/3796150/) — 3796150

أكبر حمولة عملت عليها، ونقطة تحوّل في طريقة الجرد: التغطية تُثبت من كل حقل، لا من فئات مختارة.
`Unity IL2CPP` · `جرد شامل`

### [Rebirth 2](https://store.steampowered.com/app/3816120/) — 3816120

واجهة عبر TextMeshPro: الالتفاف يُقاس بصندوق TMP الحقيقي، لا بتقدير بصري.
`Unity TMP` · `خطوط` · `RTL`

### [Milki Delivery](https://store.steampowered.com/app/4259360/) — 4259360

جرد تضاعف 4.4 مرات حين صار شاملًا، وكشف 106 نصوص عرض غير مترجمة في حزمة كانت موصوفة بالاكتمال.
`Unity` · `الجرد الشامل`

### [STARCULT: Twisted Age](https://store.steampowered.com/app/4517570/) — 4517570

`Ren'Py`

### [Love Is All Around](https://store.steampowered.com/app/2322560/) — 2322560

`YuoGame`

وسواها: Ladies' School Prince · Magical Princess · Five Hearts Under One Roof (S1 وS2) ·
Love In Summer · The Fame Game II · A Game About Digging A Hole Together

الحزم في صفحة **Releases** في [مستودع التعريبات](https://github.com/yumorgan34-netizen/UGLA-Ta3ribat)،
وكل حزمة تحوي دليل تثبيت وبيان بصمات SHA-256 لكل ملف.

---

## 💻 التقنيات

### اللغات

`C#` · `C++` · `Python` · `Rust` · `PowerShell` · `JavaScript`

### المحركات والحاويات

`Unity (Mono / IL2CPP)` · `Unreal (pak / IoStore)` · `Ren'Py` · `Electron (asar)` · `Tauri / WebView2`

### الأنظمة والتعريب

`Reverse Engineering` · `Binary Patching` · `Arabic Typography` · `TMP / RTL` · `SHA-256 Verification` · `Windows` · `Steam`

### الأدوات

`Git` · `GitHub` · `.NET` · `Python Tooling` · `Pillow` · `Steamworks` · `Windows CMD / PowerShell`

---

## 📍 عنّي

- 📍 Windows / Steam — التعريب العربي للألعاب
- 🎓 خريج جامعي — علوم الحاسب
- 🌍 مترجم ألعاب: فصحى من الإنجليزية، بالمعنى، بلا زيادة ولا نقصان
- 🔧 مهتم بالمحركات، والخطوط العربية، وهندسة عكسية لملفات الألعاب
- 🎬 أُنشر على يوتيوب: [@TheMissingLevel](https://www.youtube.com/@TheMissingLevel)
- 💬 النقاش والملاحظات: Issues في المستودعات
- 🤲 الحمد لله

</div>

---

## English

I'm **Riyad**, a game localization specialist and localization-tooling engineer.
I localize Steam games into Arabic — UI, dialogue, names and fonts — and rebuild what the
engine actually displays, not just what the translation file contains.

I studied computer science and graduated with a BSc. My work sits where **translation** meets
**reverse engineering**, **Arabic typography** and **build tooling**. I build UGLA, a
localization pipeline with automated gates (tone, style, glossary, quality, coverage, glyph
coverage, text fit, package integrity), engine knowledge for Unity, Unreal, Ren'Py, Electron
and Tauri/WebView2, and verifier-based installers that back up, check SHA-256 and restore on
failure.

**Brand:** The Missing Level — *play it in Arabic* · **YouTube:** [@TheMissingLevel](https://www.youtube.com/@TheMissingLevel)

`C#` · `C++` · `Python` · `Rust` · `Reverse Engineering` · `Arabic Typography`

No original game assets are distributed. Packs carry only the localization diff and apply to
a copy of the game the player owns. Game names and assets belong to their respective owners.

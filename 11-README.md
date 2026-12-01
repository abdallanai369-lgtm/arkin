# أركين (Arkin) — من TITAN Digital — نموذج تجريبي

اكتب كلمة واحدة، اختر (موقع / تطبيق / لعبة 2D / لعبة 3D)، واحصل على مشروع HTML شغال تعاينه وتنزّله.

الرابط: https://abdallanai369-lgtm.github.io/arkin/

## حقيقي vs محدود

**شغال:**
- وضع القوالب: توليد من قوالب داخل المتصفح بدون مفاتيح.
- وضع الذكاء الاصطناعي: بمفتاح API الخاص بك (OpenRouter كمفتاح موحّد، أو OpenAI / Anthropic / Gemini / Groq / عنوان مخصص). النداء يخرج من متصفحك مباشرة للمزوّد.
- تبديل تلقائي: سلسلة نماذج بالترتيب. لو نموذج فشل أو وصل للحد ينتقل للتالي، ويظهر أي نموذج أجاب.
- محرك أركين 3D: محرك ويب صغير فوق three.js (WebGL) بدقة عرض Auto / 1080p / 1440p / 4K، فيزياء مبسطة، وقالبين.

**حدود صريحة:**
- أركين ليس نموذج ذكاء اصطناعي. هو واجهة تستدعي النموذج الذي تختاره.
- المفتاح يُحفظ في متصفحك فقط. أي شخص أو إضافة تصل لمتصفحك قد تقرأه، فاستخدم مفتاحًا بحد صرف صغير.
- المحرك محرك ويب صغير وليس بديلًا ليونيتي. 4K خيار دقة عرض والأداء حسب الجهاز.
- شاشات الحساب والمحادثة ولوحة التحكم والخطط نماذج عرض وأرقامها توضيحية.
- OpenRouter: النماذج المجانية لها حدود (حسب صفحة الحدود الرسمية: 20 طلب في الدقيقة و50 يوميًا، وترتفع إلى 1000 يوميًا بعد شراء رصيد 10 دولار أو أكثر).

## تحديث (v0.2) — اللي اتضاف وبصراحة حدوده

- **محرك أركين v0.2** (محرك ويب صغير فوق three.js، مش Unity): أصوات بسيطة (WebAudio) مع زر كتم، جزيئات، شاشة نهاية بزر إعادة، أفضل نتيجة محفوظة في المتصفح، إيقاف مؤقت (P)، عدو يطارد اللاعب، ومنصات متحركة بتشيل اللاعب.
- **5 قوالب 3D**: جامع نجوم، منصات، مطاردة (اهرب من الكرة الحمراء)، وبرج بمنصات متحركة. «نسخة تانية» بتلف بينهم.
- **وضع الذكاء الاصطناعي**: لو الكود المتولّد طلّع خطأ في المعاينة، أركين يحاول يصلّحه تلقائيًا مرة واحدة بنفس سلسلة النماذج، ويعرض الخطأ لو فشل.
- **التعديل بالكلام**، **النشر برابط** (بـ GitHub token بتاعك)، و**قوالب مصرية** (عيادة، مطعم، ورشة، محل).
- حدود: جودة التوليد بتعتمد على النموذج اللي بتختاره ومفتاحك. التوليد الحقيقي والنشر الحقيقي لسه مش متجربين بمفاتيح فعلية. 4K خيار عرض بيعتمد على الجهاز.

## تحديث (v0.3) — صور للألعاب ثلاثية الأبعاد

- **لوحة صور** (بتظهر لنوع «لعبة 3D» بس): ضيف صورة من رابط أو ارفعها من جهازك، واختار دورها (خلفية أو صورة اللاعب). بتتضمّن جوه ملف اللعبة المتولّد.
- **المحرك بيقرأ الصور**: خلفية أو ملصق على مجسّم أو سبرايت. لو الموقع مانع التحميل من المتصفح (CORS) بيظهر تحذير واضح وبنستخدم بديل (خلفية CSS للخلفية، لون للمجسّم). لو الرابط مش شغال بيظهر خطأ بدل ما يبوّظ اللعبة.
- **تحذير تراخيص في الواجهة**: فيه تنبيه إن مش كل الصور على النت مسموح استخدامها، وبيقترح مصادر مجانية (Unsplash / Pexels / Pixabay / Kenney / OpenGameArt / OpenClipart). مسؤولية الترخيص على المستخدم.
- الرفع بينزلّ الصورة لمقاس معقول (1600px للخلفية، 512px للاعب) وبحد أقصى 8MB.
- حدود: روابط كتير على النت بتمنع CORS فهتشتغل كخلفية عادية مش نسيج 3D؛ الرفع من الجهاز هو المضمون دايمًا.

## تحديث (v0.4) — ألعاب بأشكال وشخصيات مش مجرد كرة

- **شخصيات متعددة الأجزاء**: روبوت، عربية، صاروخ، قطة، شبح، كرة. كل لعبة بتاخد شخصية ولون مختلف. وكلها مبنية بالكود (بدون ملفات صور).
- **مجسّمات وجمع**: عملة، جوهرة، كريستال. **ديكور**: شجر، بيوت، أعمدة، صخور، سحاب (الشجر والبيوت والصخور صلبة). **سماء متدرجة**.
- **قالب جديد (5)**: مستويات متصاعدة، 3 محاولات، أعداء بأشكال مختلفة بتزيد كل مستوى، وأفضل نتيجة محفوظة.
- **صورتك كشخصية**: لو رفعت صورة بدور «اللاعب» بتحل محل المجسّم كملصق (sprite).
- **أزرار لمس ظاهرة** على الموبايل: عصا تحريك وزر قفز.
- **وضع الذكاء الاصطناعي**: التعليمات اتحدثت عشان النموذج يعرف يستخدم الشخصيات والمجسّمات الجديدة.
- حدود صريحة: الأشكال مبنية من مجسّمات بسيطة (low-poly) مش موديلات احترافية. استيراد موديلات 3D جاهزة (glb) لسه مش موجود. صورة اللاعب بتظهر كملصق مسطح. اختبرت التوليد بالقوالب والعرض في متصفح Chrome، وزرّا اللمس ما اتجربوش على موبايل حقيقي. وضع الذكاء الاصطناعي بالمفاتيح الحقيقية لسه مش متجرّب.

## v0.5 (الجديد)
- تقدر ترفع صور للعدو وللعملة/النجمة (مش بس اللاعب والخلفية): من صندوق الصور اختار «العدو» أو «العملة/النجمة».
- الصورة بتظهر كملصق (sprite) مسطح يواجه الكاميرا، مش نموذج 3D.
- اتجرّب بصور تجريبية في قالب النجوم وقالب المستويات؛ مش متجرّب على موبايل حقيقي.

## Engine v0.6

New in v0.6 (each item has an automated headless-Chrome check, 390px phone viewport):

- **GLB 3D model import** for player, enemy and coin (builder: file picker, drag and drop, 6MB limit, header check). Models are auto-scaled and keep their first animation.
- **New game: Levels (6 levels, up to 10)** with checkpoints, hearts, crumbling and moving platforms, spikes, patrolling enemies (stomp them), bounce pads, stars rating, level select, saved progress.
- **Better controls**: smooth acceleration, coyote time, jump buffer, variable jump height, double jump (option), dash (option), squash and stretch, landing dust.
- **Mobile**: floating joystick, multi-touch jump, third-finger dash, haptics, compact HUD, safe-area insets, zoom lock, portrait camera, pause when tab hidden, auto resolution drop on slow phones.
- **Settings panel**: volume, music (procedural), shadows, reduced motion, stick sensitivity, quality, fullscreen, screenshot, help (H), restart (R), levels (M). Gamepad support.
- **Safety nets**: loading screen, runtime error overlay, velocity clamp, shadow light follows the player.
- **Builder options**: pick the game type, difficulty, number of levels, double jump, dash, music; paste an image from the clipboard.

Known limits: GLB uses the first animation only; no physics collision from model shapes (a box body is used); not tested on a real phone or with a real gamepad; the test bot clears 5 of 6 generated levels (level 5 for the test word is not verified).

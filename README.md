# 🚤 سباق القوارب – Boat Racing

لعبة سباق قوارب سريعة من فوق (top-down) على أنهار فيروزية، بالعربي وباللهجة المصرية. قاربك الأحمر رقم ٧ ضد ٣ منافسين **ذكاء اصطناعي (AI)** موسومين بوضوح — مفيش لعب أونلاين ولا لاعبين وهميين.

> ملحوظة بصراحة: دي إعادة بناء ككود مستقل لفكرة نسخة Muse Space الأصلية عشان تشتغل بره Muse وتترفع على GitHub. الحفظ محلي على الجهاز (`localStorage`)، ومفيش حسابات أو مزامنة. كل الرسومات مرسومة برمجيًا بـCanvas.

## المميزات

- 🌊 **٥ أنهار** بتتفتح واحدة ورا التانية لما تخلّص السباق: نهر البداية، النخيل، الصخور، الغروب، الأسطورة — وكل نهر أطول وأصعب.
- 🤖 **٣ منافسين AI** بسرعات ومسارات مختلفة، ومركزك بيتحسب لحظيًا (١/٤ لحد ٤/٤).
- 🔥 **نيترو** بيزيد لما تعدّي جنب عائق على آخر لحظة (near miss) أو تقفز من منحدر.
- ⚠️ **مخاطر:** صخور 🪨، حطام سفن 🚢، دوّامات 🌀 بتشدّك، ومنحدرات قفز ⬆.
- 🪙 عملات في المية ومكافأة مركز، و**جراج** لتطوير المحرك والهيكل والنيترو، و**ألوان قوارب** بتتشري بالعملات.
- 🏁 شاشة نتائج بترتيب وأزمنة، وأفضل مركز محفوظ لكل نهر.
- 🔊 صوت مولّد بالكود (WebAudio) مع زر كتم، وواجهة عربية RTL.

## التحكم

| الحركة | كمبيوتر | موبايل |
|---|---|---|
| توجيه | الأسهم ◀ ▶ أو A/D | اسحب يمين/شمال أو أزرار الشاشة |
| نيترو | مسافة أو Shift | زر 🔥 |

## التشغيل

افتح `index.html` في المتصفح على طول — ملف واحد مكتمل ذاتيًا، من غير أي مكتبات أو مراجع خارجية. أو انشره على GitHub Pages / Vercel كصفحة ثابتة.

## التقنيات

HTML + CSS + JavaScript + Canvas 2D + WebAudio، من غير أي اعتماديات.

---

## English

**Boat Racing** is a top-down speedboat racing game on turquoise rivers with an Arabic (Egyptian dialect) RTL interface. Your red boat #7 races 3 clearly-labelled **AI** rivals — no online play, no fake players.

- 5 rivers unlocked by finishing races, each longer and harder
- Nitro earned from near misses and ramp jumps
- Hazards: rocks, shipwrecks, whirlpools, jump ramps; coins to collect
- Garage upgrades (engine / hull / nitro) and purchasable boat colours
- Live race position HUD, results table, best place per river
- Procedural WebAudio sound with mute; progress saved in `localStorage`

**Controls:** arrow keys / A,D or drag to steer; Space/Shift or the 🔥 button for nitro.

**Run:** open `index.html` in any browser — a single self-contained file with zero external references, ready for GitHub Pages or Vercel.

**Author:** Kareem Mohamed Fawzy · **License:** MIT

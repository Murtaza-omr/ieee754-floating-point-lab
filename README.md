# مختبر الفاصلة العائمة IEEE 754 والتمثيل الثنائي | IEEE 754 Floating Point & Binary Lab

**المبرمج مرتضى / Programmer Mortada**

🔗 المعاينة / Preview: https://murtaza-omr.github.io/ieee754-floating-point-lab/

## الوصف (عربي)

مختبر حقيقي كامل في المتصفح لتمثيل الأعداد في الحاسوب، بحسابات دقيقة تماماً باستخدام BigInt — لا بيانات وهمية ولا نتائج مكتوبة سلفاً:

- تحويل قيمة عشرية (تقبل `0.1` و`-3.14` و`1e30` و`inf` و`-inf` و`nan`) إلى **float16 / bfloat16 / float32 / float64** بتقريب round-to-nearest-even الحقيقي.
- عرض البتات ملوّنة (إشارة/أس/Mantissa) وقابلة للضغط لقلب أي بت وإعادة الحساب فوراً، مع Hex والقيمة المخزنة الفعلية الدقيقة تماماً، وخطأ التقريب المطلق والنسبي وبوحدة ULP، وULP عند القيمة، و`nextUp`/`nextDown`، والتصنيف (normal/subnormal/zero/inf/nan)، والأس الحقيقي والمنحاز، والـMantissa الضمنية.
- تحويل عكسي من Hex أو بتات مباشرة.
- لوحة تحكم حية في الصدارة: 8 مؤشرات محسوبة فعلياً + مقياس خطأ لوغاريتمي عبر الصيغ + سجل أحداث.
- مقارنة الصيغ الأربع لنفس القيمة في جدول، مع تصدير JSON/CSV ونسخ البتات/Hex.
- عمليات حسابية حقيقية `a op b` بالصيغة المختارة مع الخطأ مقابل الحساب الدقيق وكشف فقدان الدقة (مثل `1e16 + 1`) والإلغاء الكارثي.
- مكمّل اثنين Two's complement بعرض 8/16/32/64 مع المدى وفحص تجاوز الجمع.
- نقطة ثابتة Fixed-point بصيغة Qm.n موقّعة (1+m+n بت) ذهاباً وإياباً مع الخطأ والمدى والدقة.
- ترتيب البايتات Endianness (little/big) لبايتات القيمة الحالية.
- عيّنات جاهزة تُحسب فعلياً عند الضغط (0.1 الشهيرة، أصغر subnormal، أكبر float32، epsilon الآلة…).
- ثنائي اللغة عربي RTL / إنجليزي LTR، مساعد «صابونة AI» داخل المشروع، حفظ آخر حالة في localStorage، يعمل على الهاتف.

## طريقة الاستخدام (عربي)

1. افتح رابط المعاينة أعلاه.
2. أدخل قيمة عشرية في المحوّل الرئيسي واختر الصيغة (float16/bfloat16/float32/float64) — تتحدث لوحة التحكم والبتات والتفاصيل فوراً.
3. اضغط أي بت لقلبه وشاهد القيمة والخطأ وULP يُعاد حسابها، أو استخدم `nextUp`/`nextDown` للتنقل بين القيم المتجاورة.
4. للتحويل العكسي أدخل Hex أو بتات واضغط الزر المناسب.
5. قارن الصيغ الأربع في جدول المقارنة، وصدّر النتيجة JSON أو CSV، أو انسخ البتات/Hex.
6. جرّب قسم العمليات (مثلاً `1e16 + 1` في float64) لرؤية فقدان الدقة، وقسمي مكمّل اثنين وQ والبايتات.
7. اضغط كرة صابونة AI الحمراء لأسئلة عن المشروع وقيمتك الحالية.

## Description (English)

A fully real, in-browser lab for how computers represent numbers, computed exactly with BigInt — no fake data, no pre-written results:

- Convert a decimal value (`0.1`, `-3.14`, `1e30`, `inf`, `-inf`, `nan`) to **float16 / bfloat16 / float32 / float64** with true round-to-nearest-even.
- Colored clickable bits (sign/exponent/mantissa) that flip and recompute instantly, plus hex, the exact stored value, absolute/relative/ULP rounding error, ULP at the value, `nextUp`/`nextDown`, classification (normal/subnormal/zero/inf/nan), true and biased exponent, and the implicit mantissa bit.
- Reverse conversion from hex or raw bits.
- A prominent live dashboard: 8 computed indicators, a log-scale error meter across formats, and an event log.
- Four-format comparison table for the same value, with JSON/CSV export and copy bits/hex.
- Real arithmetic `a op b` in the chosen format with error versus the exact result, detecting precision loss (e.g. `1e16 + 1`) and catastrophic cancellation.
- Two's complement at 8/16/32/64 bits with range and addition-overflow checks.
- Signed fixed-point Qm.n (1+m+n bits) round-trip with error, range and resolution.
- Endianness (little/big) byte view of the current value.
- Preset samples computed live on click (the famous 0.1, smallest subnormal, largest float32, machine epsilon…).
- Fully bilingual Arabic RTL / English LTR, built-in Sabouna AI assistant, last state saved in localStorage, phone-friendly.

## How to use (English)

1. Open the preview link above.
2. Enter a decimal value in the main converter and pick a format — the dashboard, bits and details update instantly.
3. Click any bit to flip it and watch value, error and ULP recompute, or step with `nextUp`/`nextDown`.
4. For reverse conversion, enter hex or bits and press the matching button.
5. Compare all four formats in the table, export JSON/CSV, or copy bits/hex.
6. Try the arithmetic section (e.g. `1e16 + 1` in float64) to see precision loss, plus two's complement, Q and bytes.
7. Tap the red Sabouna AI ball for questions about the project and your current value.

## التواصل / Contact

- المبرمج مرتضى / Programmer Mortada
- إنستغرام / Instagram: [@hd34](https://instagram.com/hd34)
- هاتف / Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

# Phase 11I — موجز تحليلي مؤهّل بالأدلة

**الحالة:** تقرير تركيبي من المخرجات المثبتة للمراحل 11E–11H. لا يثبت اكتمال أحداث ACLED أو توقيت إتاحتها التاريخي، ولا يُعدّ تقييمًا استخباراتيًا أو تنبؤًا جديدًا.

## 1. ملخص النتائج الكمية المثبتة في نسخة ACLED

- نافذة الرصد: **2026-09-19 إلى 2026-10-16**.
- الأحداث المسجلة في أحدث أربعة أسابيع: **2,368.0**، مقابل **1,396.0** في النافذة السابقة؛ تغير وصفي **69.6%**.
- الوفيات المسجلة: **3,697.0**، مقابل **2,302.0**؛ تغير وصفي **60.6%**.
- المكافئ لأربعة أسابيع من متوسط الـ13 أسبوعًا السابق: **1,035.7**، وهو خط أساس وصفي لا يمثل احتمال إنذار.
- الذروة الأسبوعية في النافذة: **846.0** حدثًا، ثم **563.0** في الأسبوع الأخير من المقارنة؛ التغير الوصفي **-33.5%**.

هذه أرقام داخل المصدر المثبت نفسه. المطابقة بين الإجمالي الوطني وبيانات ACLED الموحّدة هي **مطابقة داخلية** وليست تحققًا مستقلًا من اكتمال كل حدث أو وفاة.

## 2. السياق المنشور وتنوع المصدر

- سجل Phase 11E يتضمن أدلة سياقية داخل نافذة الرصد وأدلة لاحقة؛ لا تُدمج الأدوار الزمنية.
- أُدرجت 13 سجلات في الجدول الزمني الموسع. عدد مجموعات المصادر المستقلة/العائلية المسجلة في Phase 11F: **7**.
- نتائج جلب البيانات الوصفية من 14 رابطًا:

| حالة الاسترجاع | عدد الروابط |
|---|---:|
| HTTP_200_METADATA_CAPTURED | 8 |
| HTTP_403_RESTRICTED | 4 |
| HTTP_401_RESTRICTED | 2 |

HTTP 401 و403 هي قيود وصول، وليست حكمًا على صحة محتوى الصفحة. لم تُحفَظ أجسام الصفحات كاملة؛ بصمات الاستجابة تُعرّف المحتوى الذي جرى استرجاعه لكنها لا تستبدل أرشيفًا كاملاً.

## 3. تعارض تاريخ UNICEF — غير محسوم

تاريخ الصفحة الظاهر في سجل الأدلة هو **2026-10-11**، بينما التقط Phase 11H خصائص زمنية مختلفة. الحقول التي التُقطت للعنوان ذي المعرف EVD-11F-001:

- `link[rel=canonical] href` = `https://www.unicef.org/yemen/reports/flash-update-hostilities-yemen` (canonical URL; not a date)
- `og:title` = `Flash Update on the Hostilities in Yemen` (title metadata; not a date)
- `article:published_time` = `2026-10-18T09:41:32+0000` (publication-date candidate; verify publisher semantics)
- `article:modified_time` = `2026-10-22T14:55:58+0000` (modification/update-date candidate; not necessarily publication date)
- `time[datetime]` = `2026-10-18T12:00:00Z` (datetime_attribute; meaning depends on page context)

لا نختار تاريخًا واحدًا تلقائيًا. يجب التفريق بين تاريخ النشر وتاريخ التعديل ووقت الظهور في عنصر الصفحة وتاريخ الجلب. التقاط metadata الآن لا يثبت تاريخ الإتاحة التاريخية.

## 4. الادعاءات التي ما زالت مفتوحة

| الأولوية | المعرّف | المسألة | الحالة | الإجراء التالي |
|---|---|---|---|---|
| HIGH | TENSION-11G-001 | Taiz road accessibility during late Sep–Oct 2026 | UNRESOLVED_ATTRIBUTED_CLAIMS | Specify route/segment, direction, time, checkpoint/controller, and access type; retain attributed positions. |
| HIGH | TENSION-11G-002 | ACLED national event/fatality counts for 2026-09-19 to 2026-10-16 | SOURCE_INTERNAL_RECONCILIATION_ONLY | Seek independent event-level data with comparable scope/definitions; do not equate within-ACLED reconciliation with independent validation. |
| MEDIUM | TENSION-11G-003 | UNICEF page publication date metadata | DATE_FIELD_SEMANTICS_UNRESOLVED | Retain visible date, article:published_time, article:modified_time and other date fields separately; manually establish semantics. |
| MEDIUM | TENSION-11G-004 | Daleel Madani-hosted Situation Report #6 provenance | ISSUER_CHAIN_AND_CASE_DEFINITIONS_PENDING | Find original issuing organization/document and record methodology, case definition, units and revision policy. |

القيود الأساسية:
- تعارض الوصول إلى طرق تعز يبقى منسوبًا لمصادره؛ يلزم تحديد المقطع والاتجاه والتوقيت ونوع الوصول (مدني/تجاري/إنساني).
- لا توجد مجموعة أحداث مستقلة ومتطابقة التعريفات تؤكد كامل أعداد ACLED للفترة.
- سلسلة إصدار تقرير الحالة المستضاف على Daleel Madani وتعريف وحداته ومنهجيته تحتاج إلى إثبات.
- لا توجد أدلة كافية لإثبات توقيت نشر/إتاحة كل سجل من بيانات ACLED أو توقيت تحديثه.

## 5. حدود الاستخدام الزمني

- مواد نُشرت بعد 2026-10-16 هي **سياق لاحق** ولا تُستخدم على أنها دليل داخل نافذة الرصد.
- المواد التي نُشرت بعد تاريخ أصل تنبؤ Phase 10S (2026-10-24) لا يجوز معاملتها كمعلومات متاحة وقت ذلك التنبؤ.
- لم تُقرأ ملفات توقع Phase 10S أو تُعدّل في هذه المرحلة؛ لا تدريب، لا توقع جديد، ولا تعديل للملفات الأصلية.

## 6. الخلاصة

تدعم نسخة ACLED المثبتة وجود زيادة وصفية كبيرة في عدد الأحداث المسجلة خلال نافذة 2026-09-19 إلى 2026-10-16، وتوجد تقارير سياقية منشورة خلال تلك النافذة تصف اشتداد القتال ومخاوف بشأن الطرق والإمدادات. لكنها لا تثبت بمفردها سبب الزيادة، أو اكتمال تعداد ACLED، أو صحة كل ادعاء متعارض حول الوصول إلى الطرق. يجب إبقاء المؤشرات الكمية، والادعاءات المنسوبة، والتفسيرات، والاستنتاجات غير المحسومة في فئات منفصلة.

**توصية:** لا مزيد من ضبط لنماذج GED أو ACLED اعتمادًا على اختبار Phase 10R المستهلك. حافظ على Phase 10S كما هو، وواصل جمع سجلات أدلة مؤرخة ومُعرّفة النطاق إذا كان الهدف بناء محلل سياقي قابل للتدقيق.

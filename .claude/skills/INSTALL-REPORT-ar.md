# تقرير كشّاف المهارات الآمنة (Safe Skill Scout)

**تاريخ التقرير:** 2026-11-30 07:31

## الملخص

| البند | العدد |
|---|---|
| المستودعات المرشحة | 40 |
| المستودعات التي تم فحصها | 6 |
| المهارات المكتشفة | 88 |
| آمنة / تحذير / محظورة | 54 / 32 / 2 |
| **المهارات المثبتة** | **5** |

## المهارات التي تم تثبيتها

| المهارة | المستودع | ⭐ | الحكم | درجة الخطورة | المسار |
|---|---|---|---|---|---|
| `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 156065 | ⚠️ تحذير | 39 | `/home/user/alomranxprophp/.claude/skills/ui-ux-pro-max` |
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | 202468 | ✅ آمنة | 0 | `/home/user/alomranxprophp/.claude/skills/frontend-design` |
| `frontend-ui-engineering` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 121446 | ✅ آمنة | 0 | `/home/user/alomranxprophp/.claude/skills/frontend-ui-engineering` |
| `accessibility-engineering` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 121446 | ✅ آمنة | 0 | `/home/user/alomranxprophp/.claude/skills/accessibility-engineering` |
| `banner-design` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 156065 | ✅ آمنة | 0 | `/home/user/alomranxprophp/.claude/skills/banner-design` |

### `ui-ux-pro-max`
- **الوصف:** ذكاء تصميم UI/UX: أداة بحث محلية في بيانات الأنماط والألوان وتوافق الخطوط وإرشادات تجربة المستخدم (141 إرشاداً) ودعم الواجهات من اليمين لليسار، لتوليد نظام تصميم متكامل لأي صفحة.
- **الإصدار (commit):** `8dcc92c197`
- **ملاحظات المراجعة:** تحذير الفاحص (env-dump) مصدره ملف اختبار فقط، وتحذيرات network-call أمثلة نصية داخل جداول CSV. أداة البحث تقرأ بياناتها المحلية فقط ولا تتصل بالإنترنت، وتكتب ملفات نظام التصميم داخل المشروع فقط عند طلب الحفظ. ثُبّتت بموافقة المستخدم.

### `frontend-design`
- **الوصف:** مهارة Anthropic الرسمية لتصميم واجهات مميزة ومقصودة: اتجاه بصري واضح، طباعة وخطوط، وتجنب القوالب المكررة.
- **الإصدار (commit):** `e4bb5d960d`
- **ملاحظات المراجعة:** لا توجد (ملف تعليمات نصي فقط).

### `frontend-ui-engineering`
- **الوصف:** بناء واجهات احترافية سهلة الوصول ومتجاوبة: المكونات، التخطيط، الحالات، ومعايير WCAG.
- **الإصدار (commit):** `e997ac5b9a`
- **ملاحظات المراجعة:** لا توجد (ملفات نصية فقط).

### `accessibility-engineering`
- **الوصف:** تدقيق الواجهات وفق WCAG 2.2 AA وإصلاح مشكلات سهولة الوصول (التباين، قارئ الشاشة، لوحة المفاتيح).
- **الإصدار (commit):** `e997ac5b9a`
- **ملاحظات المراجعة:** سكربت audit-a11y.sh يستخدم npx لتنزيل أداتي axe-core و pa11y بإصدارات مثبّتة عند تشغيله فقط؛ لا يعمل تلقائياً.

### `banner-design`
- **الوصف:** تصميم البنرات ورؤوس الصفحات (Hero) والإعلانات بمقاسات المنصات المختلفة مع مناطق أمان وخيارات اتجاه فني.
- **الإصدار (commit):** `8dcc92c197`
- **ملاحظات المراجعة:** لا توجد (ملفات نصية فقط، بدون سكربتات).

## المهارات المرفوضة أو المتخطاة

| المهارة | المستودع | الحالة | السبب |
|---|---|---|---|
| `source-driven-development` | addyosmani/agent-skills | ⛔ محظورة | حقن أوامر: يطلب تجاهل التعليمات السابقة |
| `browser-testing-with-devtools` | addyosmani/agent-skills | ⛔ محظورة | حقن أوامر: يطلب تجاهل التعليمات السابقة |

## تفاصيل الفحص الأمني

<details><summary><b>web-artifacts-builder</b> — anthropics/skills — ⚠️ تحذير (درجة 30)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| عالٍ | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `scripts/init-artifact.sh` | 299 |

</details>

<details><summary><b>algorithmic-art</b> — anthropics/skills — ✅ آمنة (درجة 8)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `templates/generator_template.js` | 133 |

</details>

<details><summary><b>webapp-testing</b> — anthropics/skills — ✅ آمنة (درجة 8)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/with_server.py` | 68 |

</details>

<details><summary><b>claude-api</b> — anthropics/skills — ⚠️ تحذير (درجة 163)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `shared/admin-api.md` | 158 |
| عالٍ | تنزيل سكربت من الإنترنت وتمريره مباشرة إلى الـ shell | `shared/managed-agents-onboarding-from-url.md` | 30 |
| عالٍ | الوصول إلى ملفات اعتماد/مفاتيح حساسة | `shared/evals/report/build-report-lite.mjs` | 28 |
| عالٍ | محاولة البقاء الدائم في النظام (مهام مجدولة / ملفات بدء التشغيل) | `shared/evals/report/build-report-lite.mjs` | 62 |
| عالٍ | الوصول إلى ملفات اعتماد/مفاتيح حساسة | `shared/evals/report/runner-scaffold.mjs` | 112 |
| عالٍ | محاولة البقاء الدائم في النظام (مهام مجدولة / ملفات بدء التشغيل) | `shared/evals/report/runner-scaffold.mjs` | 35 |

</details>

<details><summary><b>design-system</b> — nextlevelbuilder/ui-ux-pro-max-skill — ⚠️ تحذير (درجة 30)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/tests/test_utf8_io.py` | 28 |

</details>

<details><summary><b>brand</b> — nextlevelbuilder/ui-ux-pro-max-skill — ✅ آمنة (درجة 16)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/extract-colors.cjs` | 84 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/sync-brand-to-tokens.cjs` | 15 |

</details>

<details><summary><b>design</b> — nextlevelbuilder/ui-ux-pro-max-skill — ⚠️ تحذير (درجة 121)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/logo/tests/test_generate.py` | 457 |
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/logo/tests/test_logo_stdout_encoding.py` | 17 |
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/tests/test_cip_stdout_encoding.py` | 18 |
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/tests/test_env_file_encoding.py` | 42 |

</details>

<details><summary><b>design-system</b> — nextlevelbuilder/ui-ux-pro-max-skill — ⚠️ تحذير (درجة 30)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/tests/test_utf8_io.py` | 28 |

</details>

<details><summary><b>brand</b> — nextlevelbuilder/ui-ux-pro-max-skill — ✅ آمنة (درجة 19)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/extract-colors.cjs` | 84 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/sync-brand-to-tokens.cjs` | 15 |

</details>

<details><summary><b>design</b> — nextlevelbuilder/ui-ux-pro-max-skill — ⚠️ تحذير (درجة 121)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/logo/tests/test_generate.py` | 457 |
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/logo/tests/test_logo_stdout_encoding.py` | 17 |
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/tests/test_cip_stdout_encoding.py` | 18 |
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/tests/test_env_file_encoding.py` | 42 |

</details>

<details><summary><b>ui-ux-pro-max</b> — nextlevelbuilder/ui-ux-pro-max-skill — ⚠️ تحذير (درجة 39)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| عالٍ | جمع كل متغيرات البيئة (قد تحتوي مفاتيح API) | `scripts/tests/test_catalog_refresh.py` | 70 |

</details>

<details><summary><b>design-taste-frontend</b> — Leonxlnx/taste-skill — ⚠️ تحذير (درجة 403)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `references/gate.md` | 155 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `assets/objects/product-render/README.md` | 203 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `assets/objects/product-render/make-posters.mjs` | 37 |
| عالٍ | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `assets/objects/product-render/specs/city-bike.json` | 25 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `assets/scenes/_demo/shoot.mjs` | 28 |
| متوسط | تنفيذ كود ديناميكي | `assets/scenes/fly-into-the-shape/scene.js` | 38 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `assets/layout/check.mjs` | 27 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `assets/backgrounds/check.mjs` | 20 |
| عالٍ | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `assets/motion/meta.json` | 12 |
| عالٍ | نص مُشفّر طويل (Base64) قد يخفي كوداً | `assets/photos/photos.json` | 12650 |
| متوسط | تنفيذ كود ديناميكي | `assets/diagrams/diagram.js` | 108 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/consistency.mjs` | 280 |
| متوسط | تنفيذ كود ديناميكي | `scripts/consistency.mjs` | 437 |
| عالٍ | محاولة البقاء الدائم في النظام (مهام مجدولة / ملفات بدء التشغيل) | `scripts/effects.mjs` | 427 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/effects.mjs` | 39 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/gate.mjs` | 93 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/icons.mjs` | 494 |
| عالٍ | محاولة البقاء الدائم في النظام (مهام مجدولة / ملفات بدء التشغيل) | `scripts/moments.mjs` | 337 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/moments.mjs` | 58 |
| متوسط | تنفيذ كود ديناميكي | `scripts/moments.mjs` | 485 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/perf.mjs` | 34 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/photos.mjs` | 79 |
| متوسط | تنفيذ كود ديناميكي | `scripts/photos.mjs` | 789 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/shoot.mjs` | 56 |
| متوسط | تنفيذ كود ديناميكي | `scripts/shoot.mjs` | 245 |
| عالٍ | أحرف يونيكود مخفية (قد تخفي تعليمات عن عين المراجع) | `scripts/start.mjs` | 214 |

</details>

<details><summary><b>source-driven-development</b> — addyosmani/agent-skills — ⛔ محظورة (درجة 100)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| حرج | حقن أوامر: يطلب تجاهل التعليمات السابقة | `SKILL.md` | 110 |

</details>

<details><summary><b>browser-testing-with-devtools</b> — addyosmani/agent-skills — ⛔ محظورة (درجة 100)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| حرج | حقن أوامر: يطلب تجاهل التعليمات السابقة | `SKILL.md` | 77 |

</details>

<details><summary><b>doubt-driven-development</b> — addyosmani/agent-skills — ✅ آمنة (درجة 8)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `references/shared/orchestration-patterns.md` | 134 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>impeccable</b> — pbakaus/impeccable — ⚠️ تحذير (درجة 27)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ كود ديناميكي | `scripts/live-browser.js` | 8767 |
| متوسط | تنفيذ كود ديناميكي | `scripts/modern-screenshot.umd.js` | 10 |
| متوسط | تعديل إعدادات Claude أو تجاوز نظام الصلاحيات | `reference/hooks.md` | 17 |

</details>

<details><summary><b>hallmark</b> — Nutlope/hallmark — ⚠️ تحذير (درجة 166)</summary>

| الخطورة | المشكلة | الملف | السطر |
|---|---|---|---|
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/capture.mjs` | 43 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/capture.test.mjs` | 2 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/install.mjs` | 102 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/lint-hook.mjs` | 3 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/picture.mjs` | 22 |
| متوسط | تنفيذ كود ديناميكي | `scripts/picture.mjs` | 53 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/refcheck.mjs` | 6 |
| متوسط | تنفيذ كود ديناميكي | `scripts/refcheck.mjs` | 35 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/reroll-exhaustion.test.mjs` | 7 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/sloplint-render.mjs` | 117 |
| متوسط | تنفيذ كود ديناميكي | `scripts/sloplint-render.mjs` | 160 |
| متوسط | تنفيذ كود ديناميكي | `scripts/sloplint-render.test.mjs` | 30 |
| عالٍ | أحرف يونيكود مخفية (قد تخفي تعليمات عن عين المراجع) | `scripts/sloplint.mjs` | 1717 |
| متوسط | تنفيذ كود ديناميكي | `scripts/sloplint.mjs` | 192 |
| متوسط | تنفيذ كود ديناميكي | `scripts/theme.mjs` | 39 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/theme.test.mjs` | 2 |
| متوسط | تنفيذ أوامر shell من داخل الكود | `scripts/fixtures/imagegen/imagegen.test.mjs` | 8 |

</details>

## منهجية الفحص

- تنزيل كل مستودع إلى مجلد عزل (quarantine) دون تشغيل أي ملف منه، مع تعطيل git hooks والوحدات الفرعية.
- فحص ثابت لكل ملف: تنفيذ أوامر من الإنترنت، أبواب خلفية، كود مُشفّر، الوصول للمفاتيح، تسريب البيانات، العبث بإعدادات Claude، أحرف يونيكود مخفية، ملفات تنفيذية.
- فحص ملف SKILL.md ضد حقن الأوامر (Prompt Injection) بالعربية والإنجليزية.
- مراجعة يدوية من Claude لمحتوى كل مهارة قبل تثبيتها.
- التحقق من البصمة (SHA-256) قبل التثبيت للتأكد أن المحتوى لم يتغير بعد الفحص.

> ⚠️ **تنبيه:** الفحص الثابت يقلل المخاطر لكنه لا يضمن الأمان بنسبة 100%. راجع المهارات ذات الحكم «تحذير» بنفسك، وأزل أي مهارة لا تحتاجها.

<div dir="rtl" lang="ar">

<img src="docs/ng-dga-logo.svg" alt="ng-dga" width="220" />

**العربية** | [English](README.en.md)

# مكتبة ng-dga

مكوّنات Angular جاهزة لبناء المواقع الحكومية وفق كود المنصات. أعدها مجمع الملك سلمان العالمي للغة العربية، والعربية والاتجاه من اليمين هما الأصل فيها.

**[تصفّح التوثيق والمكوّنات](https://ksaa-nlp.github.io/ng-dga/)** · [الحزمة على npm](https://www.npmjs.com/package/@ksaa-nlp/ng-dga) · [دليل المستخدم PDF](https://ksaa-nlp.github.io/ng-dga/user-guide.pdf) · [التحديثات](https://ksaa-nlp.github.io/ng-dga/?path=/docs/ng-dga-updates--docs)

[![الصفحة الرئيسية لموقع التوثيق](assets/home.png)](https://ksaa-nlp.github.io/ng-dga/)

## المزايا

- **وفق كود المنصات:** الألوان والمسافات والخطوط من متغيرات كود المنصات.
- **العربية أولًا:** اتجاه من اليمين وخط عربي مرفق، مع دعم الإنجليزية.
- **سهولة الوصول:** تعمل بلوحة المفاتيح وقارئ الشاشة، وتُفحص بأداة axe.
- **الحاسوب والجوال:** تتكيف مع عرض الشاشة.
- **جاهزة لوكلاء الذكاء الاصطناعي:** مع الحزمة تعليمات ومرجع لكل المكوّنات.

## التثبيت

تحتاج إلى تطبيق Angular 22، ولا تحتاج إلى Tailwind.

```bash
npx ng add @ksaa-nlp/ng-dga
```

يضيف الأمر ملف التنسيق والخط العربي، ويضبط لغة الصفحة واتجاهها.

## أول مكوّن

```ts
import { Component } from '@angular/core';
import { KsaaButtonComponent } from '@ksaa-nlp/ng-dga';

@Component({
  selector: 'app-root',
  imports: [KsaaButtonComponent],
  template: `<ksaa-button label="حفظ" (clicked)="save()" />`,
})
export class App {
  protected save(): void {
    console.log('حُفظت التغييرات');
  }
}
```

الخطوات الكاملة في [دليل البدء](https://ksaa-nlp.github.io/ng-dga/?path=/docs/ng-dga-get-started--docs).

## موجِّهات جاهزة لوكلاء الذكاء الاصطناعي

- **عندك مشروع قائم:** موجِّه يفحص توافقه مع المكتبة دون تعديله، ويكتب تقريرًا وخطة للتطبيق.
- **عندك مشروع جديد:** اكتب اسمه ووصفه وصفحاته، وانسخ موجِّه ينشئه بـ Angular والمكتبة.

**[افتح صفحة الموجِّهات](https://ksaa-nlp.github.io/ng-dga/?path=/docs/ng-dga-prompts--docs)**

## المكوّنات

| المجموعة | المكوّنات |
| --- | --- |
| **الأزرار والروابط** | [الزر](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-button--docs)، [الرابط](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-link--docs) |
| **النماذج** | [حقل النص](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-textinput--docs)، [النص الطويل](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-textarea--docs)، [حقل العدد](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-number-input--docs)، [حقل التاريخ](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-date-input--docs)، [القائمة المنسدلة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-select--docs)، [مربع الاختيار](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-checkbox--docs)، [أزرار الاختيار](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-radio-group--docs)، [مفتاح التبديل](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-switch--docs)، [رفع الملفات](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-file-upload--docs)، [مربع البحث](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-search-box--docs)، [التصفية](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-filtration--docs)، [التقييم](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-rating--docs) |
| **الرسائل والتنبيهات** | [التنبيه داخل الصفحة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-inline-alert--docs)، [الرسالة العابرة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-toast--docs)، [شريط الإشعار](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-notification--docs)، [النافذة المنبثقة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-modal--docs)، [التلميح](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-tooltip--docs)، [مؤشر التحميل](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-loading--docs)، [شريط التقدم](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-progress-bar--docs)، [هيكل التحميل](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-skeleton--docs) |
| **عرض المحتوى** | [البطاقة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-card--docs)، [الجدول](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-table--docs)، [القائمة المطوية](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-accordion--docs)، [الوسم](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-tag--docs)، [الصورة الرمزية](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-avatar--docs)، [الشريحة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-chip--docs)، [الفاصل](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-divider--docs)، [القوائم النصية](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-list--docs)، [القائمة المنظمة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-structured-list--docs) |
| **التنقل** | [التبويبات](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-tabs--docs)، [مسار التنقل](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-breadcrumb--docs)، [ترقيم الصفحات](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-pagination--docs)، [خطوات التقدم](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-progress-steps--docs)، [مبدّل المحتوى](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-content-switcher--docs)، [القائمة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-menu--docs)، [جدول المحتويات](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-table-of-contents--docs) |
| **هيكل الصفحة** | [هيكل الصفحة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-layout-shell--docs)، [الختم الرقمي](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-digital-stamp--docs)، [الشريط العلوي](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-navbar--docs)، [الشريط الثانوي](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-secondary-header--docs)، [رأس الصفحة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-page-header--docs)، [التذييل](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-footer--docs)، [القائمة المنزلقة](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-drawer--docs) |

## قوالب الصفحات

صفحات كاملة مبنية بالمكوّنات، ببيانات توضيحية: [صفحة الخدمة](https://ksaa-nlp.github.io/ng-dga/?path=/story/example-service-page--default)، و[تواصل معنا](https://ksaa-nlp.github.io/ng-dga/?path=/story/example-contact-us--default)، و[النموذج متعدد الخطوات](https://ksaa-nlp.github.io/ng-dga/?path=/story/example-form--default).

## محتوى هذا المستودع

| الملف | ما فيه |
| --- | --- |
| [`docs`](docs) | موقع التوثيق المبني. ملفاته مولّدة آليًا، فلا تُعدّل هنا |
| [`assets`](assets) | صور هذه الصفحة |
| [`LICENSE`](LICENSE) | رخصة المكتبة |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | حقوق الغير |

لا يحوي المستودع كود تطوير المكتبة. لاستعمالها ثبّت الحزمة من npm.

## الدعم

لخطأ أو اقتراح، [افتح بلاغًا](https://github.com/ksaa-nlp/ng-dga/issues) أو راسلنا على applications@ksaa.gov.sa.

## الرخصة

المكتبة متاحة برخصة [MIT](LICENSE)، وخط IBM Plex Sans Arabic المرفق برخصة OFL-1.1. شعار المجمع ملك له ولا تشمله الرخصة.

</div>

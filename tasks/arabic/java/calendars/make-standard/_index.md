---
date: 2026-12-20
description: تعلم كيفية إضافة التقويم الافتراضي aspose.tasks في Java. يوضح لك هذا
  الدليل خطوة بخطوة كيفية إنشاء تقويم قياسي لـ MS Project، تعيينه كافتراضي، وحفظ ملف
  المشروع بسرعة.
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: إضافة تقويم افتراضي باستخدام Aspose.Tasks
og_description: تعلم كيفية إضافة التقويم الافتراضي aspose.tasks في Java. أنشئ تقويمًا
  قياسيًا لـ MS Project، عينه كافتراضي، واحفظ الملف خلال دقائق.
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: كيفية إضافة التقويم الافتراضي aspose.tasks في Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to add default calendar aspose.tasks in Java. This step‑by‑step
    guide shows you how to create a standard MS Project calendar, set it as the default,
    and save the project file quickly.
  headline: How to add default calendar aspose.tasks in Java
  type: TechArticle
- description: Learn how to add default calendar aspose.tasks in Java. This step‑by‑step
    guide shows you how to create a standard MS Project calendar, set it as the default,
    and save the project file quickly.
  name: How to add default calendar aspose.tasks in Java
  steps:
  - name: set up the data directory
    text: Define where the generated project file will be saved. Replace `"Your Data
      Directory"` with the absolute path on your machine (e.g., `C:/Projects/Output/`).
  - name: create a project instance
    text: '`Project` is Aspose.Tasks'' top‑level object that represents a single Microsoft
      Project file in memory. Instantiating it gives you a container for calendars,
      tasks, resources, and other project data.'
  - name: define and make the calendar standard
    text: '`Calendar` is the class that models a working‑time schedule. Adding a new
      calendar named **“My Cal”** and calling `makeStandardCalendar` promotes it to
      the default calendar for the entire project. > **Pro tip:** The `makeStandardCalendar`
      method automatically marks the supplied calendar as the defau'
  - name: save the project
    text: SaveFileFormat is an enumeration that specifies the file format to use when
      saving a project. Persist the project (including the new calendar) to an XML
      file. You can change the file name or format (`SaveFileFormat.Pp`) if you prefer
      a different Project version.
  - name: display completion message
    text: Give yourself a visual cue that the process finished without errors.
  type: HowTo
- questions:
  - answer: Yes, Aspose.Tasks supports a wide range of Microsoft Project versions,
      from 2000 up to the latest releases.
    question: Is Aspose.Tasks compatible with all versions of Microsoft Project?
  - answer: Absolutely! You can modify working days, add exceptions, and define specific
      working times using the `WeekDay` and `WorkingTime` classes.
    question: Can I customize the calendar settings further?
  - answer: Certainly. The library is designed for high‑performance, scalable environments
      and offers comprehensive support for large Project files.
    question: Is Aspose.Tasks suitable for enterprise‑level applications?
  - answer: Yes, Aspose provides dedicated forums, ticket‑based support, and extensive
      documentation to help you resolve any issues quickly.
    question: Does Aspose.Tasks offer technical support for developers?
  - answer: Yes, you can explore a free trial version available on the [Aspose website](https://purchase.aspose.com/buy),
      allowing you to evaluate all features before committing.
    question: Can I try Aspose.Tasks before making a purchase?
  type: FAQPage
second_title: Aspose.Tasks Java API
tags:
- add default calendar
- aspose.tasks
- java project management
title: كيفية إضافة التقويم الافتراضي aspose.tasks في Java
url: /ar/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إضافة تقويم افتراضي aspose.tasks في Java

## مقدمة
في هذا الدرس ستتعلم **كيفية إضافة تقويم افتراضي aspose.tasks** إلى ملف Microsoft Project باستخدام مكتبة Aspose.Tasks for Java. سنستعرض إنشاء تقويم MS Project قياسي، ترقيته إلى التقويم الافتراضي (القياسي)، وحفظ ملف المشروع. في النهاية، ستكون قادرًا على دمج إنشاء التقويم في أي حل لإدارة المشاريع مبني على Java.

## إجابات سريعة
- **ما معنى “التقويم القياسي”؟** إنه تعريف الوقت العمل الافتراضي المطبق على المهام التي لا تمتلك تقويمًا مخصصًا.
- **ما المكتبة المطلوبة؟** Aspose.Tasks for Java – واجهة برمجة تطبيقات pure‑Java تعمل دون الحاجة إلى تثبيت Microsoft Project.
- **هل أحتاج إلى ترخيص؟** النسخة التجريبية المجانية تكفي للتطوير؛ يلزم ترخيص تجاري للنشر في بيئات الإنتاج.
- **ما صيغة الملف الناتج؟** ملف Microsoft Project مبني على XML (`.xml`).
- **كم من الوقت تستغرق العملية؟** حوالي 5‑10 دقائق لإعداد تقويم أساسي.

## كيفية إضافة تقويم افتراضي aspose.tasks؟
`Project` هو كائن Aspose.Tasks الذي يمثل ملف Microsoft Project. `Calendar` يُنمذج جدول الوقت العمل للمشروع. قم بتحميل كائن `Project` جديد، أنشئ `Calendar` باسم “My Cal”، استدعِ `makeStandardCalendar()` عليه، ثم احفظ المشروع. هذه السلسلة تنشئ التقويم، وتحدده كافتراضي للمشروع، وتكتب الملف إلى القرص ببضع أسطر من كود Java.

## ما هو التقويم القياسي في Microsoft Project؟
التقويم القياسي يحدد أيام وساعات العمل الافتراضية للمشروع، عادةً من الاثنين إلى الجمعة، من 8 ص إلى 5 م. عندما تضيف تقويمًا قياسيًا، أي مهمة لا تمتلك تقويمًا مخصصًا ترث هذه أوقات العمل، مما يضمن جدولة متسقة عبر المشروع.

## لماذا نستخدم Aspose.Tasks لإنشاء تقويم؟
Aspose.Tasks for Java يدعم **أكثر من 50 تنسيق إدخال وإخراج** ويمكنه معالجة مشاريع تحتوي على ما يصل إلى **10,000 مهمة** دون تحميل الملف بالكامل إلى الذاكرة. هذه المكتبة pure‑Java تتيح لك أتمتة إنشاء ملفات Project على الخوادم، خطوط أنابيب CI، أو أي تطبيق Java، مما يلغي الحاجة إلى تثبيت Microsoft Project مرخص.

## المتطلبات المسبقة
قبل البدء، تأكد من توفر ما يلي:

### تثبيت Java Development Kit (JDK)
قم بتثبيت أحدث JDK من موقع Oracle أو من توزيعة OpenJDK.

### مكتبة Aspose.Tasks for Java
قم بتنزيل المكتبة من [صفحة التحميل](https://releases.aspose.com/tasks/java/). أضف ملف JAR إلى classpath الخاص بمشروعك.

## استيراد الحزم
نحتاج إلى استيراد واحد فقط لهذا الدرس:

```java
import com.aspose.tasks.*;
```

## دليل خطوة بخطوة

### الخطوة 1: إعداد دليل البيانات
حدد المكان الذي سيتم حفظ ملف المشروع المُولد فيه.

```java
String dataDir = "Your Data Directory";
```

استبدل `"Your Data Directory"` بالمسار المطلق على جهازك (مثال: `C:/Projects/Output/`).

### الخطوة 2: إنشاء نسخة مشروع
`Project` هو كائن المستوى الأعلى في Aspose.Tasks الذي يمثل ملف Microsoft Project واحد في الذاكرة. إنشاء نسخة منه يمنحك حاوية للتقويمات، والمهام، والموارد، وبيانات المشروع الأخرى.

```java
Project project = new Project();
```

### الخطوة 3: تعريف وجعل التقويم قياسيًا
`Calendar` هو الصنف الذي يُنمذج جدول الوقت العمل. إضافة تقويم جديد باسم **“My Cal”** واستدعاء `makeStandardCalendar` يرقّيه إلى التقويم الافتراضي لكامل المشروع.

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **نصيحة احترافية:** طريقة `makeStandardCalendar` تُحدد تلقائيًا التقويم المقدم كافتراضي للمشروع، وهذا بالضبط ما تحتاجه عندما تريد **إضافة تقويم افتراضي**.

### الخطوة 4: حفظ المشروع
`SaveFileFormat` هو تعداد يحدد صيغة الملف المستخدمة عند حفظ المشروع. احفظ المشروع (بما في ذلك التقويم الجديد) إلى ملف XML.

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

يمكنك تغيير اسم الملف أو الصيغة (`SaveFileFormat.Pp`) إذا كنت تفضل نسخة Project مختلفة.

### الخطوة 5: عرض رسالة الانتهاء
امنح نفسك إشارة بصرية بأن العملية انتهت دون أخطاء.

```java
System.out.println("Process completed Successfully");
```

## المشكلات الشائعة والحلول
| المشكلة | السبب | الحل |
|-------|-------|-----|
| **الملف غير موجود** | `dataDir` يشير إلى مجلد غير موجود | أنشئ المجلد أو استخدم مسارًا مطلقًا |
| **استثناء الترخيص** | تشغيل بدون ترخيص Aspose.Tasks صالح في بيئة الإنتاج | تطبيق ملف ترخيص عبر `License license = new License(); license.setLicense("Aspose.Tasks.lic");` |
| **تقويم فارغ** | نسيان إضافة تعريفات وقت العمل | استخدم `cal1.getWeekDays().add(WeekDay.DayType.Monday)` إلخ، إذا كنت تحتاج ساعات مخصصة |

## الأسئلة المتكررة

**س: هل Aspose.Tasks متوافق مع جميع إصدارات Microsoft Project؟**  
ج: نعم، Aspose.Tasks يدعم مجموعة واسعة من إصدارات Microsoft Project، من 2000 وحتى أحدث الإصدارات.

**س: هل يمكنني تخصيص إعدادات التقويم أكثر؟**  
ج: بالتأكيد! يمكنك تعديل أيام العمل، إضافة استثناءات، وتحديد أوقات عمل محددة باستخدام أصناف `WeekDay` و `WorkingTime`.

**س: هل Aspose.Tasks مناسب لتطبيقات على مستوى المؤسسات؟**  
ج: بالطبع. تم تصميم المكتبة لبيئات عالية الأداء وقابلة للتوسع وتوفر دعمًا شاملاً لملفات Project الكبيرة.

**س: هل تقدم Aspose.Tasks دعمًا فنيًا للمطورين؟**  
ج: نعم، توفر Aspose منتديات مخصصة، دعمًا عبر التذاكر، ووثائق شاملة لمساعدتك على حل أي مشكلة بسرعة.

**س: هل يمكنني تجربة Aspose.Tasks قبل الشراء؟**  
ج: نعم، يمكنك تجربة نسخة تجريبية مجانية متاحة على [موقع Aspose](https://purchase.aspose.com/buy)، مما يتيح لك تقييم جميع الميزات قبل الالتزام.

**آخر تحديث:** 2026-12-20  
**تم الاختبار مع:** Aspose.Tasks for Java 24.12  
**المؤلف:** Aspose

## دروس ذات صلة

- [إضافة تقويم إلى المشروع باستخدام Aspose.Tasks for Java](/tasks/java/calendars/create/)
- [كيفية تعيين تقويم المشروع في Java باستخدام Aspose.Tasks](/tasks/java/calendars/properties/)
- [إنشاء استثناءات تقويم مخصصة باستخدام Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
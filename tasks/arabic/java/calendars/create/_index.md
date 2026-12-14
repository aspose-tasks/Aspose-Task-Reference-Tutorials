---
date: 2026-12-14
description: تعلم كيفية إضافة تقويم إلى MS Project برمجيًا باستخدام Aspose.Tasks for
  Java، وتخصيص الجداول الزمنية، وتصدير المشروع كملف XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: إضافة تقويم إلى المشروع باستخدام Aspose.Tasks
og_description: تعلم كيفية إضافة تقويم إلى MS Project برمجيًا باستخدام Aspose.Tasks
  for Java، وتخصيص الجداول الزمنية، وتصدير المشروع كملف XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: كيفية إضافة تقويم إلى MS Project باستخدام Aspose.Tasks for Java
schemas:
- author: Aspose
  dateModified: '2026-12-14'
  description: Learn how to add calendar to MS Project programmatically with Aspose.Tasks
    for Java, customize schedules, and export the project as XML.
  headline: How to add calendar to MS Project with Aspose.Tasks for Java
  type: TechArticle
- description: Learn how to add calendar to MS Project programmatically with Aspose.Tasks
    for Java, customize schedules, and export the project as XML.
  name: How to add calendar to MS Project with Aspose.Tasks for Java
  steps:
  - name: import the required Aspose.Tasks package
    text: First, bring the Aspose.Tasks classes into scope so you can work with projects
      and calendars.
  - name: set the data directory path
    text: Define where the generated project file will be written. Replace the placeholder
      with an absolute or relative path on your machine.
  - name: create a new Project instance
    text: '`Project` is the core object that represents a Microsoft Project file in
      memory.'
  - name: define the calendars you want to add
    text: '`Calendar` defines a schedule with working days, exceptions, and working
      times for a project. > **Pro tip:** After adding a calendar, you can customize
      its working days with `cal1.getWeekDays().add(...)` and set daily work hours
      using `cal1.getBaseCalendar().setWorkingTime(...)`.'
  - name: save the project (save project as XML)
    text: '`SaveFileFormat.Xml` tells Aspose.Tasks to write the project in XML format.'
  - name: display a completion message
    text: Let the user know the operation finished successfully. By following these
      six concise steps, you have successfully **added a calendar to a project** and
      saved the result as an XML file.
  type: HowTo
- questions:
  - answer: Yes – after adding a calendar you can define exceptions, working hours,
      and non‑working days using the `WeekDay` class (represents a single day of the
      week with its working time) and the `Exception` class (represents a date‑specific
      calendar exception).
    question: Can Aspose.Tasks handle complex calendars with multiple exceptions?
  - answer: Absolutely. Retrieve a task via `prj.getRootTask().getChildren().add("Task
      Name")` and set `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` is a task property
      key that assigns a calendar to a task.
    question: Is it possible to assign the new calendar to specific tasks?
  - answer: Yes. Replace `SaveFileFormat.Xml` with `SaveFileFormat.Mpp` or `SaveFileFormat.P6`
      as needed; Aspose.Tasks supports **12** output formats.
    question: Does the library support saving in other formats like MPP?
  - answer: A temporary evaluation license is sufficient for testing; a full license
      is required for production deployments.
    question: Do I need a license for development builds?
  - answer: 'The Aspose.Tasks community forum is an excellent resource: [Aspose.Tasks
      forum](https://forum.aspose.com/c/tasks/15).'
    question: Where can I get help if I run into issues?
  type: FAQPage
second_title: Aspose.Tasks Java API
tags:
- add calendar
- Aspose.Tasks
- Java project management
title: كيفية إضافة تقويم إلى MS Project باستخدام Aspose.Tasks for Java
url: /ar/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إضافة تقويم إلى MS Project باستخدام Aspose.Tasks for Java

## مقدمة
في سير عمل إدارة المشاريع الحديثة، **كيفية إضافة تقويم** برمجياً هو طلب شائع يمكنه القضاء على ساعات من التعديل اليدوي. تقدم Aspose.Tasks for Java واجهة برمجة تطبيقات نظيفة وآمنة من النوع تسمح لك بالتعامل مع ملفات Microsoft Project دون الحاجة إلى تشغيل العميل المكتبي. في هذا البرنامج التعليمي ستتعلم كيفية إضافة تقويم، تخصيص أيام العمل الخاصة به، وحفظ المشروع كملف XML — كل ذلك ببضع عبارات Java بسيطة.

## إجابات سريعة
- **ماذا يعني “إضافة تقويم” في MS Project؟**  
  يعني إدراج تعريف جديد للوقت العامل (تقويم) في ملف Microsoft Project عبر الشيفرة.  
- **أي مكتبة توفر هذه القدرة؟**  
  توفر Aspose.Tasks for Java فئة `Calendar` وحاوية `Project` لإدارة التقويمات.  
- **هل أحتاج إلى ترخيص للتطوير؟**  
  ترخيص تجريبي مؤقت يكفي للاختبار؛ الترخيص الكامل مطلوب للاستخدام في بيئة الإنتاج.  
- **هل يمكنني تصدير النتيجة كملف XML؟**  
  نعم — استخدم `SaveFileFormat.Xml` لإنشاء تمثيل XML للمشروع.  
- **ما هي المتطلبات الأساسية؟**  
  Java JDK 8+ ومكتبة Aspose.Tasks for Java JAR على مسار الـ classpath الخاص بك.

## ما هو إنشاء تقويم MS Project؟
إنشاء تقويم MS Project يعني إضافة تعريف تقويم جديد برمجياً إلى ملف مشروع، مع تحديد أيام العمل، الاستثناءات، وساعات العمل اليومية، ثم تعيين ذلك التقويم للمهام أو الموارد أو المشروع بأكمله بحيث تحترم حسابات الجدول الزمني الوقت العامل المحدد.

## لماذا نستخدم Aspose.Tasks for Java لإضافة تقويم إلى المشروع؟
تتيح لك Aspose.Tasks for Java إضافة تقويم دون الحاجة لتثبيت Microsoft Project، وتدعم جميع إصدارات Project من 2007‑2021 (أكثر من 5 إصدارات)، ويمكنها التصدير إلى **12** تنسيقًا مختلفًا — بما في ذلك XML وMPP وP6 — مما يجعل أتمتة التقويمات على نطاق واسع ممكنة على أي خادم. كما توفر مجموعة غنية من واجهات برمجة التطبيقات للتعامل مع الموارد والمهام والحقول المخصصة، مما يمكّن المطورين من بناء حلول إدارة مشاريع شاملة دون تدخل يدوي.

## المتطلبات المسبقة
- **مجموعة تطوير جافا (JDK) 8 أو أحدث** مثبتة ومُعَدَّة.  
- مكتبة **Aspose.Tasks for Java** – حمّلها من [الموقع الرسمي](https://releases.aspose.com/tasks/java/) وأضف ملف JAR إلى مسار الـ classpath الخاص بمشروعك.  
- بيئة تطوير متكاملة (IDE) أو أداة بناء (Maven/Gradle) من اختيارك.

## دليل خطوة بخطوة

### الخطوة 1: استيراد حزمة Aspose.Tasks المطلوبة
`import com.aspose.tasks.*;` يجلب فئات Aspose.Tasks إلى النطاق حتى تتمكن من العمل مع المشاريع والتقويمات.

```java
import com.aspose.tasks.*;
```

### الخطوة 2: تعيين مسار دليل البيانات
حدد المكان الذي سيُكتب فيه ملف المشروع المُولَّد. استبدل العنصر النائب بمسار مطلق أو نسبي على جهازك.

```java
String dataDir = "Your Data Directory";
```

### الخطوة 3: إنشاء مثيل Project جديد
فئة `Project` هي الكائن الأساسي الذي يمثل ملف Microsoft Project في الذاكرة.

```java
Project prj = new Project();
```

### الخطوة 4: تعريف التقويمات التي تريد إضافتها
فئة `Calendar` تُعرّف جدولاً بأيام العمل، الاستثناءات، وأوقات العمل للمشروع.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **نصيحة احترافية:** بعد إضافة تقويم، يمكنك تخصيص أيام العمل باستخدام `cal1.getWeekDays().add(...)` وتحديد ساعات العمل اليومية عبر `cal1.getBaseCalendar().setWorkingTime(...)`.

### الخطوة 5: حفظ المشروع (حفظ المشروع كملف XML)
`SaveFileFormat.Xml` يُخبر Aspose.Tasks بكتابة المشروع بصيغة XML.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### الخطوة 6: عرض رسالة إكمال
أخبر المستخدم أن العملية انتهت بنجاح.

```java
System.out.println("Process completed Successfully");
```

باتباع هذه الخطوات الست المختصرة، تكون قد أضفت **تقويمًا إلى مشروع** وحفظت النتيجة كملف XML.

## المشكلات الشائعة والحلول
| المشكلة | السبب | الحل |
|-------|--------|-----|
| **`NullPointerException` على `prj.getCalendars()`** | كائن المشروع لم يتم تهيئته بشكل صحيح. | تأكد من استدعاء `new Project()` قبل الوصول إلى التقويمات. |
| **الملف غير موجود عند الحفظ** | `dataDir` يشير إلى مجلد غير موجود. | أنشئ المجلد أولاً أو استخدم مسارًا مطلقًا. |
| **اسم التقويم يظهر كـ “no info”** | تم استخدام أسماء نائبة في العينة. | استبدلها بأسماء ذات معنى تعكس الجدول الزمني (مثال: “تقويم العطلات الأمريكية”). |
| **لا يمكن فتح XML المحفوظ في MS Project** | استخدام نسخة قديمة من Aspose.Tasks. | حدّث إلى أحدث إصدار من Aspose.Tasks for Java. |

## الأسئلة المتكررة

**س: هل يمكن لـ Aspose.Tasks التعامل مع تقويمات معقدة تحتوي على استثناءات متعددة؟**  
ج: نعم – بعد إضافة تقويم يمكنك تعريف الاستثناءات، ساعات العمل، وأيام عدم العمل باستخدام فئة `WeekDay` (تمثل يومًا واحدًا من الأسبوع مع وقت العمل الخاص به) وفئة `Exception` (تمثل استثناء تقويمي محدد بتاريخ).

**س: هل يمكن تعيين التقويم الجديد لمهام محددة؟**  
ج: بالتأكيد. استرجع مهمة عبر `prj.getRootTask().getChildren().add("Task Name")` ثم عيّن `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` هو مفتاح خاصية المهمة الذي يعيّن تقويمًا للمهمة.

**س: هل تدعم المكتبة الحفظ بصيغ أخرى مثل MPP؟**  
ج: نعم. استبدل `SaveFileFormat.Xml` بـ `SaveFileFormat.Mpp` أو `SaveFileFormat.P6` حسب الحاجة؛ تدعم Aspose.Tasks **12** تنسيقًا للإخراج.

**س: هل أحتاج إلى ترخيص لبُنى التطوير؟**  
ج: ترخيص تجريبي مؤقت يكفي للاختبار؛ الترخيص الكامل مطلوب للنشر في بيئة الإنتاج.

**س: أين يمكنني الحصول على مساعدة إذا واجهت مشاكل؟**  
ج: منتدى مجتمع Aspose.Tasks هو مصدر ممتاز: [منتدى Aspose.Tasks](https://forum.aspose.com/c/tasks/15).

---

**آخر تحديث:** 2026-12-14  
**تم الاختبار مع:** Aspose.Tasks for Java 24.12 (أحدث نسخة وقت الكتابة)  
**المؤلف:** Aspose  

## دروس ذات صلة

- [How to Define Weekdays in MS Project Calendars – Aspose.Tasks Java](/tasks/java/calendars/)
- [How to Set Project Calendar Java with Aspose.Tasks](/tasks/java/calendars/properties/)
- [Create Custom Calendar Exceptions with Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
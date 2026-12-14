---
date: 2026-12-14
description: تعلم كيفية ضبط calendar في MS Project، ضبط daily working hours، وإضافة
  weekend working days باستخدام Aspose.Tasks for Java. احفظ المشروع كـ XML في بضع
  أسطر من الشيفرة.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: كيفية ضبط calendar في MS Project وتحديد weekdays
og_description: تعلم كيفية ضبط calendar في MS Project، تحديد weekdays، وإضافة weekend
  working days باستخدام Aspose.Tasks for Java. اتبع الدليل خطوة بخطوة واحفظ كـ XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: كيفية ضبط calendar في MS Project – دليل Java
schemas:
- author: Aspose
  dateModified: '2026-12-14'
  description: Learn how to set calendar in MS Project, set daily working hours, and
    add weekend working days using Aspose.Tasks for Java. Save the project as XML
    in just a few lines of code.
  headline: How to set calendar ms project and define weekdays
  type: TechArticle
- description: Learn how to set calendar in MS Project, set daily working hours, and
    add weekend working days using Aspose.Tasks for Java. Save the project as XML
    in just a few lines of code.
  name: How to set calendar ms project and define weekdays
  steps:
  - name: create a project instance
    text: Instantiate a `Project` object, which represents the MS Project file you
      will manipulate.
  - name: define a new calendar
    text: '`Calendar` represents a set of working times, exceptions, and holidays
      for a project.'
  - name: add standard working days (Monday‑Thursday)
    text: '`WeekDay` defines the working time for a specific day of the week.'
  - name: add weekend working days
    text: If your project runs on weekends, add Saturday and Sunday as regular working
      days. This demonstrates **add weekend working days**.
  - name: set a custom short working day (Friday)
    text: Configure Friday with a morning shift (9 am‑12 pm) and an afternoon shift
      (1 pm‑4 pm) to illustrate **set daily working hours** and a custom short workday.
  - name: save the project as XML
    text: '`SaveFileFormat` enumerates the supported file formats when saving a project,
      such as XML or MPP.'
  type: HowTo
- questions:
  - answer: Yes. Set the `DayWorking` property to `false` for any `WeekDay` you want
      to treat as a non‑working day.
    question: Can I define custom non‑working days using Aspose.Tasks for Java?
  - answer: Create `CalendarException` objects, specify the exception dates, and add
      them to `cal.getExceptions()`.
    question: How can I add holidays or company‑wide exceptions?
  - answer: Absolutely. Aspose.Tasks supports MPP, MPT, and XML formats across multiple
      Project versions.
    question: Is the library compatible with older MS Project versions?
  - answer: Load the project with `new Project("existing.mpp")`, retrieve the desired
      calendar, make changes, and save.
    question: Can I modify an existing calendar in an imported project?
  - answer: Yes, you can create and edit recurring tasks using the `RecurringTask`
      class.
    question: Does Aspose.Tasks handle recurring tasks as well?
  type: FAQPage
second_title: Aspose.Tasks Java API
tags:
- set calendar ms project
- aspose.tasks
- java project management
title: كيفية ضبط calendar في MS Project وتحديد weekdays
url: /ar/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تعيين تقويم MS Project وتحديد أيام الأسبوع

في هذا البرنامج التعليمي ستتعلم **كيفية تعيين التقويم** في ملف MS Project برمجياً، وتحديد أيام الأسبوع، وتكوين أيام عمل مخصصة باستخدام مكتبة Aspose.Tasks للغة Java. سواءً كنت تبني محرك جدولة، أو تدمج مع أنظمة ERP، أو تحتاج إلى إنشاء خطة مشروع دون فتح Microsoft Project، فإن الخطوات أدناه توضح لك كيفية إنشاء تقويم، وتعيين ساعات العمل اليومية، وإضافة أيام عمل في عطلة نهاية الأسبوع ببضع أسطر من الشيفرة.

## إجابات سريعة
- **ما المكتبة المطلوبة؟** Aspose.Tasks for Java.  
- **هل يمكنني إضافة أيام عمل في عطلة نهاية الأسبوع؟** نعم – فقط ضع علامة على السبت والأحد كأيام عمل.  
- **كيف أحفظ المشروع؟** استدعِ `prj.save(..., SaveFileFormat.Xml)`.  
- **هل تحتاج إلى ترخيص؟** النسخة التجريبية المجانية تكفي للتقييم؛ الترخيص مطلوب للاستخدام في الإنتاج.  
- **ما نسخة Java المدعومة؟** Java 8 أو أعلى.

## ما هو تعيين تقويم MS Project؟
تعيين التقويم في MS Project يحدد أي الأيام تُعد أيام عمل، وعدد الساعات في كل يوم، وأي استثناءات خاصة مثل العطلات. هذه المعلومات توجه جدولة المهام، وتخصيص الموارد، والجدول الزمني العام للمشروع، مما يضمن أن الحسابات تحترم أنماط العمل الفعلية للمنظمة.

## لماذا تستخدم Aspose.Tasks لتعديل التقويم؟
توفر لك Aspose.Tasks تحكمًا برمجيًا في التقويمات دون تشغيل واجهة Microsoft Project. تعمل على أي نظام تشغيل يدعم Java، وتدعم **أكثر من 50 تنسيقًا للإدخال والإخراج**، ويمكنها معالجة **مشروعات مئات الصفحات دون تحميل الملف بالكامل إلى الذاكرة**، مما يجعلها مثالية لأتمتة الخادم.

## المتطلبات المسبقة
- **Java Development Kit (JDK) 8+** – قم بتنزيله من [موقع Oracle](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – احصل على أحدث ملف JAR من [صفحة تنزيل Aspose.Tasks](https://releases.aspose.com/tasks/java/).  
- بيئة تطوير متكاملة أو أداة بناء (Maven/Gradle) لإضافة ملف Aspose.Tasks JAR إلى مسار الفئات الخاص بك.

## استيراد الحزم
`Project`، `Calendar`، `WeekDay`، والفئات المرتبطة تعيش في مساحة الأسماء `com.aspose.tasks`. استوردها قبل بدء الترميز. تمثل فئة `Project` ملف MS Project، بينما تحدد `Calendar` قواعد وقت العمل، وتحدد `WeekDay` فترات العمل اليومية.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## دليل خطوة بخطوة

### الخطوة 1: إنشاء نسخة مشروع
فئة `Project` هي الكائن الأعلى مستوى الذي يحتوي على جميع بيانات المشروع، بما في ذلك التقويمات والمهام.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### الخطوة 2: تعريف تقويم جديد
كائن `Calendar` يخزن أوقات العمل، والاستثناءات، والعطلات للمشروع.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### الخطوة 3: إضافة أيام عمل قياسية (من الاثنين إلى الخميس)
`WeekDay` يحدد ساعات العمل ليوم معين من الأسبوع.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### الخطوة 4: إضافة أيام عمل في عطلة نهاية الأسبوع
إذا كان مشروعك يعمل في عطلات نهاية الأسبوع، أضف السبت والأحد كأيام عمل عادية. هذا يوضح **إضافة أيام عمل في عطلة نهاية الأسبوع**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### الخطوة 5: تعيين يوم عمل قصير مخصص (الجمعة)
قم بتكوين يوم الجمعة بنوبة صباحية (9 ص‑12 م) ونوبة بعد ظهرية (1 م‑4 م) لتوضيح **تعيين ساعات العمل اليومية** ويوم عمل قصير مخصص.

```java
WeekDay myWeekDay = new WeekDay(DayType.Friday);
WorkingTime wt1 = new WorkingTime(
    new GregorianCalendar(1, java.util.Calendar.JANUARY, 1, 9, 0, 0).getTime(),
    new GregorianCalendar(1, java.util.Calendar.JANUARY, 1, 12, 0, 0).getTime()
);
WorkingTime wt2 = new WorkingTime(
    new GregorianCalendar(1, java.util.Calendar.JANUARY, 1, 13, 0, 0).getTime(),
    new GregorianCalendar(1, java.util.Calendar.JANUARY, 1, 16, 0, 0).getTime()
);
myWeekDay.getWorkingTimes().add(wt1);
myWeekDay.getWorkingTimes().add(wt2);
myWeekDay.setDayWorking(true);
cal.getWeekDays().add(myWeekDay);
```

### الخطوة 6: حفظ المشروع كملف XML
تحدد تعداد `SaveFileFormat` تنسيق الملف المستخدم عند حفظ المشروع.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## المشكلات الشائعة والحلول
| المشكلة | الحل |
|-------|----------|
| **لم يتم تطبيق أوقات العمل** | تأكد من استدعاء `setDayWorking(true)` على كل `WeekDay` مخصص. |
| **الملف غير موجود عند الحفظ** | تحقق من أن `dataDir` يشير إلى مجلد موجود وأن التطبيق لديه أذونات كتابة. |
| **التقويم غير منعكس في المهام** | قم بتعيين التقويم الذي تم إنشاؤه حديثًا إلى الموارد أو المهام باستخدام `task.setCalendar(cal)`. |

## الأسئلة المتكررة

**س: هل يمكنني تعريف أيام غير عمل مخصصة باستخدام Aspose.Tasks للغة Java؟**  
ج: نعم. اضبط الخاصية `DayWorking` إلى `false` لأي `WeekDay` تريد اعتباره يومًا غير عمل.

**س: كيف يمكنني إضافة عطلات أو استثناءات على مستوى الشركة؟**  
ج: أنشئ كائنات `CalendarException`، حدد تواريخ الاستثناء، وأضفها إلى `cal.getExceptions()`.

**س: هل المكتبة متوافقة مع إصدارات MS Project القديمة؟**  
ج: بالطبع. تدعم Aspose.Tasks صيغ MPP وMPT وXML عبر إصدارات متعددة من Project.

**س: هل يمكنني تعديل تقويم موجود في مشروع مستورد؟**  
ج: حمّل المشروع باستخدام `new Project("existing.mpp")`، استرجع التقويم المطلوب، أجرِ التغييرات، ثم احفظ.

**س: هل تتعامل Aspose.Tasks مع المهام المتكررة أيضًا؟**  
ج: نعم، يمكنك إنشاء وتعديل المهام المتكررة باستخدام فئة `RecurringTask`.

## الخاتمة
أنت الآن تعرف **كيفية تعيين التقويم** في MS Project، وتحديد أيام الأسبوع، وإضافة أيام عمل في عطلة نهاية الأسبوع، وتكوين جدول قصير ليوم الجمعة — كل ذلك باستخدام Aspose.Tasks للغة Java. احفظ النتيجة كملف XML ودمج منطق التقويم في أي حل لإدارة المشاريع مبني على Java.

---

**آخر تحديث:** 2026-12-14  
**تم الاختبار مع:** Aspose.Tasks for Java 24.11  
**المؤلف:** Aspose

## دروس ذات صلة

- [إضافة تقويم إلى المشروع باستخدام Aspose.Tasks للغة Java](/tasks/java/calendars/create/)
- [تحديد أيام العمل وساعات العمل باستخدام Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [إضافة عطلات إلى التقويم وحفظه كملف MPP باستخدام Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
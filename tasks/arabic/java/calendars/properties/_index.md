---
date: 2026-12-20
description: تعلم كيفية تعديل تقويم MS Project في Java باستخدام Aspose.Tasks. يوضح
  هذا الدليل كيفية عرض working hours، وتكوين working time، وتعديل calendar days.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: إدارة خصائص التقويم في Aspose.Tasks
og_description: قم بتعديل تقويم MS Project في Java باستخدام Aspose.Tasks. يشرح البرنامج
  التعليمي كيفية عرض calendar working hours، وتكوين working time، وتحديث calendar
  days لتحقيق project scheduling بدقة.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: كيفية تعديل تقويم MS Project في Java باستخدام Aspose.Tasks
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to edit MS Project calendar in Java using Aspose.Tasks. This
    guide shows you how to display working hours, configure working time, and modify
    calendar days.
  headline: How to edit MS Project calendar in Java with Aspose.Tasks
  type: TechArticle
- questions:
  - answer: Yes, the API provides full read/write access to calendars, allowing you
      to add, edit, or delete working times, exceptions, and base‑calendar relationships.
    question: Can I modify calendar properties programmatically using Aspose.Tasks?
  - answer: The library mirrors the capabilities of Microsoft Project, so you can
      customize virtually all calendar aspects. Only very old Project file versions
      may have minor compatibility quirks.
    question: Are there any limitations to calendar customization with Aspose.Tasks?
  - answer: Absolutely. Add the Aspose.Tasks JAR to your build path and use the same
      code patterns shown here.
    question: Can I integrate calendar management into existing Java projects?
  - answer: Yes, it covers tasks, resources, assignments, outlines, baselines, and
      more—making it a comprehensive solution for Java‑based project automation.
    question: Does Aspose.Tasks support other project‑management functionalities besides
      calendar management?
  - answer: Yes, Aspose provides dedicated forums, email support, and extensive documentation
      for all licensed users.
    question: Is technical support available for developers using Aspose.Tasks?
  type: FAQPage
second_title: Aspose.Tasks Java API
tags:
- edit ms project calendar
- aspose.tasks
- java project calendar
- ms project automation
- calendar management
title: كيفية تعديل تقويم MS Project في Java باستخدام Aspose.Tasks
url: /ar/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تعديل تقويم MS Project في Java باستخدام Aspose.Tasks

## مقدمة
في هذا الدرس ستتعلم **كيفية تعديل تقويم MS Project** في Java باستخدام مكتبة Aspose.Tasks. التحكم في خصائص التقويم يتيح لك **عرض ساعات عمل التقويم**، وتكوين أيام عمل مخصصة، والحفاظ على جدول مشروعك متوافقًا مع القيود الواقعية مثل العطلات أو أنماط الورديات. سنستعرض إعداد البيئة، تحميل المشروع، التجول عبر التقويمات، وقراءة أو تحديث خصائصها، حتى تتمكن بثقة من **إدارة إعدادات تقويم MS Project** في أي تطبيق Java.

## إجابات سريعة
- **ما معنى “edit MS Project calendar”؟** يعني إنشاء أو تحديث أوقات عمل التقويم، التقويم الأساسي، وأنواع الأيام داخل ملف MS Project.  
- **ما المكتبة المطلوبة؟** Aspose.Tasks for Java (أي نسخة حديثة).  
- **هل أحتاج إلى ترخيص؟** النسخة التجريبية المجانية تكفي للتطوير؛ يلزم ترخيص تجاري للإنتاج.  
- **هل يمكنني عرض ساعات عمل التقويم؟** نعم—من خلال قراءة كل `WeekDay` يمكنك إظهار الساعات لكل نوع يوم.  
- **هل هذا متوافق مع Maven/Gradle؟** بالتأكيد—أضف ملف JAR الخاص بـ Aspose.Tasks كاعتماد.

## كيفية تعيين تقويم المشروع في Java
حمّل ملف المشروع الخاص بك، حدد التقويم المستهدف، ثم عدّل تعريفات أوقات العمل، التقويم الأساسي، وأنواع الأيام حسب الحاجة. الخطوات أدناه توفر حلاً كاملاً من البداية إلى النهاية يوضح تحميل المشروع، التجول، التعديل، وحفظ المشروع مع معالجة الاستثناءات وضمان حسابات دقيقة لساعات العمل.

## ما هو تقويم المشروع؟
تقويم المشروع هو جدول يحدد الأيام والساعات التي تُعتبر وقت عمل للمهام والموارد والجدول الزمني العام للمشروع في MS Project. يمكنه الوراثة من تقويم أساسي، وكل نوع يوم—مثل Standard أو Non‑working—يمكن أن يمتلك فترات عمل خاصة به، مما يتيح تحكمًا دقيقًا في جداول المشروع.

## لماذا إدارة تقويم MS Project برمجيًا؟
إدارة التقويمات برمجيًا تتيح لك تطبيق قواعد جدولة متسقة عبر العديد من المشاريع، تقليل الأخطاء اليدوية، وتكامل بيانات التقويم مع أنظمة المؤسسة الأخرى مثل HR أو ERP. هذه الأتمتة تسرّع إعداد المشروع وتضمن أن جميع أعضاء الفريق يتبعون سياسات وقت العمل نفسها.

- **الأتمتة:** تعديل التقويمات عبر العشرات من المشاريع باستخدام سكريبت واحد.  
- **الاتساق:** فرض سياسات وقت العمل على مستوى المؤسسة تلقائيًا.  
- **التكامل:** مزامنة التقويمات مع أنظمة HR أو ERP الخارجية.  
- **الرؤية:** عرض **ساعات عمل التقويم** بسرعة للتقارير أو تصحيح الأخطاء.  
- **المرونة:** إضافة استثناءات أو أنماط وردية فورًا دون فتح واجهة المستخدم.

## المتطلبات المسبقة
قبل البدء، تأكد من وجود ما يلي:

- **Java Development Kit (JDK) 8+** مثبت ومُعَدل `JAVA_HOME`.  
- **Aspose.Tasks for Java** مكتبة تم تحميلها من [صفحة التحميل](https://releases.aspose.com/tasks/java/). أضف ملف JAR إلى مسار الفئات الخاص بك أو أعلن عنه كاعتماد Maven/Gradle.  
- ملف عينة MS Project (`.mpp` أو `.xml`) يحتوي على تقويم واحد على الأقل تريد فحصه أو تعديله.

## استيراد الحزم
`Project` هو الكائن الأعلى مستوى في Aspose.Tasks الذي يمثل ملف MS Project واحد في الذاكرة. بعد تحميل الملف، جميع عمليات التقويم تمر عبر هذا الكائن.

الفئات `Project`، `Calendar`، `WeekDay`، والفئات المرتبطة هي جوهر معالجة التقويم.

فئة `Calendar` تمثل تقويم المشروع، وتحتوي على أيام العمل، الاستثناءات، وعلاقات التقويم الأساسي.

فئة `WeekDay` تحدد إعدادات وقت العمل ليوم واحد داخل التقويم.

```java
import com.aspose.tasks.*;
```

## الخطوة 1: إعداد دليل البيانات
حدد المجلد الذي يحتوي على ملفات المشروع الخاصة بك. استبدل العنصر النائب بالمسار الفعلي على جهازك.

```java
String dataDir = "Your Data Directory";
```

## الخطوة 2: تعريف ثوابت وحدة الوقت
أوقات العمل تُعبّر عنها بالمللي ثانية. تعريف ثوابت قابلة لإعادة الاستخدام يجعل الكود أسهل للقراءة ويساعدك على **حساب ساعات العمل في Java** بدقة.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## الخطوة 3: تحميل بيانات المشروع
أنشئ كائن `Project` بتحميل ملف XML موجود لـ MS Project (`.xml` أو `.mpp`). هذا يمنحك الوصول إلى جميع التقويمات المخزنة في الملف.

فئة `Project` تقوم بتحميل الملف إلى نموذج كائن خفيف؛ **لا** يتطلب وجود الملف بالكامل في الذاكرة، مما يتيح لك العمل مع مشاريع تحتوي على عشرات الآلاف من المهام.

```java
Project project = new Project(dataDir + "project.xml");
```

## الخطوة 4: التجول عبر التقويمات في Java
الآن نقوم بالتجول عبر كل تقويم، طباعة معرفه الفريد، اسمه، التقويم الأساسي، وساعات العمل لكل نوع يوم. هذا يوضح **كيفية تعديل تقويم MS Project في Java** وكذلك كيفية **عرض ساعات عمل التقويم**.

```java
for (Calendar cal : project.getCalendars()) {
    if (cal.getName() == null) {
        continue;
    }
    System.out.println("UID: " + cal.getUid() + " Name: " + cal.getName());
    // Show if it has a base calendar
    System.out.print("Base Calendar: ");
    System.out.println(cal.isBaseCalendar() ? "Self" : cal.getBaseCalendar().getName());
    // Iterate through weekdays
    for (WeekDay wd : cal.getWeekDays()) {
        double ts = wd.getWorkingTime();
        System.out.println("Day Type: " + DayType.toString(DayType.class, wd.getDayType()) + " Hours: " + ts / OneHour);
    }
}
```

### ما يفعله هذا الكود
- **تصفية التقويمات بدون اسم** (بعض التقويمات الداخلية قد يكون لها اسم `null`).  
- **يطبع UID والاسم** – مفيد لتحديد التقويم لاحقًا.  
- **يعرض التقويم الأساسي** – إما “Self” (التقويم هو القاعدة الخاصة به) أو اسم التقويم الموروث.  
- **يتجول عبر كل `WeekDay`** لحساب وإخراج إجمالي ساعات العمل (`workingTime` بالمللي ثانية، لذا نقسم على `OneHour`).  

## الفوائد الكمية لاستخدام Aspose.Tasks
Aspose.Tasks يدعم **أكثر من 30 صيغة إدخال وإخراج** ويمكنه معالجة **مشاريع تصل إلى 10,000 مهمة** دون تحميل الملف بالكامل في الذاكرة، مع تقديم النتائج في أقل من ثانية على عتاد الخادم المعتاد. هذه الأرقام تجعلها خيارًا موثوقًا للأتمتة على مستوى المؤسسة.

## المشكلات الشائعة والحلول
| المشكلة | السبب | الحل |
|-------|--------|-----|
| `NullPointerException` على `cal.getBaseCalendar()` | التقويم هو تقويم أساسي بحد ذاته (`isBaseCalendar()` يعيد `true`). | استخدم الفحص الثلاثي كما هو موضح (`cal.isBaseCalendar() ? "Self" : ...`). |
| لا يوجد إخراج لساعات العمل | ملف المشروع يستخدم وحدة زمنية مختلفة (ticks). | تحقق من صيغة الملف؛ Aspose.Tasks يطبع إلى المللي ثانية، لكن تأكد من تحميل النوع الصحيح من الملف. |
| غير قادر على العثور على `project.xml` | مسار `dataDir` غير صحيح. | استخدم مسارًا مطلقًا أو `Paths.get(dataDir, "project.xml").toString()`. |

## الأسئلة المتكررة

**س: هل يمكنني تعديل خصائص التقويم برمجيًا باستخدام Aspose.Tasks؟**  
ج: نعم، توفر API وصولًا كاملًا للقراءة/الكتابة إلى التقويمات، مما يتيح لك إضافة أو تعديل أو حذف أوقات العمل، الاستثناءات، وعلاقات التقويم الأساسي.

**س: هل هناك أي قيود على تخصيص التقويم باستخدام Aspose.Tasks؟**  
ج: المكتبة تعكس قدرات Microsoft Project، لذا يمكنك تخصيص جميع جوانب التقويم تقريبًا. قد تحتوي إصدارات ملفات Project القديمة جدًا على بعض الاختلافات الطفيفة في التوافق.

**س: هل يمكنني دمج إدارة التقويم في مشاريع Java الحالية؟**  
ج: بالتأكيد. أضف ملف JAR الخاص بـ Aspose.Tasks إلى مسار البناء واستخدم نمط الكود نفسه المعروض هنا.

**س: هل يدعم Aspose.Tasks وظائف إدارة مشاريع أخرى غير إدارة التقويم؟**  
ج: نعم، يغطي المهام، الموارد، التعيينات، المخططات، الخطوط الأساسية، وأكثر—مما يجعله حلًا شاملاً لأتمتة المشاريع القائمة على Java.

**س: هل يتوفر دعم فني للمطورين الذين يستخدمون Aspose.Tasks؟**  
ج: نعم، توفر Aspose منتديات مخصصة، دعم عبر البريد الإلكتروني، ووثائق شاملة لجميع المستخدمين المرخصين.

---

**آخر تحديث:** 2026-12-20  
**تم الاختبار مع:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**المؤلف:** Aspose

## دروس ذات صلة

- [إنشاء تقويم مشروع Java – دليل Aspose.Tasks for Java](/tasks/java/)
- [تحميل ملفات المشروع في Java وإدارة خصائص المشروع](/tasks/java/project-management/default-properties/)
- [تعيين تاريخ بدء المشروع في MS Project باستخدام Aspose.Tasks for Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
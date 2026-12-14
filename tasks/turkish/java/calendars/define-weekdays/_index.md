---
date: 2026-12-14
description: Aspose.Tasks for Java kullanarak MS Project'te takvim nasıl ayarlanır,
  günlük çalışma saatleri nasıl belirlenir ve hafta sonu çalışma günleri nasıl eklenir
  öğrenin. Projeyi sadece birkaç satır kodla XML olarak kaydedin.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: MS Project'te takvim nasıl ayarlanır ve hafta içi günleri tanımlanır
og_description: Aspose.Tasks for Java kullanarak MS Project'te takvim nasıl ayarlanır,
  hafta içi günleri nasıl tanımlanır ve hafta sonu çalışma günleri nasıl eklenir öğrenin.
  Adım adım rehberi izleyin ve XML olarak kaydedin.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: MS Project'te takvim nasıl ayarlanır – Java rehberi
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
title: MS Project'te takvim nasıl ayarlanır ve hafta içi günleri tanımlanır
url: /tr/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# MS Project'te takvim nasıl ayarlanır ve hafta içi günleri nasıl tanımlanır

In this tutorial you’ll learn **how to set calendar** in an MS Project file programmatically, define weekdays, and configure custom working days using the Aspose.Tasks library for Java. Whether you’re building a scheduling engine, integrating with ERP systems, or need to generate a project plan without opening Microsoft Project, the steps below show you how to create a calendar, set daily working hours, and add weekend working days in just a few lines of code.

## Hızlı cevaplar
- **Gerekli kütüphane nedir?** Aspose.Tasks for Java.  
- **Hafta sonu çalışma günleri ekleyebilir miyim?** Evet – sadece Cumartesi ve Pazar'ı çalışma günü olarak işaretleyin.  
- **Projeyi nasıl kaydederim?** `prj.save(..., SaveFileFormat.Xml)` metodunu çağırın.  
- **Lisans gerekli mi?** Değerlendirme için ücretsiz deneme çalışır; üretim kullanımı için lisans gereklidir.  
- **Hangi Java sürümü destekleniyor?** Java 8 veya üzeri.

## MS Project'te takvim ayarlama nedir?
Setting the calendar in MS Project determines which days count as working days, how many hours each day contains, and any special exceptions such as holidays. This information drives task scheduling, resource allocation, and overall project timelines, ensuring that calculations respect the organization’s actual work patterns.

## Takvim manipülasyonu için Aspose.Tasks neden kullanılmalı?
Aspose.Tasks gives you programmatic control over calendars without launching the Microsoft Project UI. It runs on any operating system that supports Java, supports **more than 50 input and output formats**, and can process **multi‑hundred‑page projects without loading the entire file into memory**, making it ideal for server‑side automation.

## Önkoşullar
- **Java Development Kit (JDK) 8+** – [Oracle web sitesinden](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) indirin.  
- **Aspose.Tasks for Java** – en son JAR dosyasını [Aspose.Tasks indirme sayfasından](https://releases.aspose.com/tasks/java/) edinin.  
- Bir IDE veya yapı aracı (Maven/Gradle) kullanarak Aspose.Tasks JAR dosyasını sınıf yolunuza ekleyin.

## Paketleri içe aktar
`Project`, `Calendar`, `WeekDay`, and related classes live in the `com.aspose.tasks` namespace. Import them before you start coding. The `Project` class represents an MS Project file, while `Calendar` defines working time rules, and `WeekDay` specifies daily work periods.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Adım adım kılavuz

### Adım 1: bir proje örneği oluşturun
The `Project` class is the top‑level object that holds all project data, including calendars and tasks.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### Adım 2: yeni bir takvim tanımlayın
The `Calendar` object stores working times, exceptions, and holidays for the project.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### Adım 3: standart çalışma günlerini ekleyin (Pazartesi‑Perşembe)
A `WeekDay` defines the working hours for a specific day of the week.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### Adım 4: hafta sonu çalışma günlerini ekleyin
If your project runs on weekends, add Saturday and Sunday as regular working days. This demonstrates **add weekend working days**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### Adım 5: özel kısa bir çalışma günü ayarlayın (Cuma)
Configure Friday with a morning shift (9 am‑12 pm) and an afternoon shift (1 pm‑4 pm) to illustrate **set daily working hours** and a custom short workday.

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

### Adım 6: projeyi XML olarak kaydedin
The `SaveFileFormat` enum specifies the file format used when saving a project.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Yaygın sorunlar ve çözümler
| Sorun | Çözüm |
|-------|----------|
| **Çalışma saatleri uygulanmadı** | Her özel `WeekDay` üzerinde `setDayWorking(true)` çağrıldığından emin olun. |
| **Kaydedilirken dosya bulunamadı** | `dataDir`'in mevcut bir klasöre işaret ettiğini ve uygulamanın yazma iznine sahip olduğunu doğrulayın. |
| **Takvim görevlerde yansımıyor** | Yeni oluşturulan takvimi kaynaklara veya görevlere `task.setCalendar(cal)` kullanarak atayın. |

## Sıkça Sorulan Sorular

**Q: Aspose.Tasks for Java kullanarak özel çalışmayan günler tanımlayabilir miyim?**  
A: Evet. İstediğiniz herhangi bir `WeekDay` için `DayWorking` özelliğini `false` yapın.

**Q: Tatil günleri veya şirket çapında istisnalar nasıl eklenir?**  
A: `CalendarException` nesneleri oluşturun, istisna tarihlerini belirleyin ve bunları `cal.getExceptions()` koleksiyonuna ekleyin.

**Q: Kütüphane eski MS Project sürümleriyle uyumlu mu?**  
A: Kesinlikle. Aspose.Tasks, birden çok Project sürümünde MPP, MPT ve XML formatlarını destekler.

**Q: İçe aktarılan bir projedeki mevcut takvimi değiştirebilir miyim?**  
A: `new Project("existing.mpp")` ile projeyi yükleyin, istediğiniz takvimi alın, değişiklikleri yapın ve kaydedin.

**Q: Aspose.Tasks yinelemeli görevleri de yönetebiliyor mu?**  
A: Evet, `RecurringTask` sınıfını kullanarak yinelemeli görevler oluşturabilir ve düzenleyebilirsiniz.

## Sonuç
You now know **how to set calendar** in MS Project, define weekdays, add weekend working days, and configure a short Friday schedule—all with Aspose.Tasks for Java. Save the result as XML and integrate the calendar logic into any Java‑based project‑management solution.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.11  
**Author:** Aspose

## İlgili öğreticiler

- [Aspose.Tasks for Java ile projeye takvim ekleme](/tasks/java/calendars/create/)
- [Aspose.Tasks ile Çalışma Günleri ve Çalışma Saatlerini Belirleme](/tasks/java/calendars/working-hours/)
- [Aspose.Tasks ile Takvime Tatil Ekleyin ve MPP Olarak Kaydedin](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
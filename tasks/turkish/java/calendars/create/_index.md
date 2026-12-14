---
date: 2026-12-14
description: Aspose.Tasks for Java ile MS Project'e programlı olarak calendar eklemeyi
  öğrenin, schedule'ları özelleştirin ve projeyi XML olarak dışa aktarın.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Aspose.Tasks kullanarak Project'e calendar ekle
og_description: Aspose.Tasks for Java ile MS Project'e programlı olarak calendar eklemeyi
  öğrenin, schedule'ları özelleştirin ve projeyi XML olarak dışa aktarın.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Aspose.Tasks for Java ile MS Project'e calendar ekleme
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
title: Aspose.Tasks for Java ile MS Project'e calendar ekleme
url: /tr/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# MS Project'e Aspose.Tasks for Java ile takvim ekleme

## Giriş
Modern proje‑yönetimi iş akışlarında, **takvim ekleme** programatik olarak sıkça ihtiyaç duyulan bir konudur ve saatler süren manuel düzenlemeyi ortadan kaldırabilir. Aspose.Tasks for Java, masaüstü istemcisini hiç başlatmadan Microsoft Project dosyalarını manipüle etmenizi sağlayan temiz, tip‑güvenli bir API sunar. Bu öğreticide bir takvim eklemeyi, çalışma günlerini özelleştirmeyi ve projeyi XML olarak kaydetmeyi birkaç basit Java ifadesiyle öğreneceksiniz.

## Hızlı Yanıtlar
- **MS Project'te “takvim ekleme” ne anlama gelir?**  
  Kod aracılığıyla bir Microsoft Project dosyasına yeni bir çalışma zamanı tanımı (takvim) eklemek anlamına gelir.  
- **Bu yeteneği sağlayan kütüphane hangisidir?**  
  Aspose.Tasks for Java, takvimleri yönetmek için `Calendar` sınıfı ve `Project` konteynerini sağlar.  
- **Geliştirme için lisansa ihtiyacım var mı?**  
  Test için geçici bir değerlendirme lisansı yeterlidir; üretim kullanımı için tam lisans gereklidir.  
- **Sonucu XML olarak dışa aktarabilir miyim?**  
  Evet—projeyi XML temsiline dönüştürmek için `SaveFileFormat.Xml` kullanın.  
- **Temel önkoşullar nelerdir?**  
  Java JDK 8+ ve sınıf yolunuzda Aspose.Tasks for Java JAR'ı.

## MS Project takvimi oluşturmak nedir?
MS Project takvimi oluşturmak, bir Project dosyasına yeni bir takvim tanımı eklemek, çalışma günlerini, istisnaları ve günlük çalışma saatlerini belirlemek ve ardından bu takvimi görev, kaynak veya tüm proje seviyesinde atayarak zamanlama hesaplamalarının tanımlı çalışma zamanına göre yapılmasını sağlamaktır.

## Projeye takvim eklemek için Aspose.Tasks for Java neden kullanılmalı?
Aspose.Tasks for Java, Microsoft Project'i kurmadan takvim eklemenizi sağlar, 2007‑2021 (5 sürüm üzeri) arasındaki tüm Project sürümlerini destekler ve **12** farklı formatta—XML, MPP, P6 dahil—dışa aktarım yapabilir; bu da toplu takvim otomasyonunu herhangi bir sunucuda mümkün kılar. Ayrıca kaynaklar, görevler ve özel alanlar için zengin API seti sunarak geliştiricilerin manuel müdahale olmadan uçtan uca proje‑yönetimi çözümleri oluşturmasını sağlar.

## Önkoşullar
- **Java Development Kit (JDK) 8 veya daha yeni** yüklü ve yapılandırılmış.  
- **Aspose.Tasks for Java** kütüphanesi – [resmi web sitesinden](https://releases.aspose.com/tasks/java/) indirin ve JAR'ı projenizin sınıf yoluna ekleyin.  
- Tercih ettiğiniz bir IDE veya yapı aracı (Maven/Gradle).

## Adım adım kılavuz

### Adım 1: Gerekli Aspose.Tasks paketini içe aktarın
`import com.aspose.tasks.*;` Aspose.Tasks sınıflarını kapsam içine getirir, böylece projeler ve takvimlerle çalışabilirsiniz.

```java
import com.aspose.tasks.*;
```

### Adım 2: veri dizini yolunu ayarlayın
Oluşturulacak proje dosyasının nereye yazılacağını tanımlayın. Yer tutucuyu makinenizdeki mutlak ya da göreli bir yol ile değiştirin.

```java
String dataDir = "Your Data Directory";
```

### Adım 3: yeni bir Project örneği oluşturun
`Project` sınıfı, bellekte bir Microsoft Project dosyasını temsil eden temel nesnedir.

```java
Project prj = new Project();
```

### Adım 4: eklemek istediğiniz takvimleri tanımlayın
`Calendar` sınıfı, bir proje için çalışma günleri, istisnalar ve çalışma saatleri içeren bir program tanımlar.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Pro tip:** Bir takvim ekledikten sonra `cal1.getWeekDays().add(...)` ile çalışma günlerini özelleştirebilir ve `cal1.getBaseCalendar().setWorkingTime(...)` ile günlük çalışma saatlerini ayarlayabilirsiniz.

### Adım 5: projeyi kaydedin (projeyi XML olarak kaydet)
`SaveFileFormat.Xml` Aspose.Tasks'e projeyi XML formatında yazmasını söyler.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Adım 6: tamamlanma mesajını göster
Kullanıcıya işlemin başarıyla tamamlandığını bildirin.

```java
System.out.println("Process completed Successfully");
```

Bu altı özlü adımı izleyerek **bir projeye takvim eklemiş** ve sonucu XML dosyası olarak kaydetmiş oldunuz.

## Yaygın sorunlar ve çözümler
| Sorun | Sebep | Çözüm |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | Project nesnesi doğru şekilde başlatılmamış. | `new Project()` çağrısının takvimlere erişmeden önce yapıldığından emin olun. |
| **File not found when saving** | `dataDir` var olmayan bir klasöre işaret ediyor. | Önce klasörü oluşturun veya mutlak bir yol kullanın. |
| **Calendar name appears as “no info”** | Örnekte yer tutucu adlar kullanıldı. | Takvimi yansıtacak anlamlı adlarla değiştirin (ör. “ABD Tatil Takvimi”). |
| **Saved XML cannot be opened in MS Project** | Eski bir Aspose.Tasks sürümü kullanılıyor. | En son Aspose.Tasks for Java sürümüne güncelleyin. |

## Sıkça Sorulan Sorular

**S: Aspose.Tasks birden fazla istisna içeren karmaşık takvimleri yönetebilir mi?**  
C: Evet – bir takvim ekledikten sonra `WeekDay` sınıfı (haftanın tek bir gününü ve çalışma zamanını temsil eder) ve `Exception` sınıfı (tarihe özgü takvim istisnasını temsil eder) kullanarak istisnalar, çalışma saatleri ve çalışılmayan günler tanımlayabilirsiniz.

**S: Yeni takvimi belirli görevlere atamak mümkün mü?**  
C: Kesinlikle. `prj.getRootTask().getChildren().add("Task Name")` ile bir görev alın ve `task.set(Tsk.CALENDAR, cal3);` ile takvimi göreve atayın. `Tsk.CALENDAR` bir görev özelliği anahtarıdır ve takvimi göreve bağlar.

**S: Kütüphane MPP gibi diğer formatlarda kaydetmeyi destekliyor mu?**  
C: Evet. İhtiyaca göre `SaveFileFormat.Xml` yerine `SaveFileFormat.Mpp` veya `SaveFileFormat.P6` kullanabilirsiniz; Aspose.Tasks **12** çıktı formatını destekler.

**S: Geliştirme sürümleri için lisansa ihtiyacım var mı?**  
C: Test için geçici bir değerlendirme lisansı yeterlidir; üretim dağıtımları için tam lisans gereklidir.

**S: Sorun yaşarsam nereden yardım alabilirim?**  
C: Aspose.Tasks topluluk forumu mükemmel bir kaynaktır: [Aspose.Tasks forumu](https://forum.aspose.com/c/tasks/15).

---

**Son Güncelleme:** 2026-12-14  
**Test Edilen Sürüm:** Aspose.Tasks for Java 24.12 (yazım anındaki en yeni sürüm)  
**Yazar:** Aspose  



## İlgili Eğitimler

- [MS Project Takvimlerinde Hafta Günlerini Tanımlama – Aspose.Tasks Java](/tasks/java/calendars/)
- [Aspose.Tasks ile Java’da Proje Takvimini Ayarlama](/tasks/java/calendars/properties/)
- [Aspose.Tasks for Java ile Özel Takvim İstisnaları Oluşturma](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
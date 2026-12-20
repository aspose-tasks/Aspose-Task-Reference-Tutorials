---
date: 2026-12-20
description: Java'da varsayılan takvim aspose.tasks eklemeyi öğrenin. Bu adım adım
  kılavuz, standart bir MS Project takvimi oluşturmayı, varsayılan olarak ayarlamayı
  ve proje dosyasını hızlıca kaydetmeyi gösterir.
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: Aspose.Tasks ile varsayılan takvim ekleme
og_description: Java'da varsayılan takvim aspose.tasks eklemeyi öğrenin. Standart
  bir MS Project takvimi oluşturun, varsayılan olarak ayarlayın ve dosyayı dakikalar
  içinde kaydedin.
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: Java'da varsayılan takvim aspose.tasks ekleme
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
title: Java'da varsayılan takvim aspose.tasks ekleme
url: /tr/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da varsayılan takvim aspose.tasks ekleme

## Giriş
Bu öğreticide, Aspose.Tasks for Java kütüphanesini kullanarak bir Microsoft Project dosyasına **how to add default calendar aspose.tasks** eklemeyi öğreneceksiniz. Standart bir MS Project takvimi oluşturmayı, bunu varsayılan (standard) takvim olarak yükseltmeyi ve proje dosyasını kaydetmeyi adım adım göstereceğiz. Sonunda, takvim oluşturmayı herhangi bir Java tabanlı proje yönetimi çözümüne entegre edebileceksiniz.

## Hızlı cevaplar
- **“standard calendar” ne anlama geliyor?** Bu, özel bir takvim atanmamış görevler için uygulanan varsayılan çalışma zamanı tanımını ifade eder.  
- **Hangi kütüphane gereklidir?** Aspose.Tasks for Java – Microsoft Project yüklü olmadan çalışan saf Java API'si.  
- **Lisans gerekli mi?** Geliştirme için ücretsiz deneme sürümü çalışır; üretim dağıtımları için ticari lisans gereklidir.  
- **Hangi dosya formatı üretilir?** XML tabanlı bir Microsoft Project dosyası (`.xml`).  
- **Uygulama ne kadar sürer?** Temel bir takvim kurulumu için yaklaşık 5‑10 dakika.

## Varsayılan takvim aspose.tasks nasıl eklenir?
`Project`, bir Microsoft Project dosyasını temsil eden Aspose.Tasks nesnesidir. `Calendar`, proje için bir çalışma zamanı takvimini modeller. Yeni bir `Project` nesnesi yükleyin, “My Cal” adlı bir `Calendar` oluşturun, üzerine `makeStandardCalendar()` çağırın ve ardından projeyi kaydedin. Bu sıralama takvimi oluşturur, projeyi varsayılan takvim olarak işaretler ve dosyayı birkaç satır Java kodu ile diske yazar.

## Microsoft Project'te standart takvim nedir?
Standart takvim, bir projenin varsayılan çalışma günlerini ve saatlerini tanımlar; genellikle Pazartesi’den Cuma’ya, sabah 8’den akşam 5’e kadar. Bir standart takvim eklediğinizde, özel takvim atanmamış tüm görevler bu çalışma zamanlarını devralır ve proje boyunca tutarlı bir zamanlama sağlanır.

## Takvim oluşturmak için neden Aspose.Tasks kullanmalı?
Aspose.Tasks for Java, **50+ giriş ve çıkış formatını** destekler ve tüm dosyayı belleğe yüklemeden **10.000'e kadar görev** içeren projeleri işleyebilir. Bu saf Java kütüphanesi, Project dosyası oluşturmayı sunucularda, CI hatlarında veya herhangi bir Java uygulamasında otomatikleştirmenizi sağlar; lisanslı bir Microsoft Project kurulumuna ihtiyaç duymaz.

## Önkoşullar
Başlamadan önce, aşağıdakilerin hazır olduğundan emin olun:

### Java Development Kit (JDK) kurulumu
Oracle web sitesinden veya bir OpenJDK dağıtımından en son JDK'yı kurun.

### Aspose.Tasks for Java kütüphanesi
Kütüphaneyi [download page](https://releases.aspose.com/tasks/java/) adresinden indirin. JAR dosyasını projenizin sınıf yoluna ekleyin.

## Paketleri içe aktar
Bu öğretici için yalnızca bir içe aktarma gerekir:

```java
import com.aspose.tasks.*;
```

## Adım adım kılavuz

### Adım 1: veri dizinini ayarla
Oluşturulan proje dosyasının nereye kaydedileceğini tanımlayın.

```java
String dataDir = "Your Data Directory";
```

`"Your Data Directory"` ifadesini makinenizdeki mutlak yol ile değiştirin (örnek: `C:/Projects/Output/`).

### Adım 2: bir proje örneği oluştur
`Project`, Aspose.Tasks'ın bellek içinde tek bir Microsoft Project dosyasını temsil eden üst‑seviye nesnesidir. Örneğini oluşturmak, takvimler, görevler, kaynaklar ve diğer proje verileri için bir kapsayıcı sağlar.

```java
Project project = new Project();
```

### Adım 3: takvimi tanımla ve standart yap
`Calendar`, bir çalışma zamanı takvimini modelleyen sınıftır. **“My Cal”** adlı yeni bir takvim ekleyip `makeStandardCalendar` metodunu çağırmak, onu tüm proje için varsayılan takvim olarak yükseltir.

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **Pro tip:** `makeStandardCalendar` yöntemi, sağlanan takvimi proje için otomatik olarak varsayılan olarak işaretler; bu, **add default calendar** işlevselliğini eklemek istediğinizde tam olarak ihtiyacınız olan şeydir.

### Adım 4: projeyi kaydet
`SaveFileFormat`, bir proje kaydedilirken kullanılacak dosya formatını belirten bir enum'dur. Projeyi (yeni takvim dahil) bir XML dosyasına kalıcı olarak kaydedin.

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

Farklı bir Project sürümü tercih ediyorsanız dosya adını veya formatını (`SaveFileFormat.Pp`) değiştirebilirsiniz.

### Adım 5: tamamlanma mesajını göster
İşlemin hatasız tamamlandığını gösteren görsel bir ipucu verin.

```java
System.out.println("Process completed Successfully");
```

## Yaygın sorunlar ve çözümler
| Sorun | Neden | Çözüm |
|-------|-------|------|
| **Dosya bulunamadı** | `dataDir`, var olmayan bir klasöre işaret ediyor | Klasörü oluşturun veya mutlak bir yol kullanın |
| **Lisans istisnası** | Üretimde geçerli bir Aspose.Tasks lisansı olmadan çalıştırmak | Bir lisans dosyası uygulayın: `License license = new License(); license.setLicense("Aspose.Tasks.lic");` |
| **Boş takvim** | Çalışma zamanı tanımlamaları eklemeyi unutmak | Özel saatlere ihtiyacınız varsa `cal1.getWeekDays().add(WeekDay.DayType.Monday)` vb. kullanın |

## Sıkça sorulan sorular

**Q: Aspose.Tasks tüm Microsoft Project sürümleriyle uyumlu mu?**  
A: Evet, Aspose.Tasks 2000'den en yeni sürümlere kadar geniş bir Microsoft Project sürüm yelpazesini destekler.

**Q: Takvim ayarlarını daha da özelleştirebilir miyim?**  
A: Kesinlikle! `WeekDay` ve `WorkingTime` sınıflarını kullanarak çalışma günlerini değiştirebilir, istisnalar ekleyebilir ve belirli çalışma zamanlarını tanımlayabilirsiniz.

**Q: Aspose.Tasks kurumsal düzeyde uygulamalar için uygun mu?**  
A: Kesinlikle. Kütüphane yüksek performanslı, ölçeklenebilir ortamlar için tasarlanmıştır ve büyük Project dosyaları için kapsamlı destek sunar.

**Q: Aspose.Tasks geliştiricilere teknik destek sağlıyor mu?**  
A: Evet, Aspose özel forumlar, bilet‑tabanlı destek ve kapsamlı belgeler sunarak sorunları hızlıca çözmenize yardımcı olur.

**Q: Satın almadan önce Aspose.Tasks'i deneyebilir miyim?**  
A: Evet, [Aspose web sitesinde](https://purchase.aspose.com/buy) bulunan ücretsiz deneme sürümünü inceleyebilir, tüm özellikleri taahhüt etmeden önce değerlendirebilirsiniz.

---

**Son Güncelleme:** 2026-12-20  
**Test Edilen Versiyon:** Aspose.Tasks for Java 24.12  
**Yazar:** Aspose

## İlgili öğreticiler

- [Aspose.Tasks for Java ile projeye takvim ekleme](/tasks/java/calendars/create/)
- [Aspose.Tasks ile Java'da Proje Takvimini Ayarlama](/tasks/java/calendars/properties/)
- [Aspose.Tasks for Java ile Özel Takvim İstisnaları Oluşturma](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
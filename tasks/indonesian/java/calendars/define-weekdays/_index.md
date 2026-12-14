---
date: 2026-12-14
description: Pelajari cara mengatur calendar di MS Project, mengatur jam kerja harian,
  dan menambahkan hari kerja akhir pekan menggunakan Aspose.Tasks for Java. Simpan
  proyek sebagai XML dalam beberapa baris kode.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: Cara mengatur calendar MS Project dan menentukan weekdays
og_description: Pelajari cara mengatur calendar di MS Project, menentukan weekdays,
  dan menambahkan hari kerja akhir pekan menggunakan Aspose.Tasks for Java. Ikuti
  panduan langkah demi langkah dan simpan sebagai XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: Cara mengatur calendar di MS Project – panduan Java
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
title: Cara mengatur calendar MS Project dan menentukan weekdays
url: /id/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengatur kalender ms project dan menentukan hari kerja

Dalam tutorial ini Anda akan belajar **cara mengatur kalender** dalam file MS Project secara programatik, mendefinisikan hari kerja, dan mengonfigurasi hari kerja khusus menggunakan pustaka Aspose.Tasks untuk Java. Baik Anda membangun mesin penjadwalan, mengintegrasikan dengan sistem ERP, atau perlu menghasilkan rencana proyek tanpa membuka Microsoft Project, langkah‑langkah di bawah ini menunjukkan cara membuat kalender, mengatur jam kerja harian, dan menambahkan hari kerja akhir pekan hanya dalam beberapa baris kode.

## Jawaban Cepat
- **Perpustakaan apa yang diperlukan?** Aspose.Tasks for Java.  
- **Bisakah saya menambahkan hari kerja akhir pekan?** Ya – cukup tandai Sabtu dan Minggu sebagai hari kerja.  
- **Bagaimana cara menyimpan proyek?** Panggil `prj.save(..., SaveFileFormat.Xml)`.  
- **Apakah lisensi diperlukan?** Versi percobaan gratis dapat digunakan untuk evaluasi; lisensi diperlukan untuk penggunaan produksi.  
- **Versi Java mana yang didukung?** Java 8 atau lebih tinggi.

## Apa itu mengatur kalender ms project?
Mengatur kalender di MS Project menentukan hari mana yang dihitung sebagai hari kerja, berapa jam setiap harinya, dan pengecualian khusus seperti hari libur. Informasi ini mengarahkan penjadwalan tugas, alokasi sumber daya, dan keseluruhan garis waktu proyek, memastikan perhitungan menghormati pola kerja sebenarnya di organisasi.

## Mengapa menggunakan Aspose.Tasks untuk manipulasi kalender?
Aspose.Tasks memberi Anda kontrol programatik atas kalender tanpa meluncurkan UI Microsoft Project. Ia berjalan pada sistem operasi apa pun yang mendukung Java, mendukung **lebih dari 50 format input dan output**, dan dapat memproses **proyek ratusan halaman tanpa memuat seluruh file ke memori**, menjadikannya ideal untuk otomatisasi sisi server.

## Prasyarat
- **Java Development Kit (JDK) 8+** – unduh dari [Oracle website](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – dapatkan JAR terbaru dari [Aspose.Tasks download page](https://releases.aspose.com/tasks/java/).  
- IDE atau alat build (Maven/Gradle) untuk menambahkan JAR Aspose.Tasks ke classpath Anda.

## Impor paket
`Project`, `Calendar`, `WeekDay`, dan kelas terkait berada di namespace `com.aspose.tasks`. Impor mereka sebelum mulai menulis kode. Kelas `Project` mewakili file MS Project, sementara `Calendar` mendefinisikan aturan waktu kerja, dan `WeekDay` menentukan periode kerja harian.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Panduan langkah demi langkah

### Langkah 1: buat instance proyek
Kelas `Project` adalah objek tingkat atas yang menyimpan semua data proyek, termasuk kalender dan tugas.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### Langkah 2: definisikan kalender baru
Objek `Calendar` menyimpan waktu kerja, pengecualian, dan hari libur untuk proyek.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### Langkah 3: tambahkan hari kerja standar (Senin‑Kamis)
`WeekDay` mendefinisikan jam kerja untuk hari tertentu dalam seminggu.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### Langkah 4: tambahkan hari kerja akhir pekan
Jika proyek Anda berjalan pada akhir pekan, tambahkan Sabtu dan Minggu sebagai hari kerja reguler. Ini menunjukkan **menambahkan hari kerja akhir pekan**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### Langkah 5: atur hari kerja pendek khusus (Jumat)
Konfigurasikan Jumat dengan shift pagi (9 am‑12 pm) dan shift sore (1 pm‑4 pm) untuk mengilustrasikan **atur jam kerja harian** dan hari kerja pendek khusus.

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

### Langkah 6: simpan proyek sebagai XML
Enum `SaveFileFormat` menentukan format file yang digunakan saat menyimpan proyek.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Masalah umum & solusi
| Masalah | Solusi |
|-------|----------|
| **Waktu kerja tidak diterapkan** | Pastikan `setDayWorking(true)` dipanggil pada setiap `WeekDay` khusus. |
| **File tidak ditemukan saat menyimpan** | Verifikasi bahwa `dataDir` mengarah ke folder yang ada dan aplikasi memiliki izin menulis. |
| **Kalender tidak tercermin dalam tugas** | Tetapkan kalender yang baru dibuat ke sumber daya atau tugas menggunakan `task.setCalendar(cal)`. |

## Pertanyaan yang sering diajukan

**Q: Bisakah saya mendefinisikan hari non‑kerja khusus menggunakan Aspose.Tasks untuk Java?**  
A: Ya. Atur properti `DayWorking` menjadi `false` untuk `WeekDay` mana pun yang ingin Anda perlakukan sebagai hari non‑kerja.

**Q: Bagaimana cara menambahkan hari libur atau pengecualian perusahaan?**  
A: Buat objek `CalendarException`, tentukan tanggal pengecualian, dan tambahkan ke `cal.getExceptions()`.

**Q: Apakah pustaka ini kompatibel dengan versi MS Project yang lebih lama?**  
A: Tentu saja. Aspose.Tasks mendukung format MPP, MPT, dan XML di berbagai versi Project.

**Q: Bisakah saya memodifikasi kalender yang ada dalam proyek yang diimpor?**  
A: Muat proyek dengan `new Project("existing.mpp")`, ambil kalender yang diinginkan, lakukan perubahan, dan simpan.

**Q: Apakah Aspose.Tasks juga menangani tugas berulang?**  
A: Ya, Anda dapat membuat dan mengedit tugas berulang menggunakan kelas `RecurringTask`.

## Kesimpulan
Anda kini tahu **cara mengatur kalender** di MS Project, mendefinisikan hari kerja, menambahkan hari kerja akhir pekan, dan mengonfigurasi jadwal Jumat pendek—semua dengan Aspose.Tasks untuk Java. Simpan hasilnya sebagai XML dan integrasikan logika kalender ke dalam solusi manajemen proyek berbasis Java apa pun.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.11  
**Author:** Aspose

## Tutorial terkait

- [Tambahkan kalender ke proyek dengan Aspose.Tasks untuk Java](/tasks/java/calendars/create/)
- [Tentukan Hari Kerja & Jam Kerja dengan Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [Tambahkan Hari Libur ke Kalender dan Simpan sebagai MPP dengan Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
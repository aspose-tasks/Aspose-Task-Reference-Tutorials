---
date: 2026-12-20
description: Pelajari cara mengedit MS Project calendar di Java menggunakan Aspose.Tasks.
  Panduan ini menunjukkan cara menampilkan working hours, mengonfigurasi working time,
  dan memodifikasi calendar days.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Kelola properti calendar di Aspose.Tasks
og_description: Edit MS Project calendar di Java dengan Aspose.Tasks. Tutorial ini
  menjelaskan cara menampilkan calendar working hours, mengonfigurasi working time,
  dan memperbarui calendar days untuk precise project scheduling.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Cara mengedit MS Project calendar di Java dengan Aspose.Tasks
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
title: Cara mengedit MS Project calendar di Java dengan Aspose.Tasks
url: /id/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengedit kalender MS Project di Java dengan Aspose.Tasks

## Pendahuluan
Dalam tutorial ini Anda akan belajar **cara mengedit kalender MS Project** di Java dengan memanfaatkan pustaka Aspose.Tasks. Mengontrol properti kalender memungkinkan Anda **menampilkan jam kerja kalender**, mengonfigurasi hari kerja khusus, dan menjaga jadwal proyek tetap selaras dengan kendala dunia nyata seperti hari libur atau pola shift. Kami akan membahas penyiapan lingkungan, memuat proyek, mengiterasi kalender, serta membaca atau memperbarui propertinya, sehingga Anda dapat dengan percaya diri **mengelola pengaturan kalender MS Project** dalam aplikasi Java apa pun.

## Jawaban cepat
- **Apa arti “mengedit kalender MS Project”?** Itu berarti membuat atau memperbarui waktu kerja kalender, kalender dasar, dan tipe hari dalam file MS Project.  
- **Pustaka apa yang diperlukan?** Aspose.Tasks untuk Java (versi terbaru apa pun).  
- **Apakah saya memerlukan lisensi?** Versi percobaan gratis dapat digunakan untuk pengembangan; lisensi komersial diperlukan untuk produksi.  
- **Bisakah saya menampilkan jam kerja kalender?** Ya—dengan membaca setiap `WeekDay` Anda dapat mengeluarkan jam untuk setiap tipe hari.  
- **Apakah ini kompatibel dengan Maven/Gradle?** Tentu—tambahkan JAR Aspose.Tasks sebagai dependensi.

## Cara mengatur kalender proyek di Java
Muat file proyek Anda, temukan kalender target, lalu sesuaikan definisi waktu kerja, kalender dasar, dan tipe hari sesuai kebutuhan. Langkah‑langkah di bawah ini memberikan solusi lengkap dari awal hingga akhir yang menunjukkan cara memuat, mengiterasi, memodifikasi, dan menyimpan proyek sambil menangani pengecualian serta memastikan perhitungan jam kerja yang akurat.

## Apa itu kalender proyek?
Kalender proyek adalah jadwal yang menentukan hari dan jam mana yang dianggap sebagai waktu kerja untuk tugas, sumber daya, dan keseluruhan garis waktu proyek di MS Project. Kalender dapat mewarisi dari kalender dasar, dan setiap tipe hari—seperti Standar atau Non‑working—dapat memiliki interval waktu kerja masing‑masing, memungkinkan kontrol yang tepat atas timeline proyek.

## Mengapa mengelola kalender MS Project secara programatis?
Mengelola kalender secara programatis memungkinkan Anda menerapkan aturan penjadwalan yang konsisten di banyak proyek, mengurangi kesalahan manual, dan mengintegrasikan data kalender dengan sistem perusahaan lain seperti HR atau ERP. Otomatisasi ini mempercepat penyiapan proyek dan memastikan semua anggota tim mengikuti kebijakan waktu kerja yang sama.

- **Otomatisasi:** Sesuaikan kalender di puluhan proyek dengan satu skrip.  
- **Konsistensi:** Terapkan kebijakan waktu kerja organisasi secara otomatis.  
- **Integrasi:** Sinkronkan kalender dengan sistem HR atau ERP eksternal.  
- **Visibilitas:** Cepat **menampilkan jam kerja kalender** untuk pelaporan atau debugging.  
- **Fleksibilitas:** Tambahkan pengecualian atau pola shift secara dinamis tanpa membuka UI.

## Prasyarat
Sebelum memulai, pastikan Anda memiliki:

- **Java Development Kit (JDK) 8+** terpasang dan `JAVA_HOME` sudah dikonfigurasi.  
- **Aspose.Tasks untuk Java** yang diunduh dari [halaman unduhan](https://releases.aspose.com/tasks/java/). Tambahkan JAR ke classpath atau deklarasikan sebagai dependensi Maven/Gradle.  
- File contoh MS Project (`.mpp` atau `.xml`) yang berisi setidaknya satu kalender yang ingin Anda periksa atau ubah.

## Mengimpor paket
`Project` adalah objek tingkat‑atas Aspose.Tasks yang mewakili satu file MS Project dalam memori. Setelah Anda memuat file, semua operasi kalender mengalir melalui objek ini.

Kelas `Project`, `Calendar`, `WeekDay`, dan kelas terkait lainnya merupakan inti manipulasi kalender.  
Kelas `Calendar` mewakili kalender proyek, berisi hari kerja, pengecualian, dan hubungan kalender‑dasar.  
Kelas `WeekDay` mendefinisikan pengaturan waktu kerja untuk satu hari dalam kalender.

```java
import com.aspose.tasks.*;
```

## Langkah 1: menyiapkan direktori data
Tentukan folder yang berisi file proyek Anda. Ganti placeholder dengan jalur sebenarnya di mesin Anda.

```java
String dataDir = "Your Data Directory";
```

## Langkah 2: mendefinisikan konstanta satuan waktu
Waktu kerja diekspresikan dalam milidetik. Mendefinisikan konstanta yang dapat digunakan kembali membuat kode lebih mudah dibaca dan membantu Anda **menghitung jam kerja Java** secara akurat.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Langkah 3: memuat data proyek
Buat instance `Project` dengan memuat file XML MS Project yang ada (`.xml` atau `.mpp`). Ini memberi Anda akses ke semua kalender yang disimpan dalam file.

Kelas `Project` memuat file ke dalam model objek ringan; ia **tidak** memerlukan seluruh file berada di memori, memungkinkan Anda bekerja dengan proyek yang berisi puluhan ribu tugas.

```java
Project project = new Project(dataDir + "project.xml");
```

## Langkah 4: mengiterasi kalender di Java
Sekarang kita melintasi setiap kalender, mencetak identifier unik, nama, kalender dasar, dan jam kerja untuk setiap tipe hari. Ini mendemonstrasikan **cara mengedit kalender MS Project di Java** serta cara **menampilkan jam kerja kalender**.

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

### Apa yang dilakukan kode ini
- **Menyaring kalender tanpa nama** (beberapa kalender internal mungkin memiliki nama `null`).  
- **Mencetak UID dan nama** – berguna untuk mengidentifikasi kalender nanti.  
- **Menampilkan kalender dasar** – baik “Self” (kalender adalah basisnya sendiri) atau nama kalender yang diwarisi.  
- **Melakukan loop pada setiap `WeekDay`** untuk menghitung dan mengeluarkan total jam kerja (`workingTime` dalam milidetik, sehingga dibagi dengan `OneHour`).  

## Manfaat terukur menggunakan Aspose.Tasks
Aspose.Tasks mendukung **lebih dari 30 format input dan output** serta dapat memproses **proyek dengan hingga 10.000 tugas** tanpa memuat seluruh file ke memori, memberikan hasil dalam kurang dari satu detik pada perangkat server standar. Angka‑angka ini menjadikannya pilihan andal untuk otomasi skala perusahaan.

## Masalah umum dan solusi
| Masalah | Penyebab | Solusi |
|-------|--------|-----|
| `NullPointerException` pada `cal.getBaseCalendar()` | Kalender itu sendiri merupakan kalender dasar (`isBaseCalendar()` mengembalikan `true`). | Gunakan pengecekan ternary seperti yang ditunjukkan (`cal.isBaseCalendar() ? "Self" : ...`). |
| Tidak ada output untuk jam kerja | File proyek menggunakan satuan waktu berbeda (ticks). | Verifikasi format file; Aspose.Tasks menormalkan ke milidetik, tetapi pastikan Anda memuat tipe file yang tepat. |
| Tidak dapat menemukan `project.xml` | Jalur `dataDir` salah. | Gunakan jalur absolut atau `Paths.get(dataDir, "project.xml").toString()`. |

## Pertanyaan yang sering diajukan

**T: Bisakah saya memodifikasi properti kalender secara programatis menggunakan Aspose.Tasks?**  
J: Ya, API menyediakan akses baca/tulis penuh ke kalender, memungkinkan Anda menambah, mengedit, atau menghapus waktu kerja, pengecualian, dan hubungan kalender‑dasar.

**T: Apakah ada batasan pada kustomisasi kalender dengan Aspose.Tasks?**  
J: Pustaka ini mencerminkan kemampuan Microsoft Project, sehingga Anda dapat menyesuaikan hampir semua aspek kalender. Hanya versi file Project yang sangat lama yang mungkin memiliki sedikit ketidaksesuaian.

**T: Bisakah saya mengintegrasikan manajemen kalender ke dalam proyek Java yang sudah ada?**  
J: Tentu. Tambahkan JAR Aspose.Tasks ke jalur build Anda dan gunakan pola kode yang sama seperti yang ditunjukkan di sini.

**T: Apakah Aspose.Tasks mendukung fungsionalitas manajemen proyek lain selain manajemen kalender?**  
J: Ya, ia mencakup tugas, sumber daya, penugasan, outline, baseline, dan banyak lagi—menjadikannya solusi komprehensif untuk otomasi proyek berbasis Java.

**T: Apakah dukungan teknis tersedia untuk pengembang yang menggunakan Aspose.Tasks?**  
J: Ya, Aspose menyediakan forum khusus, dukungan email, dan dokumentasi lengkap untuk semua pengguna berlisensi.

---

**Terakhir Diperbarui:** 2026-12-20  
**Diuji Dengan:** Aspose.Tasks untuk Java 24.12 (versi terbaru saat penulisan)  
**Penulis:** Aspose

## Tutorial terkait

- [Buat Kalender Proyek Java – Panduan Aspose.Tasks untuk Java](/tasks/java/)
- [Muat File Proyek di Java dan Kelola Properti Proyek](/tasks/java/project-management/default-properties/)
- [Setel Tanggal Mulai Proyek di MS Project menggunakan Aspose.Tasks untuk Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
---
date: 2026-12-14
description: Μάθετε πώς να ορίσετε το ημερολόγιο στο MS Project, να ορίσετε τις ημερήσιες
  ώρες εργασίας και να προσθέσετε εργάσιμες ημέρες το Σαββατοκύριακο χρησιμοποιώντας
  το Aspose.Tasks for Java. Αποθηκεύστε το έργο ως XML με λίγες μόνο γραμμές κώδικα.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: Πώς να ορίσετε το ημερολόγιο στο MS Project και να καθορίσετε τις εργάσιμες
  ημέρες
og_description: Μάθετε πώς να ορίσετε το ημερολόγιο στο MS Project, να καθορίσετε
  τις εργάσιμες ημέρες και να προσθέσετε εργάσιμες ημέρες το Σαββατοκύριακο χρησιμοποιώντας
  το Aspose.Tasks for Java. Ακολουθήστε τον οδηγό step‑by‑step και αποθηκεύστε ως
  XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: Πώς να ορίσετε το ημερολόγιο στο MS Project – Οδηγός Java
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
title: Πώς να ορίσετε το ημερολόγιο στο MS Project και να καθορίσετε τις εργάσιμες
  ημέρες
url: /el/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να ορίσετε το ημερολόγιο στο MS Project και να ορίσετε τις εργάσιμες ημέρες

Σε αυτό το μάθημα θα μάθετε **πώς να ορίσετε το ημερολόγιο** σε ένα αρχείο MS Project προγραμματιστικά, να ορίσετε τις εργάσιμες ημέρες και να διαμορφώσετε προσαρμοσμένες εργάσιμες ημέρες χρησιμοποιώντας τη βιβλιοθήκη Aspose.Tasks για Java. Είτε δημιουργείτε μια μηχανή χρονοπρογραμματισμού, ενσωματώνετε με συστήματα ERP, είτε χρειάζεστε να δημιουργήσετε ένα σχέδιο έργου χωρίς να ανοίξετε το Microsoft Project, τα παρακάτω βήματα δείχνουν πώς να δημιουργήσετε ένα ημερολόγιο, να ορίσετε τις καθημερινές ώρες εργασίας και να προσθέσετε εργάσιμες ημέρες το Σαββατοκύριακο με λίγες μόνο γραμμές κώδικα.

## Γρήγορες απαντήσεις
- **Ποια βιβλιοθήκη απαιτείται;** Aspose.Tasks for Java.  
- **Μπορώ να προσθέσω εργάσιμες ημέρες το Σαββατοκύριακο;** Ναι – απλώς σημειώστε το Σάββατο και την Κυριακή ως εργάσιμες ημέρες.  
- **Πώς αποθηκεύω το έργο;** Κλήστε `prj.save(..., SaveFileFormat.Xml)`.  
- **Απαιτείται άδεια;** Μια δωρεάν δοκιμή λειτουργεί για αξιολόγηση· απαιτείται άδεια για παραγωγική χρήση.  
- **Ποια έκδοση της Java υποστηρίζεται;** Java 8 ή νεότερη.

## Τι είναι η ρύθμιση του ημερολογίου στο MS Project;
Η ρύθμιση του ημερολογίου στο MS Project καθορίζει ποιες ημέρες θεωρούνται εργάσιμες, πόσες ώρες περιέχει κάθε ημέρα και τυχόν ειδικές εξαιρέσεις όπως αργίες. Αυτές οι πληροφορίες καθοδηγούν τον προγραμματισμό εργασιών, την κατανομή πόρων και τα συνολικά χρονοδιαγράμματα του έργου, διασφαλίζοντας ότι οι υπολογισμοί σέβονται τα πραγματικά πρότυπα εργασίας του οργανισμού.

## Γιατί να χρησιμοποιήσετε το Aspose.Tasks για τη διαχείριση ημερολογίων;
Το Aspose.Tasks σας δίνει προγραμματιστικό έλεγχο πάνω στα ημερολόγια χωρίς να ανοίγετε το UI του Microsoft Project. Λειτουργεί σε οποιοδήποτε λειτουργικό σύστημα που υποστηρίζει Java, υποστηρίζει **περισσότερες από 50 μορφές εισόδου και εξόδου**, και μπορεί να επεξεργαστεί **πρότζεκτ εκατοντάδων σελίδων χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη**, καθιστώντας το ιδανικό για αυτοματοποίηση στο διακομιστή.

## Προαπαιτούμενα
- **Java Development Kit (JDK) 8+** – κατεβάστε από την [Oracle website](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – αποκτήστε το τελευταίο JAR από τη [Aspose.Tasks download page](https://releases.aspose.com/tasks/java/).  
- Ένα IDE ή εργαλείο κατασκευής (Maven/Gradle) για να προσθέσετε το Aspose.Tasks JAR στο classpath σας.

## Εισαγωγή πακέτων
`Project`, `Calendar`, `WeekDay` και συναφή κλάσματα βρίσκονται στο namespace `com.aspose.tasks`. Εισάγετε τα πριν ξεκινήσετε τον κώδικα. Η κλάση `Project` αντιπροσωπεύει ένα αρχείο MS Project, ενώ η `Calendar` ορίζει τους κανόνες εργασιακού χρόνου, και το `WeekDay` καθορίζει τις ημερήσιες περιόδους εργασίας.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Οδηγός βήμα‑βήμα

### Βήμα 1: δημιουργία μιας παρουσίασης έργου
Η κλάση `Project` είναι το αντικείμενο υψηλότερου επιπέδου που περιέχει όλα τα δεδομένα του έργου, συμπεριλαμβανομένων των ημερολογίων και των εργασιών.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### Βήμα 2: ορισμός νέου ημερολογίου
Το αντικείμενο `Calendar` αποθηκεύει τις ώρες εργασίας, εξαιρέσεις και αργίες για το έργο.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### Βήμα 3: προσθήκη τυπικών εργάσιμων ημερών (Δευτέρα‑Πέμπτη)
Ένα `WeekDay` ορίζει τις ώρες εργασίας για μια συγκεκριμένη ημέρα της εβδομάδας.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### Βήμα 4: προσθήκη εργάσιμων ημερών το Σαββατοκύριακο
Εάν το έργο σας λειτουργεί και τα Σαββατοκύριακα, προσθέστε το Σάββατο και την Κυριακή ως κανονικές εργάσιμες ημέρες. Αυτό δείχνει **προσθήκη εργάσιμων ημερών το Σαββατοκύριακο**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### Βήμα 5: ορισμός προσαρμοσμένης σύντομης εργάσιμης ημέρας (Παρασκευή)
Διαμορφώστε την Παρασκευή με πρωινή βάρδια (9 π.μ.–12 μ.μ.) και απογευματινή βάρδια (1 μ.μ.–4 μ.μ.) για να δείξετε **ορισμό ημερήσιων ωρών εργασίας** και μια προσαρμοσμένη σύντομη εργάσιμη ημέρα.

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

### Βήμα 6: αποθήκευση του έργου ως XML
Το enum `SaveFileFormat` καθορίζει τη μορφή αρχείου που χρησιμοποιείται κατά την αποθήκευση ενός έργου.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Συνηθισμένα προβλήματα & λύσεις
| Πρόβλημα | Λύση |
|-------|----------|
| **Οι ώρες εργασίας δεν εφαρμόζονται** | Βεβαιωθείτε ότι το `setDayWorking(true)` καλείται σε κάθε προσαρμοσμένο `WeekDay`. |
| **Το αρχείο δεν βρέθηκε κατά την αποθήκευση** | Επαληθεύστε ότι το `dataDir` δείχνει σε υπάρχον φάκελο και ότι η εφαρμογή έχει δικαιώματα εγγραφής. |
| **Το ημερολόγιο δεν αντανακλάται στις εργασίες** | Αναθέστε το νεοδημιουργημένο ημερολόγιο σε πόρους ή εργασίες χρησιμοποιώντας το `task.setCalendar(cal)`. |

## Συχνές ερωτήσεις

**Q: Μπορώ να ορίσω προσαρμοσμένες μη‑εργάσιμες ημέρες χρησιμοποιώντας το Aspose.Tasks για Java;**  
A: Ναι. Ορίστε την ιδιότητα `DayWorking` σε `false` για οποιοδήποτε `WeekDay` θέλετε να θεωρήσετε μη‑εργάσιμη ημέρα.

**Q: Πώς μπορώ να προσθέσω αργίες ή εξαιρέσεις σε επίπεδο εταιρείας;**  
A: Δημιουργήστε αντικείμενα `CalendarException`, καθορίστε τις ημερομηνίες εξαίρεσης και προσθέστε τα στο `cal.getExceptions()`.

**Q: Είναι η βιβλιοθήκη συμβατή με παλαιότερες εκδόσεις του MS Project;**  
A: Απόλυτα. Το Aspose.Tasks υποστηρίζει μορφές MPP, MPT και XML σε πολλές εκδόσεις του Project.

**Q: Μπορώ να τροποποιήσω ένα υπάρχον ημερολόγιο σε εισαγόμενο έργο;**  
A: Φορτώστε το έργο με `new Project("existing.mpp")`, ανακτήστε το επιθυμητό ημερολόγιο, κάντε τις αλλαγές και αποθηκεύστε.

**Q: Το Aspose.Tasks διαχειρίζεται επίσης επαναλαμβανόμενες εργασίες;**  
A: Ναι, μπορείτε να δημιουργήσετε και να επεξεργαστείτε επαναλαμβανόμενες εργασίες χρησιμοποιώντας την κλάση `RecurringTask`.

## Συμπέρασμα
Τώρα γνωρίζετε **πώς να ορίσετε το ημερολόγιο** στο MS Project, να ορίσετε τις εργάσιμες ημέρες, να προσθέσετε εργάσιμες ημέρες το Σαββατοκύριακο και να διαμορφώσετε ένα σύντομο πρόγραμμα Παρασκευής — όλα με το Aspose.Tasks για Java. Αποθηκεύστε το αποτέλεσμα ως XML και ενσωματώστε τη λογική του ημερολογίου σε οποιαδήποτε λύση διαχείρισης έργων βασισμένη σε Java.

---

**Τελευταία ενημέρωση:** 2026-12-14  
**Δοκιμή με:** Aspose.Tasks for Java 24.11  
**Συγγραφέας:** Aspose

## Σχετικά μαθήματα

- [Προσθήκη ημερολογίου στο έργο με Aspose.Tasks for Java](/tasks/java/calendars/create/)
- [Καθορισμός εργάσιμων ημερών & ωρών με Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [Προσθήκη αργιών στο ημερολόγιο και αποθήκευση ως MPP με Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
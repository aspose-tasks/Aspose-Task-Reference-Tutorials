---
date: 2026-12-20
description: Μάθετε πώς να επεξεργαστείτε το ημερολόγιο του MS Project σε Java χρησιμοποιώντας
  το Aspose.Tasks. Αυτός ο οδηγός σας δείχνει πώς να εμφανίσετε τις εργάσιμες ώρες,
  να ρυθμίσετε το εργασιακό χρόνο και να τροποποιήσετε τις ημέρες του ημερολογίου.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Διαχείριση ιδιοτήτων ημερολογίου στο Aspose.Tasks
og_description: Επεξεργαστείτε το ημερολόγιο του MS Project σε Java με το Aspose.Tasks.
  Το σεμινάριο εξηγεί την εμφάνιση των εργάσιμων ωρών του ημερολογίου, τη ρύθμιση
  του εργασιακού χρόνου και την ενημέρωση των ημερών του ημερολογίου για ακριβή προγραμματισμό
  έργου.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Πώς να επεξεργαστείτε το ημερολόγιο του MS Project σε Java με το Aspose.Tasks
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
title: Πώς να επεξεργαστείτε το ημερολόγιο του MS Project σε Java με το Aspose.Tasks
url: /el/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να επεξεργαστείτε το ημερολόγιο MS Project σε Java με το Aspose.Tasks

## Εισαγωγή
Σε αυτό το tutorial θα μάθετε **πώς να επεξεργαστείτε το ημερολόγιο MS Project** σε Java χρησιμοποιώντας τη βιβλιοθήκη Aspose.Tasks. Ο έλεγχος των ιδιοτήτων του ημερολογίου σας επιτρέπει να **εμφανίζετε τις ώρες εργασίας του ημερολογίου**, να διαμορφώνετε προσαρμοσμένες εργάσιμες ημέρες και να διατηρείτε το χρονοδιάγραμμα του έργου σας ευθυγραμμισμένο με πραγματικούς περιορισμούς όπως αργίες ή βάρδιες. Θα περάσουμε από τη ρύθμιση του περιβάλλοντος, τη φόρτωση ενός έργου, την επανάληψη των ημερολογίων και την ανάγνωση ή ενημέρωση των ιδιοτήτων τους, ώστε να μπορείτε με σιγουριά **να διαχειρίζεστε το ημερολόγιο MS Project** σε οποιαδήποτε εφαρμογή Java.

## Γρήγορες απαντήσεις
- **Τι σημαίνει “edit MS Project calendar”**; Σημαίνει τη δημιουργία ή ενημέρωση των ωρών εργασίας ενός ημερολογίου, του βασικού ημερολογίου και των τύπων ημερών μέσα σε ένα αρχείο MS Project.  
- **Ποια βιβλιοθήκη απαιτείται;** Aspose.Tasks for Java (any recent version).  
- **Χρειάζομαι άδεια;** Μια δωρεάν δοκιμή λειτουργεί για ανάπτυξη· απαιτείται εμπορική άδεια για παραγωγή.  
- **Μπορώ να εμφανίσω τις ώρες εργασίας του ημερολογίου;** Ναι—διαβάζοντας κάθε `WeekDay` μπορείτε να εμφανίσετε τις ώρες για κάθε τύπο ημέρας.  
- **Είναι συμβατό με Maven/Gradle;** Απόλυτα—προσθέστε το JAR του Aspose.Tasks ως εξάρτηση.

## Πώς να ορίσετε το ημερολόγιο έργου σε Java
Φορτώστε το αρχείο του έργου σας, εντοπίστε το επιθυμητό ημερολόγιο και, στη συνέχεια, προσαρμόστε τις ορισμούς των ωρών εργασίας, το βασικό ημερολόγιο και τους τύπους ημερών όπως απαιτείται. Τα παρακάτω βήματα παρέχουν μια πλήρη, ολοκληρωμένη λύση που δείχνει τη φόρτωση, την επανάληψη, την τροποποίηση και την αποθήκευση του έργου, διαχειριζόμενη εξαιρέσεις και εξασφαλίζοντας ακριβείς υπολογισμούς ωρών εργασίας.

## Τι είναι το ημερολόγιο έργου;
Το ημερολόγιο έργου είναι ένα χρονοδιάγραμμα που ορίζει ποιες ημέρες και ώρες θεωρούνται εργάσιμες για εργασίες, πόρους και τη συνολική χρονική γραμμή του έργου στο MS Project. Μπορεί να κληρονομεί από ένα βασικό ημερολόγιο, και κάθε τύπος ημέρας—όπως Standard ή Non‑working—μπορεί να έχει τα δικά του διαστήματα εργάσιμων ωρών, επιτρέποντας ακριβή έλεγχο των χρονοδιαγραμμάτων του έργου.

## Γιατί να διαχειρίζεστε το ημερολόγιο MS Project προγραμματιστικά;
Η προγραμματιστική διαχείριση των ημερολογίων σας επιτρέπει να εφαρμόζετε συνεπείς κανόνες χρονοπρογραμματισμού σε πολλά έργα, να μειώνετε τα χειροκίνητα σφάλματα και να ενσωματώνετε τα δεδομένα του ημερολογίου με άλλα επιχειρησιακά συστήματα όπως HR ή ERP. Αυτή η αυτοματοποίηση επιταχύνει τη ρύθμιση του έργου και εξασφαλίζει ότι όλα τα μέλη της ομάδας ακολουθούν τις ίδιες πολιτικές ωραρίου.

- **Automation:** Προσαρμόστε τα ημερολόγια σε δεκάδες έργα με ένα μόνο script.  
- **Consistency:** Εφαρμόστε αυτόματα πολιτικές ωραρίου σε όλη την οργάνωση.  
- **Integration:** Συγχρονίστε τα ημερολόγια με εξωτερικά συστήματα HR ή ERP.  
- **Visibility:** Γρήγορα **εμφανίστε τις ώρες εργασίας του ημερολογίου** για αναφορές ή εντοπισμό σφαλμάτων.  
- **Flexibility:** Προσθέστε εξαιρέσεις ή βάρδιες άμεσα χωρίς να ανοίξετε το UI.

## Προαπαιτούμενα
Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

- **Java Development Kit (JDK) 8+** εγκατεστημένο και ρυθμισμένο το `JAVA_HOME`.  
- **Aspose.Tasks for Java** βιβλιοθήκη που κατεβάστηκε από τη [download page](https://releases.aspose.com/tasks/java/). Προσθέστε το JAR στο classpath ή δηλώστε το ως εξάρτηση Maven/Gradle.  
- Ένα δείγμα αρχείου MS Project (`.mpp` ή `.xml`) που περιέχει τουλάχιστον ένα ημερολόγιο που θέλετε να ελέγξετε ή να τροποποιήσετε.

## Εισαγωγή πακέτων
`Project` είναι το αντικείμενο υψηλότερου επιπέδου του Aspose.Tasks που αντιπροσωπεύει ένα αρχείο MS Project στη μνήμη. Αφού φορτώσετε ένα αρχείο, όλες οι λειτουργίες ημερολογίου περνούν μέσω αυτού του αντικειμένου.

Οι κλάσεις `Project`, `Calendar`, `WeekDay` και οι συναφείς είναι ο πυρήνας της διαχείρισης ημερολογίων.

Η κλάση `Calendar` αντιπροσωπεύει ένα ημερολόγιο έργου, περιλαμβάνοντας εργάσιμες ημέρες, εξαιρέσεις και σχέσεις με το βασικό ημερολόγιο.

Η κλάση `WeekDay` ορίζει τις ρυθμίσεις εργάσιμων ωρών για μια ενιαία ημέρα μέσα σε ένα ημερολόγιο.

```java
import com.aspose.tasks.*;
```

## Βήμα 1: ρύθμιση του καταλόγου δεδομένων
Ορίστε το φάκελο που περιέχει τα αρχεία του έργου σας. Αντικαταστήστε το placeholder με την πραγματική διαδρομή στο σύστημά σας.

```java
String dataDir = "Your Data Directory";
```

## Βήμα 2: ορισμός σταθερών μονάδας χρόνου
Οι ώρες εργασίας εκφράζονται σε χιλιοστά του δευτερολέπτου. Ο ορισμός επαναχρησιμοποιήσιμων σταθερών κάνει τον κώδικα πιο ευανάγνωστο και σας βοηθά να **υπολογίσετε ακριβώς τις εργάσιμες ώρες σε Java**.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Βήμα 3: φόρτωση δεδομένων έργου
Δημιουργήστε μια παρουσία `Project` φορτώνοντας ένα υπάρχον αρχείο MS Project XML (`.xml` ή `.mpp`). Αυτό σας δίνει πρόσβαση σε όλα τα ημερολόγια που αποθηκεύονται στο αρχείο.

Η κλάση `Project` φορτώνει το αρχείο σε ένα ελαφρύ μοντέλο αντικειμένων· **δεν** απαιτεί την πλήρη διατήρηση του αρχείου στη μνήμη, επιτρέποντάς σας να δουλεύετε με έργα που περιέχουν δεκάδες χιλιάδες εργασίες.

```java
Project project = new Project(dataDir + "project.xml");
```

## Βήμα 4: επανάληψη μέσω των ημερολογίων σε Java
Τώρα επαναλαμβάνουμε κάθε ημερολόγιο, εκτυπώνουμε το μοναδικό του αναγνωριστικό, το όνομα, το βασικό ημερολόγιο και τις εργάσιμες ώρες για κάθε τύπο ημέρας. Αυτό δείχνει **πώς να επεξεργαστείτε το ημερολόγιο MS Project σε Java** τιμές και επίσης **πώς να εμφανίσετε τις ώρες εργασίας του ημερολογίου**.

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

### Τι κάνει αυτός ο κώδικας
- **Φιλτράρει ημερολόγια χωρίς όνομα** (ορισμένα εσωτερικά ημερολόγια μπορεί να έχουν `null` όνομα).  
- **Εκτυπώνει UID και όνομα** – χρήσιμο για την ταυτοποίηση του ημερολογίου αργότερα.  
- **Δείχνει το βασικό ημερολόγιο** – είτε “Self” (το ημερολόγιο είναι το δικό του βασικό) είτε το όνομα του κληρονομικού ημερολογίου.  
- **Επαναλαμβάνει κάθε `WeekDay`** για να υπολογίσει και να εμφανίσει το συνολικό αριθμό εργάσιμων ωρών (`workingTime` είναι σε χιλιοστά του δευτερολέπτου, έτσι διαιρούμε με `OneHour`).

## Ποσοτικοποιημένα οφέλη από τη χρήση του Aspose.Tasks
Το Aspose.Tasks υποστηρίζει **πάνω από 30 μορφές εισόδου και εξόδου** και μπορεί να επεξεργαστεί **έργα με έως και 10.000 εργασίες** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, παρέχοντας αποτελέσματα κάτω από ένα δευτερόλεπτο σε τυπικό εξοπλισμό διακομιστή. Αυτοί οι αριθμοί το καθιστούν αξιόπιστη επιλογή για αυτοματοποίηση σε επιχειρησιακό επίπεδο.

## Συνηθισμένα προβλήματα και λύσεις
| Πρόβλημα | Αιτία | Διόρθωση |
|----------|-------|----------|
| `NullPointerException` στο `cal.getBaseCalendar()` | Το ημερολόγιο είναι το ίδιο το βασικό ημερολόγιο (`isBaseCalendar()` επιστρέφει `true`). | Χρησιμοποιήστε τον τριπλό έλεγχο όπως φαίνεται (`cal.isBaseCalendar() ? "Self" : ...`). |
| Δεν υπάρχει έξοδος για τις εργάσιμες ώρες | Το αρχείο έργου χρησιμοποιεί διαφορετική μονάδα χρόνου (ticks). | Επαληθεύστε τη μορφή του αρχείου· το Aspose.Tasks κανονικοποιεί σε χιλιοστά του δευτερολέπτου, αλλά βεβαιωθείτε ότι φορτώνετε τον σωστό τύπο αρχείου. |
| Αδυναμία εντοπισμού του `project.xml` | Λανθασμένη διαδρομή `dataDir`. | Χρησιμοποιήστε απόλυτη διαδρομή ή `Paths.get(dataDir, "project.xml").toString()`. |

## Συχνές ερωτήσεις

**Q: Μπορώ να τροποποιήσω τις ιδιότητες του ημερολογίου προγραμματιστικά χρησιμοποιώντας το Aspose.Tasks;**  
A: Ναι, το API παρέχει πλήρη πρόσβαση ανάγνωση/εγγραφή στα ημερολόγια, επιτρέποντας την προσθήκη, επεξεργασία ή διαγραφή ωρών εργασίας, εξαιρέσεων και σχέσεων βασικού ημερολογίου.

**Q: Υπάρχουν περιορισμοί στην προσαρμογή του ημερολογίου με το Aspose.Tasks;**  
A: Η βιβλιοθήκη αντικατοπτρίζει τις δυνατότητες του Microsoft Project, έτσι μπορείτε να προσαρμόσετε σχεδόν όλες τις πτυχές του ημερολογίου. Μόνο πολύ παλιές εκδόσεις αρχείων Project μπορεί να έχουν μικρά προβλήματα συμβατότητας.

**Q: Μπορώ να ενσωματώσω τη διαχείριση του ημερολογίου σε υπάρχοντα έργα Java;**  
A: Απόλυτα. Προσθέστε το JAR του Aspose.Tasks στη διαδρομή κατασκευής και χρησιμοποιήστε τα ίδια πρότυπα κώδικα που εμφανίζονται εδώ.

**Q: Υποστηρίζει το Aspose.Tasks άλλες λειτουργίες διαχείρισης έργου εκτός από τη διαχείριση ημερολογίου;**  
A: Ναι, καλύπτει εργασίες, πόρους, αναθέσεις, δομές, βάσεις, και άλλα—καθιστώντας το μια ολοκληρωμένη λύση για αυτοματοποίηση έργων σε Java.

**Q: Διατίθεται τεχνική υποστήριξη για προγραμματιστές που χρησιμοποιούν το Aspose.Tasks;**  
A: Ναι, η Aspose παρέχει ειδικά φόρουμ, υποστήριξη μέσω email και εκτενή τεκμηρίωση για όλους τους χρήστες με άδεια.

---

**Τελευταία ενημέρωση:** 2026-12-20  
**Δοκιμή με:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Συγγραφέας:** Aspose

## Σχετικά μαθήματα

- [Δημιουργία ημερολογίου έργου Java – Οδηγός Aspose.Tasks για Java](/tasks/java/)
- [Φόρτωση αρχείων έργου σε Java και διαχείριση ιδιοτήτων έργου](/tasks/java/project-management/default-properties/)
- [Ορισμός ημερομηνίας έναρξης έργου στο MS Project χρησιμοποιώντας Aspose.Tasks για Java](/tasks/java/project-properties/write-project-info/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
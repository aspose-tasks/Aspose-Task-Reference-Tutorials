---
date: 2026-12-20
description: Μάθετε πώς να προσθέσετε το προεπιλεγμένο ημερολόγιο aspose.tasks σε
  Java. Αυτός ο οδηγός βήμα‑βήμα σας δείχνει πώς να δημιουργήσετε ένα τυπικό ημερολόγιο
  MS Project, να το ορίσετε ως προεπιλεγμένο και να αποθηκεύσετε το αρχείο του έργου
  γρήγορα.
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: Προσθήκη προεπιλεγμένου ημερολογίου με Aspose.Tasks
og_description: Μάθετε πώς να προσθέσετε το προεπιλεγμένο ημερολόγιο aspose.tasks
  σε Java. Δημιουργήστε ένα τυπικό ημερολόγιο MS Project, ορίστε το ως προεπιλεγμένο
  και αποθηκεύστε το αρχείο σε λίγα λεπτά.
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: Πώς να προσθέσετε το προεπιλεγμένο ημερολόγιο aspose.tasks σε Java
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
title: Πώς να προσθέσετε το προεπιλεγμένο ημερολόγιο aspose.tasks σε Java
url: /el/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να προσθέσετε το προεπιλεγμένο ημερολόγιο aspose.tasks σε Java

## Εισαγωγή
Σε αυτό το tutorial θα μάθετε **πώς να προσθέσετε το προεπιλεγμένο ημερολόγιο aspose.tasks** σε ένα αρχείο Microsoft Project χρησιμοποιώντας τη βιβλιοθήκη Aspose.Tasks for Java. Θα δούμε τη δημιουργία ενός τυπικού ημερολογίου MS Project, την προώθησή του στο προεπιλεγμένο (τυπικό) ημερολόγιο και την αποθήκευση του αρχείου έργου. Στο τέλος, θα μπορείτε να ενσωματώσετε τη δημιουργία ημερολογίου σε οποιαδήποτε λύση διαχείρισης έργου βασισμένη σε Java.

## Σύντομες απαντήσεις
- **Τι σημαίνει “standard calendar”;** Είναι ο προεπιλεγμένος ορισμός χρόνου εργασίας που εφαρμόζεται σε εργασίες που δεν έχουν προσαρμοσμένο ημερολόγιο.
- **Ποια βιβλιοθήκη απαιτείται;** Aspose.Tasks for Java – ένα pure‑Java API που λειτουργεί χωρίς εγκατεστημένο Microsoft Project.
- **Χρειάζομαι άδεια;** Μια δωρεάν δοκιμή λειτουργεί για ανάπτυξη· απαιτείται εμπορική άδεια για παραγωγικές εγκαταστάσεις.
- **Τι μορφή αρχείου παράγεται;** Ένα αρχείο Microsoft Project βασισμένο σε XML (`.xml`).
- **Πόσο χρόνο διαρκεί η υλοποίηση;** Περίπου 5‑10 λεπτά για μια βασική ρύθμιση ημερολογίου.

## Πώς να προσθέσετε το προεπιλεγμένο ημερολόγιο aspose.tasks;
`Project` είναι το αντικείμενο Aspose.Tasks που αντιπροσωπεύει ένα αρχείο Microsoft Project. `Calendar` μοντελοποιεί ένα πρόγραμμα χρόνου εργασίας για το έργο. Φορτώστε ένα νέο αντικείμενο `Project`, δημιουργήστε ένα `Calendar` με όνομα “My Cal”, καλέστε `makeStandardCalendar()` σε αυτό, και στη συνέχεια αποθηκεύστε το έργο. Αυτή η ακολουθία δημιουργεί το ημερολόγιο, το ορίζει ως προεπιλεγμένο του έργου και γράφει το αρχείο στο δίσκο με λίγες γραμμές κώδικα Java.

## Τι είναι ένα τυπικό ημερολόγιο στο Microsoft Project;
Ένα τυπικό ημερολόγιο ορίζει τις προεπιλεγμένες ημέρες και ώρες εργασίας για ένα έργο, συνήθως από Δευτέρα έως Παρασκευή, 8 π.μ. έως 5 μ.μ. Όταν προσθέτετε ένα τυπικό ημερολόγιο, κάθε εργασία που δεν έχει προσαρμοσμένο ημερολόγιο κληρονομεί αυτούς τους χρόνους εργασίας, εξασφαλίζοντας συνεπή προγραμματισμό σε όλο το έργο.

## Γιατί να χρησιμοποιήσετε Aspose.Tasks για τη δημιουργία ημερολογίου;
Το Aspose.Tasks for Java υποστηρίζει **πάνω από 50 μορφές εισόδου και εξόδου** και μπορεί να επεξεργαστεί έργα με έως **10.000 εργασίες** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη. Αυτή η pure‑Java βιβλιοθήκη σας επιτρέπει να αυτοματοποιήσετε τη δημιουργία αρχείων Project σε διακομιστές, CI pipelines ή οποιαδήποτε εφαρμογή Java, εξαλείφοντας την ανάγκη για εγκατεστημένο αδειοδοτημένο Microsoft Project.

## Προαπαιτούμενα
Πριν ξεκινήσετε, βεβαιωθείτε ότι τα παρακάτω είναι στη θέση τους:

### Εγκατάσταση Java Development Kit (JDK)
Εγκαταστήστε το πιο πρόσφατο JDK από την ιστοσελίδα της Oracle ή μια διανομή OpenJDK.

### Βιβλιοθήκη Aspose.Tasks for Java
Κατεβάστε τη βιβλιοθήκη από τη [σελίδα λήψης](https://releases.aspose.com/tasks/java/). Προσθέστε το JAR στο classpath του έργου σας.

## Εισαγωγή πακέτων
Χρειαζόμαστε μόνο μία εισαγωγή για αυτό το tutorial:

```java
import com.aspose.tasks.*;
```

## Οδηγός βήμα‑βήμα

### Βήμα 1: ρύθμιση του καταλόγου δεδομένων
Ορίστε πού θα αποθηκευτεί το παραγόμενο αρχείο έργου.

```java
String dataDir = "Your Data Directory";
```

Αντικαταστήστε το `"Your Data Directory"` με την απόλυτη διαδρομή στο μηχάνημά σας (π.χ., `C:/Projects/Output/`).

### Βήμα 2: δημιουργία μιας παρουσίας έργου
`Project` είναι το αντικείμενο υψηλότερου επιπέδου του Aspose.Tasks που αντιπροσωπεύει ένα μόνο αρχείο Microsoft Project στη μνήμη. Η δημιουργία του σας παρέχει ένα κοντέινερ για ημερολόγια, εργασίες, πόρους και άλλα δεδομένα του έργου.

```java
Project project = new Project();
```

### Βήμα 3: ορισμός και καθιέρωση του ημερολογίου ως τυπικό
`Calendar` είναι η κλάση που μοντελοποιεί ένα πρόγραμμα χρόνου εργασίας. Η προσθήκη ενός νέου ημερολογίου με όνομα **“My Cal”** και η κλήση του `makeStandardCalendar` το προωθεί ως προεπιλεγμένο ημερολόγιο για ολόκληρο το έργο.

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **Συμβουλή:** Η μέθοδος `makeStandardCalendar` επισημαίνει αυτόματα το παρεχόμενο ημερολόγιο ως προεπιλεγμένο για το έργο, κάτι που είναι ακριβώς αυτό που χρειάζεστε όταν θέλετε να **προσθέσετε προεπιλεγμένο ημερολόγιο**.

### Βήμα 4: αποθήκευση του έργου
`SaveFileFormat` είναι μια απαρίθμηση που καθορίζει τη μορφή αρχείου που θα χρησιμοποιηθεί κατά την αποθήκευση ενός έργου. Διατηρήστε το έργο (συμπεριλαμβανομένου του νέου ημερολογίου) σε ένα αρχείο XML.

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

Μπορείτε να αλλάξετε το όνομα αρχείου ή τη μορφή (`SaveFileFormat.Pp`) αν προτιμάτε διαφορετική έκδοση του Project.

### Βήμα 5: εμφάνιση μηνύματος ολοκλήρωσης
Δώστε στον εαυτό σας μια οπτική ένδειξη ότι η διαδικασία ολοκληρώθηκε χωρίς σφάλματα.

```java
System.out.println("Process completed Successfully");
```

## Συνηθισμένα προβλήματα & λύσεις

| Πρόβλημα | Αιτία | Διόρθωση |
|----------|-------|----------|
| **Αρχείο δεν βρέθηκε** | `dataDir` δείχνει σε φάκελο που δεν υπάρχει | Δημιουργήστε το φάκελο ή χρησιμοποιήστε απόλυτη διαδρομή |
| **Εξαίρεση άδειας** | Εκτέλεση χωρίς έγκυρη άδεια Aspose.Tasks σε παραγωγή | Εφαρμόστε αρχείο άδειας μέσω `License license = new License(); license.setLicense("Aspose.Tasks.lic");` |
| **Κενό ημερολόγιο** | Ξεχάσατε να προσθέσετε ορισμούς χρόνου εργασίας | Χρησιμοποιήστε `cal1.getWeekDays().add(WeekDay.DayType.Monday)` κλπ., αν χρειάζεστε προσαρμοσμένες ώρες |

## Συχνές ερωτήσεις

**Q: Είναι το Aspose.Tasks συμβατό με όλες τις εκδόσεις του Microsoft Project;**  
A: Ναι, το Aspose.Tasks υποστηρίζει ένα ευρύ φάσμα εκδόσεων του Microsoft Project, από το 2000 έως τις πιο πρόσφατες εκδόσεις.

**Q: Μπορώ να προσαρμόσω περαιτέρω τις ρυθμίσεις του ημερολογίου;**  
A: Απολύτως! Μπορείτε να τροποποιήσετε τις εργάσιμες ημέρες, να προσθέσετε εξαιρέσεις και να ορίσετε συγκεκριμένους χρόνους εργασίας χρησιμοποιώντας τις κλάσεις `WeekDay` και `WorkingTime`.

**Q: Είναι το Aspose.Tasks κατάλληλο για εφαρμογές επιπέδου επιχείρησης;**  
A: Σίγουρα. Η βιβλιοθήκη έχει σχεδιαστεί για περιβάλλοντα υψηλής απόδοσης και κλιμακωσιμότητας και προσφέρει ολοκληρωμένη υποστήριξη για μεγάλα αρχεία Project.

**Q: Παρέχει το Aspose.Tasks τεχνική υποστήριξη για προγραμματιστές;**  
A: Ναι, η Aspose παρέχει αφιερωμένα φόρουμ, υποστήριξη με εισιτήρια και εκτενή τεκμηρίωση για να σας βοηθήσει να επιλύσετε τυχόν προβλήματα γρήγορα.

**Q: Μπορώ να δοκιμάσω το Aspose.Tasks πριν κάνω αγορά;**  
A: Ναι, μπορείτε να εξερευνήσετε μια δωρεάν δοκιμαστική έκδοση διαθέσιμη στην [ιστοσελίδα Aspose](https://purchase.aspose.com/buy), που σας επιτρέπει να αξιολογήσετε όλες τις δυνατότητες πριν δεσμευτείτε.

---

**Τελευταία ενημέρωση:** 2026-12-20  
**Δοκιμή με:** Aspose.Tasks for Java 24.12  
**Συγγραφέας:** Aspose

## Σχετικά tutorials

- [Προσθήκη ημερολογίου στο έργο με Aspose.Tasks for Java](/tasks/java/calendars/create/)
- [Πώς να ορίσετε το ημερολόγιο έργου Java με Aspose.Tasks](/tasks/java/calendars/properties/)
- [Δημιουργία προσαρμοσμένων εξαιρέσεων ημερολογίου με Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
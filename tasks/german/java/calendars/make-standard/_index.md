---
date: 2026-12-20
description: Erfahren Sie, wie Sie den Standardkalender aspose.tasks in Java hinzufügen.
  Diese Schritt‑für‑Schritt‑Anleitung zeigt Ihnen, wie Sie einen Standard‑MS‑Project‑Kalender
  erstellen, ihn als Standard festlegen und die Projektdatei schnell speichern.
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: Standardkalender mit Aspose.Tasks hinzufügen
og_description: Erfahren Sie, wie Sie den Standardkalender aspose.tasks in Java hinzufügen.
  Erstellen Sie einen Standard‑MS‑Project‑Kalender, legen Sie ihn als Standard fest
  und speichern Sie die Datei in wenigen Minuten.
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: So fügen Sie den Standardkalender aspose.tasks in Java hinzu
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
title: So fügen Sie den Standardkalender aspose.tasks in Java hinzu
url: /de/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man den Standardkalender aspose.tasks in Java hinzufügt

## Einführung
In diesem Tutorial lernen Sie **wie man den Standardkalender aspose.tasks** zu einer Microsoft Project‑Datei mit der Aspose.Tasks for Java‑Bibliothek hinzufügt. Wir gehen Schritt für Schritt durch das Erstellen eines Standard‑MS‑Project‑Kalenders, dessen Beförderung zum Standard‑(Standard‑)Kalender und das Speichern der Projektdatei. Am Ende können Sie die Kalendereinstellung in jede Java‑basierte Projekt‑Management‑Lösung einbetten.

## Schnelle Antworten
- **Was bedeutet „Standardkalender“?** Es ist die standardmäßige Arbeitszeitdefinition, die auf Aufgaben angewendet wird, die keinen benutzerdefinierten Kalender zugewiesen haben.  
- **Welche Bibliothek wird benötigt?** Aspose.Tasks for Java – eine reine Java‑API, die ohne installierten Microsoft Project funktioniert.  
- **Brauche ich eine Lizenz?** Eine kostenlose Testversion funktioniert für die Entwicklung; für den Produktionseinsatz ist eine kommerzielle Lizenz erforderlich.  
- **Welches Dateiformat wird erzeugt?** Eine XML‑basierte Microsoft Project‑Datei (`.xml`).  
- **Wie lange dauert die Implementierung?** Etwa 5‑10 Minuten für eine einfache Kalendereinrichtung.

## Wie man den Standardkalender aspose.tasks hinzufügt?
`Project` ist das Aspose.Tasks‑Objekt, das eine Microsoft Project‑Datei repräsentiert. `Calendar` modelliert einen Arbeitszeitplan für das Projekt. Laden Sie ein neues `Project`‑Objekt, erstellen Sie einen `Calendar` mit dem Namen „My Cal“, rufen Sie `makeStandardCalendar()` darauf auf und speichern Sie anschließend das Projekt. Diese Sequenz erstellt den Kalender, markiert ihn als Standard des Projekts und schreibt die Datei mit nur wenigen Zeilen Java‑Code auf die Festplatte.

## Was ist ein Standardkalender in Microsoft Project?
Ein Standardkalender definiert die standardmäßigen Arbeitstage und -zeiten für ein Projekt, typischerweise Montag bis Freitag, 8 Uhr bis 17 Uhr. Wenn Sie einen Standardkalender hinzufügen, erbt jede Aufgabe, der kein benutzerdefinierter Kalender zugewiesen ist, diese Arbeitszeiten, wodurch eine konsistente Terminplanung im gesamten Projekt gewährleistet wird.

## Warum Aspose.Tasks zur Erstellung eines Kalenders verwenden?
Aspose.Tasks for Java unterstützt **mehr als 50 Eingabe‑ und Ausgabeformate** und kann Projekte mit bis zu **10.000 Aufgaben** verarbeiten, ohne die gesamte Datei in den Speicher zu laden. Diese reine Java‑Bibliothek ermöglicht es Ihnen, die Erstellung von Project‑Dateien auf Servern, CI‑Pipelines oder in jeder Java‑Anwendung zu automatisieren und damit die Notwendigkeit einer lizenzierten Microsoft Project‑Installation zu beseitigen.

## Voraussetzungen
Bevor Sie beginnen, stellen Sie sicher, dass Folgendes vorhanden ist:

### Installation des Java Development Kit (JDK)
Installieren Sie das neueste JDK von der Oracle‑Website oder einer OpenJDK‑Distribution.

### Aspose.Tasks for Java‑Bibliothek
Laden Sie die Bibliothek von der [Download‑Seite](https://releases.aspose.com/tasks/java/) herunter. Fügen Sie die JAR‑Datei dem Klassenpfad Ihres Projekts hinzu.

## Pakete importieren
Für dieses Tutorial benötigen wir nur einen Import:

```java
import com.aspose.tasks.*;
```

## Schritt‑für‑Schritt‑Anleitung

### Schritt 1: Datenverzeichnis einrichten
Definieren Sie, wo die erzeugte Projektdatei gespeichert werden soll.

```java
String dataDir = "Your Data Directory";
```

Ersetzen Sie `"Your Data Directory"` durch den absoluten Pfad auf Ihrem Rechner (z. B. `C:/Projects/Output/`).

### Schritt 2: Projektinstanz erstellen
`Project` ist das oberste Objekt von Aspose.Tasks, das eine einzelne Microsoft Project‑Datei im Speicher repräsentiert. Durch die Instanziierung erhalten Sie einen Container für Kalender, Aufgaben, Ressourcen und andere Projektdaten.

```java
Project project = new Project();
```

### Schritt 3: Kalender definieren und zum Standard machen
`Calendar` ist die Klasse, die einen Arbeitszeitplan modelliert. Das Hinzufügen eines neuen Kalenders mit dem Namen **„My Cal“** und das Aufrufen von `makeStandardCalendar` fördert ihn zum Standardkalender für das gesamte Projekt.

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **Profi‑Tipp:** Die Methode `makeStandardCalendar` markiert den übergebenen Kalender automatisch als Standard für das Projekt, was genau das ist, was Sie benötigen, wenn Sie die **Standardkalender‑**Funktionalität hinzufügen möchten.

### Schritt 4: Projekt speichern
`SaveFileFormat` ist eine Aufzählung, die das beim Speichern eines Projekts zu verwendende Dateiformat angibt. Speichern Sie das Projekt (einschließlich des neuen Kalenders) in einer XML‑Datei.

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

Sie können den Dateinamen oder das Format (`SaveFileFormat.Pp`) ändern, wenn Sie eine andere Project‑Version bevorzugen.

### Schritt 5: Abschlussnachricht anzeigen
Geben Sie sich ein visuelles Signal, dass der Vorgang ohne Fehler abgeschlossen wurde.

```java
System.out.println("Process completed Successfully");
```

## Häufige Probleme & Lösungen
| Problem | Ursache | Lösung |
|---------|---------|--------|
| **Datei nicht gefunden** | `dataDir` verweist auf einen nicht existierenden Ordner | Erstellen Sie den Ordner oder verwenden Sie einen absoluten Pfad |
| **Lizenzausnahme** | Ausführung ohne gültige Aspose.Tasks‑Lizenz in der Produktion | Lizenzdatei anwenden via `License license = new License(); license.setLicense("Aspose.Tasks.lic");` |
| **Leerer Kalender** | Vergessen, Arbeitszeitdefinitionen hinzuzufügen | Verwenden Sie `cal1.getWeekDays().add(WeekDay.DayType.Monday)` usw., falls Sie benutzerdefinierte Stunden benötigen |

## Häufig gestellte Fragen

**F: Ist Aspose.Tasks mit allen Versionen von Microsoft Project kompatibel?**  
A: Ja, Aspose.Tasks unterstützt eine breite Palette von Microsoft Project‑Versionen, von 2000 bis zu den neuesten Releases.

**F: Kann ich die Kalendereinstellungen weiter anpassen?**  
A: Absolut! Sie können Arbeitstage ändern, Ausnahmen hinzufügen und spezifische Arbeitszeiten mit den Klassen `WeekDay` und `WorkingTime` definieren.

**F: Ist Aspose.Tasks für Unternehmens‑Anwendungen geeignet?**  
A: Auf jeden Fall. Die Bibliothek ist für Hochleistungs‑ und skalierbare Umgebungen konzipiert und bietet umfassende Unterstützung für große Project‑Dateien.

**F: Bietet Aspose.Tasks technischen Support für Entwickler?**  
A: Ja, Aspose stellt dedizierte Foren, ticketbasierten Support und umfangreiche Dokumentation bereit, um Ihnen bei der schnellen Lösung von Problemen zu helfen.

**F: Kann ich Aspose.Tasks vor dem Kauf testen?**  
A: Ja, Sie können eine kostenlose Testversion auf der [Aspose‑Website](https://purchase.aspose.com/buy) ausprobieren, die es Ihnen ermöglicht, alle Funktionen vor einer Verpflichtung zu bewerten.

---

**Zuletzt aktualisiert:** 2026-12-20  
**Getestet mit:** Aspose.Tasks for Java 24.12  
**Autor:** Aspose

## Verwandte Tutorials

- [Kalender zum Projekt hinzufügen mit Aspose.Tasks für Java](/tasks/java/calendars/create/)
- [Wie man den Projektkalender in Java mit Aspose.Tasks festlegt](/tasks/java/calendars/properties/)
- [Benutzerdefinierte Kalenderausnahmen mit Aspose.Tasks für Java erstellen](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
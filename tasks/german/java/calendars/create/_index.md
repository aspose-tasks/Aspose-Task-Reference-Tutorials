---
date: 2026-12-14
description: Erfahren Sie, wie Sie einen Kalender programmatisch zu MS Project mit
  Aspose.Tasks für Java hinzufügen, Zeitpläne anpassen und das Projekt als XML exportieren.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Kalender zu Projekt hinzufügen mit Aspose.Tasks
og_description: Erfahren Sie, wie Sie einen Kalender programmatisch zu MS Project
  mit Aspose.Tasks für Java hinzufügen, Zeitpläne anpassen und das Projekt als XML
  exportieren.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Wie man einen Kalender zu MS Project mit Aspose.Tasks für Java hinzufügt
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
title: Wie man einen Kalender zu MS Project mit Aspose.Tasks für Java hinzufügt
url: /de/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# So fügen Sie einem MS Project mit Aspose.Tasks für Java einen Kalender hinzu

## Einführung
In modernen Projekt‑Management‑Workflows ist **how to add calendar** programmatisch ein häufiges Anliegen, das Stunden manueller Bearbeitung einsparen kann. Aspose.Tasks für Java bietet eine saubere, typensichere API, mit der Sie Microsoft Project‑Dateien manipulieren können, ohne den Desktop‑Client zu starten. In diesem Tutorial lernen Sie, wie Sie einen Kalender hinzufügen, seine Arbeitstage anpassen und das Projekt als XML speichern – alles mit wenigen einfachen Java‑Anweisungen.

## Schnelle Antworten
- **Was bedeutet „Kalender hinzufügen“ in MS Project?**  
  Es bedeutet, eine neue Arbeitszeitdefinition (Kalender) per Code in eine Microsoft Project‑Datei einzufügen.  
- **Welche Bibliothek stellt diese Fähigkeit bereit?**  
  Aspose.Tasks für Java stellt die Klasse `Calendar` und den Container `Project` zur Verwaltung von Kalendern bereit.  
- **Benötige ich eine Lizenz für die Entwicklung?**  
  Eine temporäre Evaluierungslizenz reicht für Tests; für den Produktionseinsatz ist eine Voll‑Lizenz erforderlich.  
- **Kann ich das Ergebnis als XML exportieren?**  
  Ja – verwenden Sie `SaveFileFormat.Xml`, um eine XML‑Darstellung des Projekts zu erzeugen.  
- **Was sind die grundlegenden Voraussetzungen?**  
  Java JDK 8+ und das Aspose.Tasks‑für‑Java‑JAR in Ihrem Klassenpfad.

## Was bedeutet das Erstellen eines MS Project‑Kalenders?
Das Erstellen eines MS Project‑Kalenders bedeutet, programmatisch eine neue Kalenderdefinition zu einem Projekt‑File hinzuzufügen, Arbeitstage, Ausnahmen und tägliche Arbeitsstunden festzulegen und diesen Kalender dann Aufgaben, Ressourcen oder dem gesamten Projekt zuzuweisen, sodass die Terminberechnungen die definierten Arbeitszeiten berücksichtigen.

## Warum Aspose.Tasks für Java verwenden, um einem Projekt einen Kalender hinzuzufügen?
Aspose.Tasks für Java ermöglicht das Hinzufügen eines Kalenders ohne Installation von Microsoft Project, unterstützt alle Project‑Versionen von 2007‑2021 (über 5 Releases) und kann in **12** verschiedene Formate exportieren – darunter XML, MPP und P6 – wodurch eine massenhafte Kalender‑Automatisierung auf jedem Server realisierbar ist. Außerdem bietet es ein umfangreiches API‑Set für Ressourcen, Aufgaben und benutzerdefinierte Felder, sodass Entwickler End‑to‑End‑Projekt‑Management‑Lösungen ohne manuelle Eingriffe erstellen können.

## Voraussetzungen
- **Java Development Kit (JDK) 8 oder neuer** installiert und konfiguriert.  
- **Aspose.Tasks für Java** Bibliothek – herunterladen von der [offiziellen Website](https://releases.aspose.com/tasks/java/) und das JAR zu Ihrem Projekt‑Klassenpfad hinzufügen.  
- Eine IDE oder ein Build‑Tool (Maven/Gradle) Ihrer Wahl.

## Schritt‑für‑Schritt‑Anleitung

### Schritt 1: Das erforderliche Aspose.Tasks‑Paket importieren
`import com.aspose.tasks.*;` importiert die Aspose.Tasks‑Klassen, sodass Sie mit Projekten und Kalendern arbeiten können.

```java
import com.aspose.tasks.*;
```

### Schritt 2: Den Datenverzeichnis‑Pfad festlegen
Definieren Sie, wo die erzeugte Projektdatei geschrieben werden soll. Ersetzen Sie den Platzhalter durch einen absoluten oder relativen Pfad auf Ihrem Rechner.

```java
String dataDir = "Your Data Directory";
```

### Schritt 3: Eine neue Project‑Instanz erstellen
Die Klasse `Project` ist das Kernobjekt, das eine Microsoft Project‑Datei im Speicher repräsentiert.

```java
Project prj = new Project();
```

### Schritt 4: Die Kalender definieren, die Sie hinzufügen möchten
Die Klasse `Calendar` definiert einen Zeitplan mit Arbeitstagen, Ausnahmen und Arbeitszeiten für ein Projekt.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Pro Tipp:** Nach dem Hinzufügen eines Kalenders können Sie seine Arbeitstage mit `cal1.getWeekDays().add(...)` anpassen und die täglichen Arbeitsstunden mit `cal1.getBaseCalendar().setWorkingTime(...)` festlegen.

### Schritt 5: Das Projekt speichern (Projekt als XML speichern)
`SaveFileFormat.Xml` weist Aspose.Tasks an, das Projekt im XML‑Format zu schreiben.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Schritt 6: Eine Abschlussnachricht anzeigen
Informieren Sie den Benutzer, dass der Vorgang erfolgreich abgeschlossen wurde.

```java
System.out.println("Process completed Successfully");
```

Durch das Befolgen dieser sechs kompakten Schritte haben Sie erfolgreich **einem Projekt einen Kalender hinzugefügt** und das Ergebnis als XML‑Datei gespeichert.

## Häufige Probleme und Lösungen
| Problem | Ursache | Lösung |
|-------|--------|-----|
| **`NullPointerException` bei `prj.getCalendars()`** | Projektobjekt wurde nicht korrekt initialisiert. | Stellen Sie sicher, dass `new Project()` aufgerufen wird, bevor Sie auf Kalender zugreifen. |
| **Datei nicht gefunden beim Speichern** | `dataDir` verweist auf einen nicht existierenden Ordner. | Erstellen Sie das Verzeichnis zuerst oder verwenden Sie einen absoluten Pfad. |
| **Kalendername erscheint als „no info“** | Platzhalter‑Namen wurden im Beispiel verwendet. | Ersetzen Sie sie durch aussagekräftige Namen, die den Zeitplan widerspiegeln (z. B. „US Holiday Calendar“). |
| **Gespeichertes XML kann nicht in MS Project geöffnet werden** | Verwendung einer veralteten Aspose.Tasks‑Version. | Aktualisieren Sie auf die neueste Aspose.Tasks‑für‑Java‑Version. |

## Häufig gestellte Fragen

**F: Kann Aspose.Tasks komplexe Kalender mit mehreren Ausnahmen verarbeiten?**  
A: Ja – nach dem Hinzufügen eines Kalenders können Sie Ausnahmen, Arbeitszeiten und arbeitsfreie Tage mit der Klasse `WeekDay` (repräsentiert einen einzelnen Wochentag mit seiner Arbeitszeit) und der Klasse `Exception` (repräsentiert eine datumsbezogene Kalenderausnahme) definieren.

**F: Ist es möglich, den neuen Kalender bestimmten Aufgaben zuzuweisen?**  
A: Absolut. Rufen Sie eine Aufgabe über `prj.getRootTask().getChildren().add("Task Name")` ab und setzen Sie `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` ist ein Aufgabeneigenschaftsschlüssel, der einer Aufgabe einen Kalender zuweist.

**F: Unterstützt die Bibliothek das Speichern in anderen Formaten wie MPP?**  
A: Ja. Ersetzen Sie `SaveFileFormat.Xml` durch `SaveFileFormat.Mpp` oder `SaveFileFormat.P6` nach Bedarf; Aspose.Tasks unterstützt **12** Ausgabeformate.

**F: Benötige ich eine Lizenz für Entwicklungs‑Builds?**  
A: Eine temporäre Evaluierungslizenz reicht für Tests; für Produktions‑Deployments ist eine Voll‑Lizenz erforderlich.

**F: Wo kann ich Hilfe erhalten, wenn ich auf Probleme stoße?**  
A: Das Aspose.Tasks‑Community‑Forum ist eine ausgezeichnete Ressource: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

---

**Zuletzt aktualisiert:** 2026-12-14  
**Getestet mit:** Aspose.Tasks für Java 24.12 (zum Zeitpunkt der Erstellung die neueste Version)  
**Autor:** Aspose  



## Verwandte Tutorials

- [Wie man Wochentage in MS Project‑Kalender definiert – Aspose.Tasks Java](/tasks/java/calendars/)
- [Wie man den Projektkalender in Java mit Aspose.Tasks setzt](/tasks/java/calendars/properties/)
- [Benutzerdefinierte Kalenderausnahmen mit Aspose.Tasks für Java erstellen](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
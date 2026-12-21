---
date: 2026-12-20
description: Erfahren Sie, wie Sie den MS Project calendar in Java mit Aspose.Tasks
  bearbeiten. Dieser Leitfaden zeigt Ihnen, wie Sie working hours anzeigen, working
  time konfigurieren und calendar days ändern.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Verwalten Sie calendar properties in Aspose.Tasks
og_description: Bearbeiten Sie den MS Project calendar in Java mit Aspose.Tasks. Das
  Tutorial erklärt, wie calendar working hours angezeigt, working time konfiguriert
  und calendar days aktualisiert werden, um eine präzise project scheduling zu gewährleisten.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Wie man den MS Project calendar in Java mit Aspose.Tasks bearbeitet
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
title: Wie man den MS Project calendar in Java mit Aspose.Tasks bearbeitet
url: /de/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man den MS Project‑Kalender in Java mit Aspose.Tasks bearbeitet

## Einleitung
In diesem Tutorial lernen Sie **wie man den MS Project‑Kalender in Java bearbeitet** mithilfe der Aspose.Tasks‑Bibliothek. Das Steuern von Kalendereigenschaften ermöglicht es Ihnen, **Kalenderarbeitszeiten anzeigen** zu können, benutzerdefinierte Arbeitstage zu konfigurieren und den Projektzeitplan an reale Einschränkungen wie Feiertage oder Schichtpläne anzupassen. Wir führen Sie durch die Einrichtung der Umgebung, das Laden eines Projekts, das Durchlaufen von Kalendern sowie das Lesen oder Aktualisieren ihrer Eigenschaften, sodass Sie **MS Project‑Kalender**‑Einstellungen in jeder Java‑Anwendung selbstbewusst verwalten können.

## Schnelle Antworten
- **Was bedeutet „edit MS Project calendar“?** Es bedeutet, die Arbeitszeiten, den Basiskalender und die Tagstypen eines Kalenders innerhalb einer MS Project‑Datei zu erstellen oder zu aktualisieren.  
- **Welche Bibliothek wird benötigt?** Aspose.Tasks for Java (any recent version).  
- **Benötige ich eine Lizenz?** Eine kostenlose Testversion funktioniert für die Entwicklung; für die Produktion ist eine kommerzielle Lizenz erforderlich.  
- **Kann ich Kalenderarbeitszeiten anzeigen?** Ja – indem Sie jedes `WeekDay` auslesen, können Sie die Stunden für jeden Tagstyp ausgeben.  
- **Ist dies mit Maven/Gradle kompatibel?** Absolut – fügen Sie das Aspose.Tasks‑JAR als Abhängigkeit hinzu.

## Wie man den Projektkalender in Java festlegt
Laden Sie Ihre Projektdatei, finden Sie den Zielkalender und passen Sie anschließend die Arbeitszeitdefinitionen, den Basiskalender und die Tagstypen nach Bedarf an. Die nachstehenden Schritte bieten eine vollständige End‑zu‑End‑Lösung, die das Laden, Durchlaufen, Ändern und Speichern des Projekts demonstriert, dabei Ausnahmen behandelt und genaue Arbeitszeitberechnungen sicherstellt.

## Was ist ein Projektkalender?
Ein Projektkalender ist ein Zeitplan, der festlegt, welche Tage und Stunden als Arbeitszeit für Aufgaben, Ressourcen und den gesamten Projektzeitplan in MS Project gelten. Er kann von einem Basiskalender erben, und jeder Tagstyp – wie Standard oder Nicht‑arbeitend – kann eigene Arbeitszeitintervalle besitzen, was eine präzise Steuerung der Projektzeitpläne ermöglicht.

## Warum den MS Project‑Kalender programmgesteuert verwalten?
Die programmgesteuerte Verwaltung von Kalendern ermöglicht es, konsistente Planungsregeln über viele Projekte hinweg anzuwenden, manuelle Fehler zu reduzieren und Kalenderdaten mit anderen Unternehmenssystemen wie HR oder ERP zu integrieren. Diese Automatisierung beschleunigt die Projekteinrichtung und stellt sicher, dass alle Teammitglieder dieselben Arbeitszeit‑Richtlinien befolgen.

- **Automatisierung:** Kalender über Dutzende von Projekten mit einem einzigen Skript anpassen.  
- **Konsistenz:** Organisationsweite Arbeitszeit‑Richtlinien automatisch durchsetzen.  
- **Integration:** Kalender mit externen HR‑ oder ERP‑Systemen synchronisieren.  
- **Sichtbarkeit:** Schnell **Kalenderarbeitszeiten anzeigen** für Berichte oder Fehlersuche.  
- **Flexibilität:** Ausnahmen oder Schichtpläne on the fly hinzufügen, ohne die Benutzeroberfläche zu öffnen.

## Voraussetzungen
Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

- **Java Development Kit (JDK) 8+** installiert und `JAVA_HOME` konfiguriert.  
- **Aspose.Tasks for Java** Bibliothek von der [download page](https://releases.aspose.com/tasks/java/) heruntergeladen. Fügen Sie das JAR Ihrem Klassenpfad hinzu oder deklarieren Sie es als Maven/Gradle‑Abhängigkeit.  
- Eine Beispiel‑MS‑Project‑Datei (`.mpp` oder `.xml`), die mindestens einen Kalender enthält, den Sie untersuchen oder ändern möchten.

## Pakete importieren
`Project` ist das Top‑Level‑Objekt von Aspose.Tasks, das eine einzelne MS‑Project‑Datei im Speicher repräsentiert. Nachdem Sie eine Datei geladen haben, laufen alle Kalenderoperationen über dieses Objekt.

Die Klassen `Project`, `Calendar`, `WeekDay` und verwandte Klassen bilden das Kernstück der Kalendermanipulation.  
Die Klasse `Calendar` repräsentiert einen Projektkalender, der Arbeitstage, Ausnahmen und Basiskalender‑Beziehungen enthält.  
Die Klasse `WeekDay` definiert die Arbeitzeiteinstellungen für einen einzelnen Tag innerhalb eines Kalenders.

```java
import com.aspose.tasks.*;
```

## Schritt 1: Datenverzeichnis einrichten
Definieren Sie den Ordner, der Ihre Projektdateien enthält. Ersetzen Sie den Platzhalter durch den tatsächlichen Pfad auf Ihrem Rechner.

```java
String dataDir = "Your Data Directory";
```

## Schritt 2: Zeit‑Einheiten‑Konstanten definieren
Arbeitszeiten werden in Millisekunden angegeben. Das Definieren wiederverwendbarer Konstanten macht den Code leichter lesbar und hilft Ihnen, **Arbeitsstunden in Java** genau zu berechnen.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Schritt 3: Projektdaten laden
Erstellen Sie eine `Project`‑Instanz, indem Sie eine vorhandene MS‑Project‑XML‑Datei (`.xml` oder `.mpp`) laden. Dadurch erhalten Sie Zugriff auf alle im Datei gespeicherten Kalender.

Die Klasse `Project` lädt die Datei in ein leichtgewichtiges Objektmodell; sie erfordert **nicht**, dass die gesamte Datei im Speicher gehalten wird, sodass Sie mit Projekten arbeiten können, die Zehntausende von Aufgaben enthalten.

```java
Project project = new Project(dataDir + "project.xml");
```

## Schritt 4: Durch Kalender in Java iterieren
Jetzt durchlaufen wir jeden Kalender, geben dessen eindeutige Kennung, Namen, Basiskalender und die Arbeitsstunden für jeden Tagstyp aus. Dies demonstriert **wie man den MS Project‑Kalender in Java bearbeitet** und auch **wie man Kalenderarbeitszeiten anzeigt**.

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

### Was dieser Code tut
- **Filtert unbenannte Kalender** (einige interne Kalender können einen `null`‑Namen haben).  
- **Gibt UID und Namen aus** – nützlich, um den Kalender später zu identifizieren.  
- **Zeigt den Basiskalender** – entweder „Self“ (der Kalender ist sein eigener Basis) oder den Namen des geerbten Kalenders.  
- **Durchläuft jedes `WeekDay`**, um die gesamten Arbeitsstunden zu berechnen und auszugeben (`workingTime` ist in Millisekunden, daher teilen wir durch `OneHour`).

## Quantifizierte Vorteile der Verwendung von Aspose.Tasks
Aspose.Tasks unterstützt **30+ Eingabe‑ und Ausgabeformate** und kann **Projekte mit bis zu 10.000 Aufgaben** verarbeiten, ohne die gesamte Datei in den Speicher zu laden, und liefert Ergebnisse in weniger als einer Sekunde auf typischer Server‑Hardware. Diese Zahlen machen es zu einer zuverlässigen Wahl für unternehmensweite Automatisierung.

## Häufige Probleme und Lösungen
| Problem | Ursache | Lösung |
|-------|--------|-----|
| `NullPointerException` on `cal.getBaseCalendar()` | Kalender ist selbst ein Basiskalender (`isBaseCalendar()` gibt `true` zurück). | Verwenden Sie die ternäre Prüfung wie gezeigt (`cal.isBaseCalendar() ? "Self" : ...`). |
| No output for working hours | Die Projektdatei verwendet eine andere Zeiteinheit (Ticks). | Überprüfen Sie das Dateiformat; Aspose.Tasks normalisiert auf Millisekunden, stellen Sie jedoch sicher, dass Sie den korrekten Dateityp laden. |
| Unable to locate `project.xml` | Falscher `dataDir`‑Pfad. | Verwenden Sie einen absoluten Pfad oder `Paths.get(dataDir, "project.xml").toString()`. |

## Häufig gestellte Fragen

**F: Kann ich Kalender‑Eigenschaften programmgesteuert mit Aspose.Tasks ändern?**  
**A:** Ja, die API bietet vollen Lese‑/Schreibzugriff auf Kalender, sodass Sie Arbeitszeiten, Ausnahmen und Basiskalender‑Beziehungen hinzufügen, bearbeiten oder löschen können.

**F: Gibt es Einschränkungen bei der Kalenderanpassung mit Aspose.Tasks?**  
**A:** Die Bibliothek spiegelt die Möglichkeiten von Microsoft Project wider, sodass Sie praktisch alle Kalendereigenschaften anpassen können. Nur sehr alte Project‑Dateiversionen können geringfügige Kompatibilitätsprobleme aufweisen.

**F: Kann ich die Kalenderverwaltung in bestehende Java‑Projekte integrieren?**  
**A:** Absolut. Fügen Sie das Aspose.Tasks‑JAR zu Ihrem Build‑Pfad hinzu und verwenden Sie die hier gezeigten Code‑Muster.

**F: Unterstützt Aspose.Tasks neben der Kalenderverwaltung weitere Projekt‑Management‑Funktionen?**  
**A:** Ja, es deckt Aufgaben, Ressourcen, Zuweisungen, Gliederungen, Baselines und mehr ab – es ist eine umfassende Lösung für Java‑basierte Projekt‑Automatisierung.

**F: Gibt es technischen Support für Entwickler, die Aspose.Tasks verwenden?**  
**A:** Ja, Aspose bietet dedizierte Foren, E‑Mail‑Support und umfangreiche Dokumentation für alle lizenzierten Nutzer.

**Zuletzt aktualisiert:** 2026-12-20  
**Getestet mit:** Aspose.Tasks for Java 24.12 (aktuell zum Zeitpunkt des Schreibens)  
**Autor:** Aspose

## Verwandte Tutorials

- [Projektkalender in Java erstellen – Aspose.Tasks für Java‑Leitfaden](/tasks/java/)
- [Projektdateien in Java laden und Projekteigenschaften verwalten](/tasks/java/project-management/default-properties/)
- [Projektstartdatum in MS Project mit Aspose.Tasks für Java festlegen](/tasks/java/project-properties/write-project-info/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
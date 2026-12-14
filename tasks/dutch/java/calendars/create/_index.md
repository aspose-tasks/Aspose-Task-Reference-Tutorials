---
date: 2026-12-14
description: Leer hoe u een agenda programmeerbaar kunt toevoegen aan MS Project met
  Aspose.Tasks voor Java, schema's kunt aanpassen en het project kunt exporteren als
  XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Agenda toevoegen aan Project met Aspose.Tasks
og_description: Leer hoe u een agenda programmeerbaar kunt toevoegen aan MS Project
  met Aspose.Tasks voor Java, schema's kunt aanpassen en het project kunt exporteren
  als XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Hoe een agenda toe te voegen aan MS Project met Aspose.Tasks voor Java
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
title: Hoe een agenda toe te voegen aan MS Project met Aspose.Tasks voor Java
url: /nl/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een kalender toe te voegen aan MS Project met Aspose.Tasks voor Java

## Inleiding
In moderne project‑managementworkflows is **hoe een kalender toe te voegen** programmatisch een veelvoorkomende eis die uren handmatig bewerken kan elimineren. Aspose.Tasks voor Java biedt een schone, type‑veilige API waarmee u Microsoft Project‑bestanden kunt manipuleren zonder de desktopclient te starten. In deze tutorial leert u hoe u een kalender toevoegt, de werkdagen aanpast en het project opslaat als XML — allemaal met een paar eenvoudige Java‑instructies.

## Snelle antwoorden
- **Wat betekent “kalender toevoegen” in MS Project?**  
  Het betekent het invoegen van een nieuwe werktijddefinitie (kalender) in een Microsoft Project‑bestand via code.  
- **Welke bibliotheek biedt deze mogelijkheid?**  
  Aspose.Tasks voor Java levert de `Calendar`‑klasse en de `Project`‑container om kalenders te beheren.  
- **Heb ik een licentie nodig voor ontwikkeling?**  
  Een tijdelijke evaluatielicentie werkt voor testen; een volledige licentie is vereist voor productie.  
- **Kan ik het resultaat exporteren als XML?**  
  Ja — gebruik `SaveFileFormat.Xml` om een XML‑representatie van het project te genereren.  
- **Wat zijn de basisvereisten?**  
  Java JDK 8+ en de Aspose.Tasks voor Java JAR op uw classpath.

## Wat is een MS Project‑kalender maken?
Een MS Project‑kalender maken betekent programmatisch een nieuwe kalenderdefinitie toevoegen aan een projectbestand, werkdagen, uitzonderingen en dagelijkse werktijden specificeren, en vervolgens die kalender toewijzen aan taken, resources of het gehele project zodat planningsberekeningen rekening houden met de gedefinieerde werktijd.

## Waarom Aspose.Tasks voor Java gebruiken om een kalender toe te voegen aan een project?
Aspose.Tasks voor Java stelt u in staat een kalender toe te voegen zonder Microsoft Project te installeren, ondersteunt alle Project‑versies van 2007‑2021 (meer dan 5 releases), en kan exporteren naar **12** verschillende formaten — waaronder XML, MPP en P6 — waardoor bulk‑kalenderautomatisering op elke server haalbaar is. Het biedt bovendien een uitgebreide set API's voor het beheren van resources, taken en aangepaste velden, waardoor ontwikkelaars end‑to‑end project‑managementoplossingen kunnen bouwen zonder handmatige tussenkomst.

## Vereisten
- **Java Development Kit (JDK) 8 of nieuwer** geïnstalleerd en geconfigureerd.  
- **Aspose.Tasks voor Java** bibliotheek – download van de [officiële website](https://releases.aspose.com/tasks/java/) en voeg de JAR toe aan de classpath van uw project.  
- Een IDE of build‑tool (Maven/Gradle) naar keuze.

## Stapsgewijze handleiding

### Stap 1: importeer het vereiste Aspose.Tasks‑pakket
`import com.aspose.tasks.*;` brengt de Aspose.Tasks‑klassen in scope zodat u met projecten en kalenders kunt werken.

```java
import com.aspose.tasks.*;
```

### Stap 2: stel het gegevensdirectory‑pad in
Definieer waar het gegenereerde projectbestand wordt weggeschreven. Vervang de tijdelijke aanduiding door een absoluut of relatief pad op uw machine.

```java
String dataDir = "Your Data Directory";
```

### Stap 3: maak een nieuw Project‑object aan
De `Project`‑klasse is het kernobject dat een Microsoft Project‑bestand in het geheugen vertegenwoordigt.

```java
Project prj = new Project();
```

### Stap 4: definieer de kalenders die u wilt toevoegen
De `Calendar`‑klasse definieert een planning met werkdagen, uitzonderingen en werktijden voor een project.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Pro tip:** Na het toevoegen van een kalender kunt u de werkdagen aanpassen met `cal1.getWeekDays().add(...)` en de dagelijkse werktijden instellen met `cal1.getBaseCalendar().setWorkingTime(...)`.

### Stap 5: sla het project op (sla het project op als XML)
`SaveFileFormat.Xml` vertelt Aspose.Tasks om het project in XML‑formaat te schrijven.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Stap 6: toon een voltooiingsbericht
Informeer de gebruiker dat de bewerking succesvol is voltooid.

```java
System.out.println("Process completed Successfully");
```

Door deze zes beknopte stappen te volgen, heeft u met succes **een kalender aan een project toegevoegd** en het resultaat opgeslagen als een XML‑bestand.

## Veelvoorkomende problemen en oplossingen
| Probleem | Reden | Oplossing |
|----------|-------|-----------|
| **`NullPointerException` on `prj.getCalendars()`** | Projectobject niet correct geïnitialiseerd. | Zorg ervoor dat `new Project()` wordt aangeroepen voordat u de kalenders benadert. |
| **Bestand niet gevonden bij opslaan** | `dataDir` verwijst naar een niet‑bestaande map. | Maak eerst de map aan of gebruik een absoluut pad. |
| **Kalendernaam verschijnt als “no info”** | Plaatsvervangende namen werden in het voorbeeld gebruikt. | Vervang door betekenisvolle namen die het schema weergeven (bijv. “US Holiday Calendar”). |
| **Opgeslagen XML kan niet worden geopend in MS Project** | Er wordt een verouderde Aspose.Tasks‑versie gebruikt. | Werk bij naar de nieuwste Aspose.Tasks voor Java‑release. |

## Veelgestelde vragen

**V: Kan Aspose.Tasks complexe kalenders met meerdere uitzonderingen verwerken?**  
A: Ja — na het toevoegen van een kalender kunt u uitzonderingen, werktijden en niet‑werkdagen definiëren met behulp van de `WeekDay`‑klasse (vertegenwoordigt een enkele dag van de week met zijn werktijd) en de `Exception`‑klasse (vertegenwoordigt een datum‑specifieke kalenderuitzondering).

**V: Is het mogelijk de nieuwe kalender toe te wijzen aan specifieke taken?**  
A: Absoluut. Haal een taak op via `prj.getRootTask().getChildren().add("Task Name")` en stel `task.set(Tsk.CALENDAR, cal3);` in. `Tsk.CALENDAR` is een taak‑eigenschaps‑sleutel die een kalender aan een taak toewijst.

**V: Ondersteunt de bibliotheek het opslaan in andere formaten zoals MPP?**  
A: Ja. Vervang `SaveFileFormat.Xml` door `SaveFileFormat.Mpp` of `SaveFileFormat.P6` indien nodig; Aspose.Tasks ondersteunt **12** uitvoerformaten.

**V: Heb ik een licentie nodig voor ontwikkel‑builds?**  
A: Een tijdelijke evaluatielicentie is voldoende voor testen; een volledige licentie is vereist voor productie‑implementaties.

**V: Waar kan ik hulp krijgen als ik tegen problemen aanloop?**  
A: Het Aspose.Tasks‑communityforum is een uitstekende bron: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

---

**Laatst bijgewerkt:** 2026-12-14  
**Getest met:** Aspose.Tasks voor Java 24.12 (latest op het moment van schrijven)  
**Auteur:** Aspose  



## Gerelateerde tutorials

- [Hoe weekdagen te definiëren in MS Project‑kalenders – Aspose.Tasks Java](/tasks/java/calendars/)
- [Hoe projectkalender in Java in te stellen met Aspose.Tasks](/tasks/java/calendars/properties/)
- [Aangepaste kalenderuitzonderingen maken met Aspose.Tasks voor Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
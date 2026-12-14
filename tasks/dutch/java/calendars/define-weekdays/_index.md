---
date: 2026-12-14
description: Leer hoe je de agenda in MS Project instelt, de dagelijkse werktijden
  configureert en weekendwerkdagen toevoegt met Aspose.Tasks for Java. Sla het project
  op als XML met slechts een paar regels code.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: Hoe de agenda in MS Project instellen en weekdagen definiëren
og_description: Leer hoe je de agenda in MS Project instelt, weekdagen definieert
  en weekendwerkdagen toevoegt met Aspose.Tasks for Java. Volg de stapsgewijze gids
  en sla op als XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: Hoe de agenda in MS Project in te stellen – Java-gids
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
title: Hoe de agenda in MS Project instellen en weekdagen definiëren
url: /nl/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe stel je de kalender in MS Project in en definieer je weekdagen

In deze tutorial leer je **hoe je de kalender instelt** in een MS Project‑bestand programmatisch, weekdagen definiëren en aangepaste werkdagen configureren met behulp van de Aspose.Tasks‑bibliotheek voor Java. Of je nu een planningsengine bouwt, integreert met ERP‑systemen, of een projectplan moet genereren zonder Microsoft Project te openen, de onderstaande stappen laten zien hoe je een kalender maakt, dagelijkse werkuren instelt en weekendwerkdagen toevoegt in slechts een paar regels code.

## Snelle antwoorden
- **Welke bibliotheek is vereist?** Aspose.Tasks for Java.  
- **Kan ik weekendwerkdagen toevoegen?** Ja – markeer gewoon zaterdag en zondag als werkdagen.  
- **Hoe sla ik het project op?** Roep `prj.save(..., SaveFileFormat.Xml)` aan.  
- **Is een licentie nodig?** Een gratis proefversie werkt voor evaluatie; een licentie is vereist voor productiegebruik.  
- **Welke Java‑versie wordt ondersteund?** Java 8 of hoger.

## Wat is set calendar ms project?
Het instellen van de kalender in MS Project bepaalt welke dagen als werkdagen tellen, hoeveel uren elke dag bevat, en eventuele speciale uitzonderingen zoals feestdagen. Deze informatie stuurt taakplanning, resource‑toewijzing en de algehele projecttijdlijnen, en zorgt ervoor dat berekeningen de werkpatronen van de organisatie respecteren.

## Waarom Aspose.Tasks gebruiken voor kalendermanipulatie?
Aspose.Tasks geeft je programmatische controle over kalenders zonder de Microsoft Project‑UI te starten. Het draait op elk besturingssysteem dat Java ondersteunt, ondersteunt **meer dan 50 invoer‑ en uitvoerformaten**, en kan **projecten van honderden pagina’s verwerken zonder het volledige bestand in het geheugen te laden**, waardoor het ideaal is voor server‑side automatisering.

## Vereisten
- **Java Development Kit (JDK) 8+** – download van de [Oracle website](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – verkrijg de nieuwste JAR van de [Aspose.Tasks download page](https://releases.aspose.com/tasks/java/).  
- Een IDE of build‑tool (Maven/Gradle) om de Aspose.Tasks JAR aan je classpath toe te voegen.

## Pakketten importeren
`Project`, `Calendar`, `WeekDay` en verwante klassen bevinden zich in de `com.aspose.tasks` namespace. Importeer ze voordat je begint met coderen. De `Project`‑klasse vertegenwoordigt een MS Project‑bestand, terwijl `Calendar` de regels voor werktijd definieert en `WeekDay` de dagelijkse werkperioden specificeert.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Stapsgewijze handleiding

### Stap 1: maak een projectinstantie
De `Project`‑klasse is het top‑level object dat alle projectgegevens bevat, inclusief kalenders en taken.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### Stap 2: definieer een nieuwe kalender
Het `Calendar`‑object slaat werktijden, uitzonderingen en feestdagen voor het project op.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### Stap 3: voeg standaardwerkdagen toe (maandag‑donderdag)
Een `WeekDay` definieert de werktijden voor een specifieke dag van de week.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### Stap 4: voeg weekendwerkdagen toe
Als je project in het weekend loopt, voeg dan zaterdag en zondag toe als reguliere werkdagen. Dit demonstreert **add weekend working days**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### Stap 5: stel een aangepaste korte werkdag in (vrijdag)
Configureer vrijdag met een ochtendshift (9 uur‑12 uur) en een middagshift (13 uur‑16 uur) om **set daily working hours** en een aangepaste korte werkdag te illustreren.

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

### Stap 6: sla het project op als XML
De `SaveFileFormat`‑enum specificeert het bestandsformaat dat wordt gebruikt bij het opslaan van een project.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Veelvoorkomende problemen & oplossingen
| Probleem | Oplossing |
|----------|-----------|
| **Werkuren niet toegepast** | Zorg ervoor dat `setDayWorking(true)` wordt aangeroepen op elke aangepaste `WeekDay`. |
| **Bestand niet gevonden bij opslaan** | Controleer of `dataDir` naar een bestaande map wijst en dat de applicatie schrijfrechten heeft. |
| **Kalender niet weerspiegeld in taken** | Wijs de nieuw aangemaakte kalender toe aan resources of taken met `task.setCalendar(cal)`. |

## Veelgestelde vragen

**Q: Kan ik aangepaste niet‑werkdagen definiëren met Aspose.Tasks voor Java?**  
A: Ja. Stel de `DayWorking`‑eigenschap in op `false` voor elke `WeekDay` die je als niet‑werkdag wilt behandelen.

**Q: Hoe kan ik feestdagen of bedrijfsbrede uitzonderingen toevoegen?**  
A: Maak `CalendarException`‑objecten, specificeer de uitzonderingsdatums, en voeg ze toe aan `cal.getExceptions()`.

**Q: Is de bibliotheek compatibel met oudere MS Project‑versies?**  
A: Absoluut. Aspose.Tasks ondersteunt MPP-, MPT- en XML‑formaten voor meerdere Project‑versies.

**Q: Kan ik een bestaande kalender in een geïmporteerd project wijzigen?**  
A: Laad het project met `new Project("existing.mpp")`, haal de gewenste kalender op, breng wijzigingen aan en sla op.

**Q: Ondersteunt Aspose.Tasks ook terugkerende taken?**  
A: Ja, je kunt terugkerende taken maken en bewerken met de `RecurringTask`‑klasse.

## Conclusie
Je weet nu **how to set calendar** in MS Project, weekdagen definiëren, weekendwerkdagen toevoegen en een korte vrijdagplanning configureren — allemaal met Aspose.Tasks for Java. Sla het resultaat op als XML en integreer de kalenderlogica in elke Java‑gebaseerde project‑managementoplossing.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.11  
**Author:** Aspose

## Gerelateerde tutorials

- [Kalender toevoegen aan project met Aspose.Tasks for Java](/tasks/java/calendars/create/)
- [Werkdagen & werktijden bepalen met Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [Feestdagen toevoegen aan kalender en opslaan als MPP met Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
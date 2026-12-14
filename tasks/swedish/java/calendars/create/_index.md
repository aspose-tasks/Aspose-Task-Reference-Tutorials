---
date: 2026-12-14
description: Lär dig hur du programatiskt lägger till en kalender i MS Project med
  Aspose.Tasks för Java, anpassar scheman och exporterar projektet som XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Lägg till kalender i Project med Aspose.Tasks
og_description: Lär dig hur du programatiskt lägger till en kalender i MS Project
  med Aspose.Tasks för Java, anpassar scheman och exporterar projektet som XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Hur man lägger till kalender i MS Project med Aspose.Tasks för Java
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
title: Hur man lägger till kalender i MS Project med Aspose.Tasks för Java
url: /sv/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man lägger till kalender i MS Project med Aspose.Tasks för Java

## Introduktion
I moderna projekt‑hanteringsarbetsflöden är **hur man lägger till kalender** programatiskt ett vanligt krav som kan eliminera timmar av manuellt redigering. Aspose.Tasks for Java erbjuder ett rent, typ‑säkert API som låter dig manipulera Microsoft Project‑filer utan att någonsin starta skrivbordsklienten. I den här handledningen kommer du att lära dig hur du lägger till en kalender, anpassar dess arbetsdagar och sparar projektet som XML — allt med några enkla Java‑satser.

## Snabba svar
- **Vad betyder “add calendar” i MS Project?**  
  Det betyder att infoga en ny definition av arbetstid (kalender) i en Microsoft Project‑fil via kod.  
- **Vilket bibliotek tillhandahåller denna funktion?**  
  Aspose.Tasks for Java tillhandahåller `Calendar`‑klassen och `Project`‑behållaren för att hantera kalendrar.  
- **Behöver jag en licens för utveckling?**  
  En tillfällig utvärderingslicens fungerar för testning; en full licens krävs för produktionsanvändning.  
- **Kan jag exportera resultatet som XML?**  
  Ja — använd `SaveFileFormat.Xml` för att generera en XML‑representation av projektet.  
- **Vad är de grundläggande förutsättningarna?**  
  Java JDK 8+ och Aspose.Tasks for Java‑JAR‑filen på din klassökväg.

## Vad är att skapa MS Project‑kalender?
Att skapa en MS Project‑kalender innebär att programatiskt lägga till en ny kalenderdefinition i en projektfil, ange arbetsdagar, undantag och dagliga arbetstimmar, och sedan tilldela den kalendern till uppgifter, resurser eller hela projektet så att schemaläggningsberäkningarna respekterar den definierade arbetstiden.

## Varför använda Aspose.Tasks för Java för att lägga till kalender i projektet?
Aspose.Tasks for Java låter dig lägga till en kalender utan att installera Microsoft Project, stöder alla Project‑versioner från 2007‑2021 (över 5 releaser) och kan exportera till **12** olika format — inklusive XML, MPP och P6 — vilket gör massautomatisering av kalendrar möjlig på vilken server som helst. Det erbjuder också ett omfattande API‑set för att hantera resurser, uppgifter och anpassade fält, vilket möjliggör för utvecklare att bygga helhetslösningar för projekt‑hantering utan manuell inblandning.

## Förutsättningar
- **Java Development Kit (JDK) 8 eller nyare** installerat och konfigurerat.  
- **Aspose.Tasks for Java**‑bibliotek – ladda ner från den [officiella webbplatsen](https://releases.aspose.com/tasks/java/) och lägg till JAR‑filen i ditt projekts klassökväg.  
- En IDE eller byggverktyg (Maven/Gradle) efter eget val.

## Steg‑för‑steg‑guide

### Steg 1: importera det erforderliga Aspose.Tasks‑paketet
`import com.aspose.tasks.*;` importerar Aspose.Tasks‑klasserna så att du kan arbeta med projekt och kalendrar.

```java
import com.aspose.tasks.*;
```

### Steg 2: ange sökvägen till datakatalogen
Definiera var den genererade projektfilen ska skrivas. Ersätt platshållaren med en absolut eller relativ sökväg på din maskin.

```java
String dataDir = "Your Data Directory";
```

### Steg 3: skapa en ny Project‑instans
`Project`‑klassen är kärnobjektet som representerar en Microsoft Project‑fil i minnet.

```java
Project prj = new Project();
```

### Steg 4: definiera de kalendrar du vill lägga till
`Calendar`‑klassen definierar ett schema med arbetsdagar, undantag och arbetstider för ett projekt.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Pro tip:** Efter att ha lagt till en kalender kan du anpassa dess arbetsdagar med `cal1.getWeekDays().add(...)` och sätta dagliga arbetstimmar med `cal1.getBaseCalendar().setWorkingTime(...)`.

### Steg 5: spara projektet (spara projekt som XML)
`SaveFileFormat.Xml` instruerar Aspose.Tasks att skriva projektet i XML‑format.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Steg 6: visa ett slutförandemeddelande
Låt användaren veta att operationen slutfördes framgångsrikt.

```java
System.out.println("Process completed Successfully");
```

Genom att följa dessa sex koncisa steg har du framgångsrikt **lagt till en kalender i ett projekt** och sparat resultatet som en XML‑fil.

## Vanliga problem och lösningar

| Problem | Orsak | Lösning |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | Projektobjektet är inte korrekt initierat. | Se till att `new Project()` anropas innan kalendrar nås. |
| **File not found when saving** | `dataDir` pekar på en icke‑existerande mapp. | Skapa katalogen först eller använd en absolut sökväg. |
| **Calendar name appears as “no info”** | Platshållarnamn användes i exemplet. | Ersätt med meningsfulla namn som speglar schemat (t.ex. “US Holiday Calendar”). |
| **Saved XML cannot be opened in MS Project** | Använder en föråldrad Aspose.Tasks‑version. | Uppdatera till den senaste Aspose.Tasks for Java‑utgåvan. |

## Vanliga frågor

**Q: Kan Aspose.Tasks hantera komplexa kalendrar med flera undantag?**  
A: Ja – efter att ha lagt till en kalender kan du definiera undantag, arbetstimmar och icke‑arbetsdagar med hjälp av `WeekDay`‑klassen (representerar en enskild veckodag med dess arbetstid) och `Exception`‑klassen (representerar ett datum‑specifikt kalenderundantag).

**Q: Är det möjligt att tilldela den nya kalendern till specifika uppgifter?**  
A: Absolut. Hämta en uppgift via `prj.getRootTask().getChildren().add("Task Name")` och sätt `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` är en uppgiftsegenskapsnyckel som tilldelar en kalender till en uppgift.

**Q: Stöder biblioteket att spara i andra format som MPP?**  
A: Ja. Ersätt `SaveFileFormat.Xml` med `SaveFileFormat.Mpp` eller `SaveFileFormat.P6` efter behov; Aspose.Tasks stöder **12** utdataformat.

**Q: Behöver jag en licens för utvecklingsbyggen?**  
A: En tillfällig utvärderingslicens räcker för testning; en full licens krävs för produktionsdistributioner.

**Q: Var kan jag få hjälp om jag stöter på problem?**  
A: Aspose.Tasks‑community‑forumet är en utmärkt resurs: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

---

**Senast uppdaterad:** 2026-12-14  
**Testat med:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Författare:** Aspose  

## Relaterade handledningar

- [Hur man definierar veckodagar i MS Project‑kalendrar – Aspose.Tasks Java](/tasks/java/calendars/)
- [Hur man ställer in projektkalender i Java med Aspose.Tasks](/tasks/java/calendars/properties/)
- [Skapa anpassade kalenderundantag med Aspose.Tasks för Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
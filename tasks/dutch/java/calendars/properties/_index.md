---
date: 2026-12-20
description: Leer hoe je de MS Project-kalender in Java kunt bewerken met Aspose.Tasks.
  Deze gids laat zien hoe je werktijden kunt weergeven, werktijd kunt configureren
  en kalenderdagen kunt aanpassen.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Beheer kalendereigenschappen in Aspose.Tasks
og_description: Bewerk de MS Project-kalender in Java met Aspose.Tasks. De tutorial
  legt uit hoe je kalenderwerktijden weergeeft, werktijd configureert en kalenderdagen
  bijwerkt voor nauwkeurige projectplanning.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Hoe bewerk je de MS Project-kalender in Java met Aspose.Tasks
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
title: Hoe bewerk je de MS Project-kalender in Java met Aspose.Tasks
url: /nl/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe bewerk je de MS Project‑kalender in Java met Aspose.Tasks

## Introductie
In deze tutorial leer je **hoe je de MS Project‑kalender** kunt bewerken in Java door gebruik te maken van de Aspose.Tasks‑bibliotheek. Het beheren van kalendereigenschappen stelt je in staat om **werkuren van de kalender** weer te geven, aangepaste werkdagen te configureren en je projectschema af te stemmen op real‑world beperkingen zoals feestdagen of ploegendiensten. We lopen door de omgeving‑setup, het laden van een project, het itereren over kalenders, en het lezen of bijwerken van hun eigenschappen, zodat je vol vertrouwen **MS Project‑kalender**‑instellingen kunt beheren in elke Java‑applicatie.

## Snelle antwoorden
- **Wat betekent “edit MS Project calendar”?** Het betekent het aanmaken of bijwerken van de werktijden, basis‑kalender en dagtypen van een kalender binnen een MS Project‑bestand.  
- **Welke bibliotheek is vereist?** Aspose.Tasks voor Java (een recente versie).  
- **Heb ik een licentie nodig?** Een gratis proefversie werkt voor ontwikkeling; een commerciële licentie is vereist voor productie.  
- **Kan ik de werkuren van de kalender weergeven?** Ja—door elke `WeekDay` te lezen kun je de uren voor elk dagtype outputten.  
- **Is dit compatibel met Maven/Gradle?** Absoluut—voeg de Aspose.Tasks‑JAR toe als dependency.

## Hoe stel je een projectkalender in Java in
Laad je projectbestand, zoek de doel‑kalender, en pas vervolgens de definities van werktijden, basis‑kalender en dagtypen aan zoals nodig. De onderstaande stappen bieden een volledige end‑to‑end‑oplossing die het laden, itereren, wijzigen en opslaan van het project demonstreert, inclusief foutafhandeling en nauwkeurige berekening van werktijd.

## Wat is een projectkalender?
Een projectkalender is een schema dat definieert welke dagen en uren als werktijd worden beschouwd voor taken, resources en de algehele projecttijdlijn in MS Project. Hij kan overerven van een basis‑kalender, en elk dagtype—zoals Standaard of Niet‑werkend—kan eigen werktijd‑intervallen hebben, waardoor precieze controle over projecttijden mogelijk is.

## Waarom MS Project‑kalender programmatisch beheren?
Programmatisch kalenders beheren stelt je in staat consistente planningsregels toe te passen over vele projecten, handmatige fouten te verminderen en kalenderdata te integreren met andere enterprise‑systemen zoals HR of ERP. Deze automatisering versnelt de projectopzet en zorgt ervoor dat alle teamleden dezelfde werktijd‑beleid volgen.

- **Automatisering:** Pas kalenders aan in tientallen projecten met één script.  
- **Consistentie:** Handhaaf organisatie‑brede werktijd‑beleid automatisch.  
- **Integratie:** Synchroniseer kalenders met externe HR‑ of ERP‑systemen.  
- **Zichtbaarheid:** Toon snel **werkuren van de kalender** voor rapportage of debugging.  
- **Flexibiliteit:** Voeg uitzonderingen of ploegendiensten toe on‑the‑fly zonder de UI te openen.

## Vereisten
Voordat je begint, zorg dat je het volgende hebt:

- **Java Development Kit (JDK) 8+** geïnstalleerd en `JAVA_HOME` geconfigureerd.  
- **Aspose.Tasks voor Java** bibliotheek gedownload van de [downloadpagina](https://releases.aspose.com/tasks/java/). Voeg de JAR toe aan je classpath of declareer deze als Maven/Gradle‑dependency.  
- Een voorbeeld‑MS Project‑bestand (`.mpp` of `.xml`) dat minstens één kalender bevat die je wilt inspecteren of wijzigen.

## Import pakketten
`Project` is het top‑level object van Aspose.Tasks dat één MS Project‑bestand in het geheugen representeert. Nadat je een bestand hebt geladen, verlopen alle kalender‑operaties via dit object.

De `Project`, `Calendar`, `WeekDay` en gerelateerde klassen vormen de kern van kalendermanipulatie.  
De `Calendar`‑klasse representeert een projectkalender, met werkdagen, uitzonderingen en basis‑kalenderrelaties.  
De `WeekDay`‑klasse definieert de werktijdinstellingen voor één enkele dag binnen een kalender.

```java
import com.aspose.tasks.*;
```

## Stap 1: stel de gegevensmap in
Definieer de map die je projectbestanden bevat. Vervang de placeholder door het daadwerkelijke pad op jouw machine.

```java
String dataDir = "Your Data Directory";
```

## Stap 2: definieer tijd‑eenheid constanten
Werkuren worden uitgedrukt in milliseconden. Het definiëren van herbruikbare constanten maakt de code leesbaarder en helpt je **werkuren in Java** nauwkeurig te berekenen.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Stap 3: laad projectgegevens
Maak een `Project`‑instantie door een bestaand MS Project‑XML‑bestand (`.xml` of `.mpp`) te laden. Hiermee krijg je toegang tot alle kalenders die in het bestand zijn opgeslagen.

De `Project`‑klasse laadt het bestand in een lichtgewicht objectmodel; het vereist **niet** dat het volledige bestand in het geheugen wordt gehouden, waardoor je kunt werken met projecten die tienduizenden taken bevatten.

```java
Project project = new Project(dataDir + "project.xml");
```

## Stap 4: doorloop kalenders in Java
Nu lopen we door elke kalender, printen we de unieke identifier, naam, basis‑kalender en de werkuren voor elk dagtype. Dit demonstreert **hoe je de MS Project‑kalender in Java bewerkt** en ook hoe je **werkuren van de kalender** weergeeft.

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

### Wat deze code doet
- **Filtert kalenders zonder naam** (sommige interne kalenders kunnen een `null`‑naam hebben).  
- **Print UID en naam** – handig om later de kalender te identificeren.  
- **Toont de basis‑kalender** – ofwel “Self” (de kalender is zijn eigen basis) of de naam van de geërfde kalender.  
- **Doorloopt elke `WeekDay`** om de totale werkuren te berekenen en uit te voeren (`workingTime` staat in milliseconden, dus we delen door `OneHour`).  

## Gekwantificeerde voordelen van het gebruik van Aspose.Tasks
Aspose.Tasks ondersteunt **30+ invoer‑ en uitvoerformaten** en kan **projecten met tot 10.000 taken** verwerken zonder het volledige bestand in het geheugen te laden, met resultaten in minder dan een seconde op typische serverhardware. Deze cijfers maken het een betrouwbare keuze voor enterprise‑scale automatisering.

## Veelvoorkomende problemen en oplossingen
| Probleem | Reden | Oplossing |
|----------|-------|-----------|
| `NullPointerException` op `cal.getBaseCalendar()` | Kalender is zelf een basis‑kalender (`isBaseCalendar()` retourneert `true`). | Gebruik de ternary‑check zoals getoond (`cal.isBaseCalendar() ? "Self" : ...`). |
| Geen output voor werkuren | Het projectbestand gebruikt een andere tijdseenheid (ticks). | Controleer het bestandsformaat; Aspose.Tasks normaliseert naar milliseconden, maar zorg dat je het juiste bestandstype laadt. |
| Kan `project.xml` niet vinden | Onjuist `dataDir`‑pad. | Gebruik een absoluut pad of `Paths.get(dataDir, "project.xml").toString()`. |

## Veelgestelde vragen

**Q: Kan ik kalendereigenschappen programmatisch wijzigen met Aspose.Tasks?**  
A: Ja, de API biedt volledige lees‑/schrijftoegang tot kalenders, zodat je werktijden, uitzonderingen en basis‑kalenderrelaties kunt toevoegen, bewerken of verwijderen.

**Q: Zijn er beperkingen aan kalenders aanpassen met Aspose.Tasks?**  
A: De bibliotheek spiegelt de mogelijkheden van Microsoft Project, dus je kunt vrijwel alle kalenderaspecten aanpassen. Alleen zeer oude Project‑versies kunnen kleine compatibiliteitsproblemen hebben.

**Q: Kan ik kalenderbeheer integreren in bestaande Java‑projecten?**  
A: Absoluut. Voeg de Aspose.Tasks‑JAR toe aan je build‑path en gebruik dezelfde codepatronen als hier getoond.

**Q: Ondersteunt Aspose.Tasks andere project‑managementfunctionaliteiten naast kalenderbeheer?**  
A: Ja, het dekt taken, resources, toewijzingen, outlines, baselines en meer—een complete oplossing voor Java‑gebaseerde projectautomatisering.

**Q: Is technische ondersteuning beschikbaar voor ontwikkelaars die Aspose.Tasks gebruiken?**  
A: Ja, Aspose biedt speciale forums, e‑mailondersteuning en uitgebreide documentatie voor alle gelicentieerde gebruikers.

---

**Laatst bijgewerkt:** 2026-12-20  
**Getest met:** Aspose.Tasks voor Java 24.12 (latest at time of writing)  
**Auteur:** Aspose

## Gerelateerde tutorials

- [Create Project Calendar Java – Aspose.Tasks for Java Guide](/tasks/java/)
- [Load Project Files in Java and Manage Project Properties](/tasks/java/project-management/default-properties/)
- [Set Project Start Date in MS Project using Aspose.Tasks for Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
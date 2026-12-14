---
date: 2026-12-14
description: Zjistěte, jak programově přidat kalendář do MS Project pomocí Aspose.Tasks
  pro Java, přizpůsobit plány a exportovat projekt jako XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Přidat kalendář do projektu pomocí Aspose.Tasks
og_description: Zjistěte, jak programově přidat kalendář do MS Project pomocí Aspose.Tasks
  pro Java, přizpůsobit plány a exportovat projekt jako XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Jak přidat kalendář do MS Project pomocí Aspose.Tasks pro Java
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
title: Jak přidat kalendář do MS Project pomocí Aspose.Tasks pro Java
url: /cs/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak přidat kalendář do MS Project pomocí Aspose.Tasks pro Java

## Úvod
V moderních pracovních postupech řízení projektů je **jak přidat kalendář** programově častým požadavkem, který může ušetřit hodiny ruční úpravy. Aspose.Tasks pro Java nabízí čisté, typově bezpečné API, které vám umožní manipulovat se soubory Microsoft Project, aniž byste spouštěli desktopového klienta. V tomto tutoriálu se naučíte, jak přidat kalendář, přizpůsobit jeho pracovní dny a uložit projekt jako XML – vše pomocí několika jednoduchých příkazů v Javě.

## Rychlé odpovědi
- **Co znamená „add calendar“ v MS Project?**  
  Znamená to vložení nové definice pracovní doby (kalendáře) do souboru Microsoft Project pomocí kódu.  
- **Která knihovna tuto funkci poskytuje?**  
  Aspose.Tasks pro Java poskytuje třídu `Calendar` a kontejner `Project` pro správu kalendářů.  
- **Potřebuji licenci pro vývoj?**  
  Dočasná evaluační licence funguje pro testování; plná licence je vyžadována pro produkční použití.  
- **Mohu výsledek exportovat jako XML?**  
  Ano — použijte `SaveFileFormat.Xml` k vygenerování XML reprezentace projektu.  
- **Jaké jsou základní předpoklady?**  
  Java JDK 8+ a JAR Aspose.Tasks pro Java ve vaší classpath.

## Co je vytvoření kalendáře v MS Project?
Vytvoření kalendáře v MS Project znamená programově přidat novou definici kalendáře do souboru projektu, specifikovat pracovní dny, výjimky a denní pracovní hodiny, a poté přiřadit tento kalendář úkolům, zdrojům nebo celému projektu, aby výpočty harmonogramu respektovaly definovaný pracovní čas.

## Proč použít Aspose.Tasks pro Java k přidání kalendáře do projektu?
Aspose.Tasks pro Java vám umožní přidat kalendář bez instalace Microsoft Project, podporuje všechny verze Project od 2007‑2021 (více než 5 vydání) a může exportovat do **12** různých formátů — včetně XML, MPP a P6 — což umožňuje hromadnou automatizaci kalendářů na jakémkoli serveru. Také poskytuje bohatou sadu API pro práci se zdroji, úkoly a vlastními poli, což vývojářům umožňuje vytvářet kompletní řešení pro řízení projektů bez ručního zásahu.

## Požadavky
- **Java Development Kit (JDK) 8 nebo novější** nainstalovaný a nakonfigurovaný.  
- **Aspose.Tasks for Java** knihovna — stáhněte z [official website](https://releases.aspose.com/tasks/java/) a přidejte JAR do classpath vašeho projektu.  
- IDE nebo nástroj pro sestavení (Maven/Gradle) dle vašeho výběru.

## Postup krok za krokem

### Krok 1: importovat požadovaný balíček Aspose.Tasks
`import com.aspose.tasks.*;` přináší třídy Aspose.Tasks do rozsahu, takže můžete pracovat s projekty a kalendáři.

```java
import com.aspose.tasks.*;
```

### Krok 2: nastavit cestu k datovému adresáři
Definujte, kam bude zapisován vygenerovaný soubor projektu. Nahraďte zástupný znak absolutní nebo relativní cestou na vašem počítači.

```java
String dataDir = "Your Data Directory";
```

### Krok 3: vytvořit novou instanci Project
Třída `Project` je hlavní objekt, který v paměti představuje soubor Microsoft Project.

```java
Project prj = new Project();
```

### Krok 4: definovat kalendáře, které chcete přidat
Třída `Calendar` definuje rozvrh s pracovními dny, výjimkami a pracovními časy pro projekt.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Pro tip:** Po přidání kalendáře můžete přizpůsobit jeho pracovní dny pomocí `cal1.getWeekDays().add(...)` a nastavit denní pracovní hodiny pomocí `cal1.getBaseCalendar().setWorkingTime(...)`.

### Krok 5: uložit projekt (uložit projekt jako XML)
`SaveFileFormat.Xml` říká Aspose.Tasks, aby projekt zapsal ve formátu XML.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Krok 6: zobrazit zprávu o dokončení
Dejte uživateli vědět, že operace byla úspěšně dokončena.

```java
System.out.println("Process completed Successfully");
```

Po provedení těchto šesti stručných kroků jste úspěšně **přidali kalendář do projektu** a uložili výsledek jako XML soubor.

## Časté problémy a řešení
| Issue | Reason | Fix |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | Objekt projektu nebyl správně inicializován. | Ujistěte se, že je před přístupem k kalendářům voláno `new Project()`. |
| **File not found when saving** | `dataDir` ukazuje na neexistující složku. | Nejprve vytvořte adresář nebo použijte absolutní cestu. |
| **Calendar name appears as “no info”** | V ukázce byly použity zástupné názvy. | Nahraďte je smysluplnými názvy, které odrážejí rozvrh (např. „US Holiday Calendar“). |
| **Saved XML cannot be opened in MS Project** | Použití zastaralé verze Aspose.Tasks. | Aktualizujte na nejnovější verzi Aspose.Tasks pro Java. |

## Často kladené otázky

**Q: Dokáže Aspose.Tasks zvládnout složité kalendáře s více výjimkami?**  
A: Ano — po přidání kalendáře můžete definovat výjimky, pracovní hodiny a nepracovní dny pomocí třídy `WeekDay` (reprezentuje jeden den v týdnu s jeho pracovní dobou) a třídy `Exception` (reprezentuje datumově specifickou výjimku kalendáře).

**Q: Je možné přiřadit nový kalendář konkrétním úkolům?**  
A: Rozhodně. Získejte úkol pomocí `prj.getRootTask().getChildren().add("Task Name")` a nastavte `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` je klíč vlastnosti úkolu, který přiřazuje kalendář úkolu.

**Q: Podporuje knihovna ukládání do jiných formátů, jako je MPP?**  
A: Ano. Nahraďte `SaveFileFormat.Xml` za `SaveFileFormat.Mpp` nebo `SaveFileFormat.P6` podle potřeby; Aspose.Tasks podporuje **12** výstupních formátů.

**Q: Potřebuji licenci pro vývojové sestavení?**  
A: Dočasná evaluační licence stačí pro testování; plná licence je vyžadována pro produkční nasazení.

**Q: Kde mohu získat pomoc, pokud narazím na problémy?**  
A: Fórum komunity Aspose.Tasks je vynikajícím zdrojem: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

---

**Poslední aktualizace:** 2026-12-14  
**Testováno s:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Autor:** Aspose  



## Související tutoriály

- [Jak definovat pracovní dny v kalendářích MS Project – Aspose.Tasks Java](/tasks/java/calendars/)
- [Jak nastavit kalendář projektu v Javě s Aspose.Tasks](/tasks/java/calendars/properties/)
- [Vytvořit vlastní výjimky kalendáře s Aspose.Tasks pro Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
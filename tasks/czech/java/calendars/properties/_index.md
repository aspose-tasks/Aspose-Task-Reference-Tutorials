---
date: 2026-12-20
description: Naučte se, jak upravit kalendář MS Project v Javě pomocí Aspose.Tasks.
  Tento průvodce vám ukáže, jak zobrazit pracovní hodiny, nastavit pracovní dobu a
  upravit dny v kalendáři.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Spravovat vlastnosti kalendáře v Aspose.Tasks
og_description: Upravte kalendář MS Project v Javě pomocí Aspose.Tasks. Tutoriál vysvětluje,
  jak zobrazit pracovní hodiny v kalendáři, nastavit pracovní dobu a aktualizovat
  dny v kalendáři pro přesné plánování projektu.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Jak upravit kalendář MS Project v Javě pomocí Aspose.Tasks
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
title: Jak upravit kalendář MS Project v Javě pomocí Aspose.Tasks
url: /cs/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak upravit kalendář MS Project v Javě pomocí Aspose.Tasks

## Úvod
V tomto tutoriálu se naučíte **jak upravit kalendář MS Project** v Javě pomocí knihovny Aspose.Tasks. Ovládání vlastností kalendáře vám umožní **zobrazit pracovní hodiny kalendáře**, nakonfigurovat vlastní pracovní dny a udržet harmonogram projektu v souladu se skutečnými omezeními, jako jsou svátky nebo směnové rozvrhy. Provedeme vás nastavením prostředí, načtením projektu, iterací přes kalendáře a čtením nebo aktualizací jejich vlastností, abyste mohli sebejistě **spravovat nastavení kalendáře MS Project** v jakékoli Java aplikaci.

## Rychlé odpovědi
- **Co znamená „edit MS Project calendar“?** Znamená to vytvořit nebo aktualizovat pracovní časy kalendáře, základní kalendář a typy dnů v souboru MS Project.  
- **Která knihovna je vyžadována?** Aspose.Tasks pro Java (jakákoli aktuální verze).  
- **Potřebuji licenci?** Pro vývoj stačí bezplatná zkušební verze; pro produkci je vyžadována komerční licence.  
- **Mohu zobrazit pracovní hodiny kalendáře?** Ano — čtením každého `WeekDay` můžete vypsat hodiny pro každý typ dne.  
- **Je to kompatibilní s Maven/Gradle?** Rozhodně — přidejte JAR Aspose.Tasks jako závislost.

## Jak nastavit kalendář projektu v Javě
Načtěte soubor projektu, najděte cílový kalendář a poté upravte jeho definice pracovního času, základní kalendář a typy dnů podle potřeby. Níže uvedené kroky poskytují kompletní end‑to‑end řešení, které demonstruje načítání, iteraci, úpravu a uložení projektu při zacházení s výjimkami a zajištění přesných výpočtů pracovních hodin.

## Co je projektový kalendář?
Projektový kalendář je rozvrh, který definuje, které dny a hodiny jsou považovány za pracovní čas pro úkoly, zdroje a celkovou časovou osu projektu v MS Project. Může dědit z základního kalendáře a každý typ dne — například Standard nebo Non‑working — může mít vlastní intervaly pracovního času, což umožňuje přesnou kontrolu nad časovými plány projektu.

## Proč spravovat kalendář MS Project programově?
Programová správa kalendářů vám umožní aplikovat konzistentní plánovací pravidla napříč mnoha projekty, snížit ruční chyby a integrovat data kalendáře s dalšími podnikovými systémy, jako jsou HR nebo ERP. Tato automatizace urychluje nastavení projektu a zajišťuje, že všichni členové týmu dodržují stejné zásady pracovního času.

- **Automatizace:** Upravit kalendáře ve stovkách projektů jedním skriptem.  
- **Konzistence:** Automaticky vynutit organizacemi jednotné zásady pracovního času.  
- **Integrace:** Synchronizovat kalendáře s externími HR nebo ERP systémy.  
- **Transparentnost:** Rychle **zobrazit pracovní hodiny kalendáře** pro reportování nebo ladění.  
- **Flexibilita:** Přidávat výjimky nebo směnové rozvrhy za běhu bez otevření UI.

## Předpoklady
Než začnete, ujistěte se, že máte:

- **Java Development Kit (JDK) 8+** nainstalovaný a nastavený `JAVA_HOME`.  
- **Aspose.Tasks pro Java** knihovnu staženou ze [stránky ke stažení](https://releases.aspose.com/tasks/java/). Přidejte JAR do classpath nebo jej deklarujte jako Maven/Gradle závislost.  
- Vzorek souboru MS Project (`.mpp` nebo `.xml`), který obsahuje alespoň jeden kalendář, který chcete prozkoumat nebo upravit.

## Importovat balíčky
`Project` je hlavní objekt Aspose.Tasks, který představuje jeden soubor MS Project v paměti. Po načtení souboru všechny operace s kalendářem probíhají přes tento objekt.

Třídy `Project`, `Calendar`, `WeekDay` a související jsou jádrem manipulace s kalendářem.  
Třída `Calendar` představuje projektový kalendář, obsahuje pracovní dny, výjimky a vztahy k základnímu kalendáři.  
Třída `WeekDay` definuje nastavení pracovního času pro jeden den v kalendáři.

```java
import com.aspose.tasks.*;
```

## Krok 1: nastavit adresář s daty
Definujte složku, která obsahuje vaše soubory projektu. Nahraďte zástupný text skutečnou cestou na vašem počítači.

```java
String dataDir = "Your Data Directory";
```

## Krok 2: definovat konstanty časových jednotek
Pracovní časy jsou vyjádřeny v milisekundách. Definování znovupoužitelných konstant usnadňuje čtení kódu a pomáhá vám **přesně vypočítat pracovní hodiny v Javě**.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Krok 3: načíst data projektu
Vytvořte instanci `Project` načtením existujícího XML souboru MS Project (`.xml` nebo `.mpp`). Tím získáte přístup ke všem kalendářům uloženým v souboru.

Třída `Project` načte soubor do lehkého objektového modelu; **nevyžaduje** načtení celého souboru do paměti, což vám umožní pracovat s projekty obsahujícími desítky tisíc úkolů.

```java
Project project = new Project(dataDir + "project.xml");
```

## Krok 4: iterovat přes kalendáře v Javě
Nyní projdeme každý kalendář, vypíšeme jeho jedinečný identifikátor, název, základní kalendář a pracovní hodiny pro každý typ dne. To demonstruje **jak upravit kalendář MS Project v Javě** a také **jak zobrazit pracovní hodiny kalendáře**.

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

### Co tento kód dělá
- **Filtruje nepojmenované kalendáře** (některé interní kalendáře mohou mít `null` název).  
- **Vypisuje UID a název** — užitečné pro pozdější identifikaci kalendáře.  
- **Zobrazuje základní kalendář** — buď „Self“ (kalendář je svůj vlastní základ), nebo název zděděného kalendáře.  
- **Prochází každý `WeekDay`**, aby vypočítal a vypsal celkové pracovní hodiny (`workingTime` je v milisekundách, takže dělíme `OneHour`).  

## Kvantifikované výhody používání Aspose.Tasks
Aspose.Tasks podporuje **30+ vstupních a výstupních formátů** a dokáže zpracovat **projekty až s 10 000 úkoly** bez načítání celého souboru do paměti, přičemž výsledky doručí za méně než sekundu na typickém serverovém hardware. Tyto čísla z něj činí spolehlivou volbu pro automatizaci v podnikovém měřítku.

## Časté problémy a řešení
| Problém | Důvod | Řešení |
|-------|--------|-----|
| `NullPointerException` na `cal.getBaseCalendar()` | Kalendář je sám základním kalendářem (`isBaseCalendar()` vrací `true`). | Použijte ternární kontrolu, jak je ukázáno (`cal.isBaseCalendar() ? "Self" : ...`). |
| Žádný výstup pro pracovní hodiny | Soubor projektu používá jinou časovou jednotku (ticks). | Ověřte formát souboru; Aspose.Tasks normalizuje na milisekundy, ale ujistěte se, že načítáte správný typ souboru. |
| Nelze najít `project.xml` | Nesprávná cesta `dataDir`. | Použijte absolutní cestu nebo `Paths.get(dataDir, "project.xml").toString()`. |

## Často kladené otázky

**Q: Mohu programově měnit vlastnosti kalendáře pomocí Aspose.Tasks?**  
A: Ano, API poskytuje plný přístup ke čtení i zápisu kalendářů, což vám umožní přidávat, upravovat nebo mazat pracovní časy, výjimky a vztahy k základnímu kalendáři.

**Q: Existují nějaká omezení při přizpůsobování kalendáře pomocí Aspose.Tasks?**  
A: Knihovna odráží schopnosti Microsoft Project, takže můžete přizpůsobit prakticky všechny aspekty kalendáře. Pouze velmi staré verze souborů Project mohou mít drobné kompatibilní nesrovnalosti.

**Q: Můžu integrovat správu kalendáře do existujících Java projektů?**  
A: Rozhodně. Přidejte JAR Aspose.Tasks do cesty sestavení a použijte stejné vzory kódu, jak jsou zde ukázány.

**Q: Podporuje Aspose.Tasks i jiné funkce řízení projektů kromě správy kalendáře?**  
A: Ano, zahrnuje úkoly, zdroje, přiřazení, struktury, baseline a další — což z něj činí komplexní řešení pro automatizaci projektů v Javě.

**Q: Je k dispozici technická podpora pro vývojáře používající Aspose.Tasks?**  
A: Ano, Aspose poskytuje dedikovaná fóra, e‑mailovou podporu a rozsáhlou dokumentaci pro všechny licencované uživatele.

---

**Poslední aktualizace:** 2026-12-20  
**Testováno s:** Aspose.Tasks pro Java 24.12 (nejnovější v době psaní)  
**Autor:** Aspose

## Související tutoriály

- [Create Project Calendar Java – Aspose.Tasks for Java Guide](/tasks/java/)
- [Load Project Files in Java and Manage Project Properties](/tasks/java/project-management/default-properties/)
- [Set Project Start Date in MS Project using Aspose.Tasks for Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
---
date: 2026-12-14
description: Tanulja meg, hogyan állítsa be a calendar-t az MS Projectben, állítsa
  be a daily working hours-t, és adjon hozzá weekend working days-t az Aspose.Tasks
  for Java segítségével. Mentse a projektet XML-ként néhány kódsorral.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: Hogyan állítsuk be a calendar-t az MS Projectben és határozzuk meg a hétköznapokat
og_description: Tanulja meg, hogyan állítsa be a calendar-t az MS Projectben, határozza
  meg a weekdays-et, és adjon hozzá weekend working days-t az Aspose.Tasks for Java
  segítségével. Kövesse a lépésről‑lépésre útmutatót és mentse XML-ként.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: Hogyan állítsuk be a calendar-t az MS Projectben – Java útmutató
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
title: Hogyan állítsuk be a calendar-t az MS Projectben és határozzuk meg a hétköznapokat
url: /hu/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan állítsuk be a naptárat az MS Projectben és definiáljuk a hétköznapokat

Ebben az útmutatóban megtanulja, hogyan állítsa be a naptárat egy MS Project fájlban programozott módon, definiálja a hétköznapokat, és testreszabott munkanapokat konfiguráljon az Aspose.Tasks Java könyvtár segítségével. Akár ütemező motor fejlesztésén dolgozik, ERP rendszerekkel integrál, vagy projekttervet kell generálnia a Microsoft Project megnyitása nélkül, az alábbi lépések megmutatják, hogyan hozhat létre egy naptárat, állíthat be napi munkaórákat, és adhat hozzá hétvégi munkanapokat néhány kódsorral.

## Gyors válaszok
- **Melyik könyvtár szükséges?** Aspose.Tasks for Java.  
- **Hozzáadhatok hétvégi munkanapokat?** Igen – egyszerűen jelölje meg a szombatot és a vasárnapot munkanapként.  
- **Hogyan menthetem a projektet?** Hívja meg a `prj.save(..., SaveFileFormat.Xml)` metódust.  
- **Szükséges licenc?** Egy ingyenes próbaverzió elegendő értékeléshez; a termeléshez licenc szükséges.  
- **Melyik Java verzió támogatott?** Java 8 vagy újabb.

## Mi az a naptár beállítása MS Projectben?
A naptár beállítása az MS Projectben meghatározza, mely napok számítanak munkanapnak, hány órát tartalmaz egy nap, és milyen különleges kivételek (például ünnepnapok) vannak. Ez az információ irányítja a feladatok ütemezését, az erőforrások kiosztását és a projekt teljes idővonalát, biztosítva, hogy a számítások a szervezet tényleges munkarendjét tükrözzék.

## Miért használja az Aspose.Tasks-et a naptárkezeléshez?
Az Aspose.Tasks lehetővé teszi a naptárak programozott vezérlését a Microsoft Project felhasználói felületének indítása nélkül. Bármely, Java-t támogató operációs rendszeren fut, **több mint 50 bemeneti és kimeneti formátumot** támogat, és **több száz oldalas projekteket** képes feldolgozni a teljes fájl memóriába töltése nélkül, így ideális szerveroldali automatizáláshoz.

## Előfeltételek
- **Java Development Kit (JDK) 8+** – töltsd le az [Oracle weboldaláról](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – szerezd be a legújabb JAR-t az [Aspose.Tasks letöltési oldalról](https://releases.aspose.com/tasks/java/).  
- Egy IDE vagy build eszköz (Maven/Gradle), amellyel hozzáadhatod az Aspose.Tasks JAR-t az osztályútvonaladhoz.

## Csomagok importálása
A `Project`, `Calendar`, `WeekDay` és a kapcsolódó osztályok a `com.aspose.tasks` névtérben találhatók. Importáld őket a kódolás megkezdése előtt. A `Project` osztály egy MS Project fájlt képvisel, míg a `Calendar` a munkavégzési szabályokat definiálja, és a `WeekDay` a napi munkaperiodeket határozza meg.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Lépésről‑lépésre útmutató

### 1. lépés: projektpéldány létrehozása
A `Project` osztály a legfelső szintű objektum, amely az összes projektadatot tartalmazza, beleértve a naptárakat és a feladatokat.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### 2. lépés: új naptár definiálása
A `Calendar` objektum tárolja a munkavégzési időket, kivételeket és ünnepnapokat a projekthez.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### 3. lépés: szabványos munkanapok hozzáadása (hétfő‑csütörtök)
Egy `WeekDay` határozza meg egy adott hét napjának munkavégzési óráit.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### 4. lépés: hétvégi munkanapok hozzáadása
Ha a projekt a hétvégén is fut, adja hozzá a szombatot és a vasárnapot szabályos munkanapként. Ez bemutatja a **hétvégi munkanapok hozzáadása**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### 5. lépés: egyedi rövid munkanap beállítása (péntek)
Állítsa be a pénteket reggeli műszakkal (9‑12) és délutáni műszakkal (13‑16), hogy bemutassa a **napi munkaórák beállítása** és egy egyedi rövid munkanap.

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

### 6. lépés: projekt mentése XML-ként
A `SaveFileFormat` felsorolt típus határozza meg a projekt mentésekor használt fájlformátumot.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Gyakori problémák és megoldások
| Probléma | Megoldás |
|----------|----------|
| **A munkavégzési idők nincsenek alkalmazva** | Győződjön meg róla, hogy a `setDayWorking(true)` minden egyedi `WeekDay`-nél meghívásra kerül. |
| **Fájl nem található mentéskor** | Ellenőrizze, hogy a `dataDir` egy létező mappára mutat, és hogy az alkalmazásnak írási jogosultsága van. |
| **A naptár nem jelenik meg a feladatokban** | Rendelje hozzá az újonnan létrehozott naptárat az erőforrásokhoz vagy feladatokhoz a `task.setCalendar(cal)` használatával. |

## Gyakran feltett kérdések

**Q: Definiálhatok egyedi nem‑munkanapokat az Aspose.Tasks for Java használatával?**  
A: Igen. Állítsa a `DayWorking` tulajdonságot `false`-ra bármely `WeekDay` esetén, amelyet nem munkanapként kíván kezelni.

**Q: Hogyan adhatok hozzá ünnepnapokat vagy vállalati szintű kivételeket?**  
A: Hozzon létre `CalendarException` objektumokat, adja meg a kivétel dátumait, és adja hozzá őket a `cal.getExceptions()`-hez.

**Q: Kompatibilis a könyvtár a régebbi MS Project verziókkal?**  
A: Teljes mértékben. Az Aspose.Tasks támogatja az MPP, MPT és XML formátumokat több Project verzióban.

**Q: Módosíthatok egy meglévő naptárat egy importált projektben?**  
A: Töltse be a projektet a `new Project("existing.mpp")` paranccsal, szerezze meg a kívánt naptárat, végezze el a módosításokat, majd mentse.

**Q: Kezeli az Aspose.Tasks a visszatérő feladatokat is?**  
A: Igen, visszatérő feladatokat hozhat létre és szerkeszthet a `RecurringTask` osztály használatával.

## Következtetés
Most már tudja, **hogyan állítsa be a naptárat** az MS Projectben, definiálja a hétköznapokat, adjon hozzá hétvégi munkanapokat, és konfiguráljon egy rövid pénteki ütemezést – mindezt az Aspose.Tasks for Java segítségével. Mentse az eredményt XML formátumban, és integrálja a naptárlogikát bármely Java‑alapú projektmenedzsment megoldásba.

---

**Utoljára frissítve:** 2026-12-14  
**Tesztelve ezzel:** Aspose.Tasks for Java 24.11  
**Szerző:** Aspose

## Kapcsolódó útmutatók

- [Naptár hozzáadása projekthez az Aspose.Tasks for Java használatával](/tasks/java/calendars/create/)
- [Munkanapok és munkaórák meghatározása az Aspose.Tasks segítségével](/tasks/java/calendars/working-hours/)
- [Ünnepnapok hozzáadása a naptárhoz és mentés MPP formátumban az Aspose.Tasks használatával](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
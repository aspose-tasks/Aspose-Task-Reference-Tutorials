---
date: 2026-12-14
description: Dowiedz się, jak ustawić calendar w MS Project, ustawić daily working
  hours i dodać weekend working days przy użyciu Aspose.Tasks for Java. Zapisz projekt
  jako XML w kilku linijkach kodu.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: Jak ustawić calendar w MS Project i zdefiniować weekdays
og_description: Dowiedz się, jak ustawić calendar w MS Project, zdefiniować weekdays
  i dodać weekend working days przy użyciu Aspose.Tasks for Java. Postępuj zgodnie
  z przewodnikiem krok po kroku i zapisz jako XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: Jak ustawić calendar w MS Project – przewodnik Java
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
title: Jak ustawić calendar w MS Project i zdefiniować weekdays
url: /pl/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak ustawić kalendarz w MS Project i zdefiniować dni robocze

W tym samouczku dowiesz się **jak ustawić kalendarz** w pliku MS Project programowo, zdefiniować dni robocze oraz skonfigurować niestandardowe dni pracy przy użyciu biblioteki Aspose.Tasks dla Java. Niezależnie od tego, czy tworzysz silnik planowania, integrujesz się z systemami ERP, czy potrzebujesz wygenerować plan projektu bez otwierania Microsoft Project, poniższe kroki pokażą, jak utworzyć kalendarz, ustawić dzienne godziny pracy i dodać weekendowe dni pracy w kilku linijkach kodu.

## Szybkie odpowiedzi
- **Jakiej biblioteki wymaga?** Aspose.Tasks for Java.  
- **Czy mogę dodać weekendowe dni robocze?** Tak – po prostu oznacz sobotę i niedzielę jako dni robocze.  
- **Jak zapisać projekt?** Wywołaj `prj.save(..., SaveFileFormat.Xml)`.  
- **Czy wymagana jest licencja?** Darmowa wersja próbna działa w ocenie; licencja jest wymagana w produkcji.  
- **Która wersja Java jest wspierana?** Java 8 lub nowsza.

## Co to jest ustawianie kalendarza w MS Project?
Ustawianie kalendarza w MS Project określa, które dni liczą się jako dni robocze, ile godzin zawiera każdy dzień oraz wszelkie specjalne wyjątki, takie jak święta. Informacje te sterują harmonogramowaniem zadań, przydziałem zasobów i ogólnymi terminami projektu, zapewniając, że obliczenia odzwierciedlają rzeczywiste wzorce pracy organizacji.

## Dlaczego używać Aspose.Tasks do manipulacji kalendarzem?
Aspose.Tasks daje programistyczną kontrolę nad kalendarzami bez uruchamiania interfejsu Microsoft Project. Działa na każdym systemie operacyjnym obsługującym Javę, obsługuje **ponad 50 formatów wejścia i wyjścia** oraz może przetwarzać **projekty wielostronicowe bez ładowania całego pliku do pamięci**, co czyni go idealnym do automatyzacji po stronie serwera.

## Wymagania wstępne
- **Java Development Kit (JDK) 8+** – pobierz ze strony [Oracle website](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – pobierz najnowszy JAR ze [Aspose.Tasks download page](https://releases.aspose.com/tasks/java/).  
- IDE lub narzędzie budujące (Maven/Gradle), aby dodać JAR Aspose.Tasks do classpath.

## Importowanie pakietów
`Project`, `Calendar`, `WeekDay` i powiązane klasy znajdują się w przestrzeni nazw `com.aspose.tasks`. Zaimportuj je przed rozpoczęciem kodowania. Klasa `Project` reprezentuje plik MS Project, natomiast `Calendar` definiuje zasady czasu pracy, a `WeekDay` określa dzienne okresy pracy.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Przewodnik krok po kroku

### Krok 1: utwórz instancję projektu
Klasa `Project` jest obiektem najwyższego poziomu, który przechowuje wszystkie dane projektu, w tym kalendarze i zadania.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### Krok 2: zdefiniuj nowy kalendarz
Obiekt `Calendar` przechowuje godziny pracy, wyjątki i święta dla projektu.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### Krok 3: dodaj standardowe dni robocze (poniedziałek‑czwartek)
`WeekDay` definiuje godziny pracy dla konkretnego dnia tygodnia.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### Krok 4: dodaj weekendowe dni robocze
Jeśli Twój projekt działa w weekendy, dodaj sobotę i niedzielę jako regularne dni robocze. To demonstruje **dodawanie weekendowych dni roboczych**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### Krok 5: ustaw niestandardowy krótki dzień roboczy (piątek)
Skonfiguruj piątek z poranną zmianą (9 – 12) i popołudniową zmianą (13 – 16), aby zilustrować **ustawianie dziennych godzin pracy** i niestandardowy krótki dzień pracy.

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

### Krok 6: zapisz projekt jako XML
Enum `SaveFileFormat` określa format pliku używany przy zapisywaniu projektu.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Typowe problemy i rozwiązania
| Problem | Rozwiązanie |
|-------|----------|
| **Czasy pracy nie zastosowane** | Upewnij się, że `setDayWorking(true)` jest wywoływane dla każdego niestandardowego `WeekDay`. |
| **Plik nie znaleziony podczas zapisywania** | Sprawdź, czy `dataDir` wskazuje istniejący folder i czy aplikacja ma uprawnienia do zapisu. |
| **Kalendarz nie odzwierciedlony w zadaniach** | Przypisz nowo utworzony kalendarz do zasobów lub zadań przy użyciu `task.setCalendar(cal)`. |

## Najczęściej zadawane pytania

**Q: Czy mogę zdefiniować niestandardowe dni wolne od pracy przy użyciu Aspose.Tasks dla Java?**  
A: Tak. Ustaw właściwość `DayWorking` na `false` dla dowolnego `WeekDay`, który ma być dniem wolnym od pracy.

**Q: Jak mogę dodać święta lub ogólne wyjątki firmowe?**  
A: Utwórz obiekty `CalendarException`, określ daty wyjątków i dodaj je do `cal.getExceptions()`.

**Q: Czy biblioteka jest kompatybilna ze starszymi wersjami MS Project?**  
A: Zdecydowanie. Aspose.Tasks obsługuje formaty MPP, MPT i XML w wielu wersjach Project.

**Q: Czy mogę zmodyfikować istniejący kalendarz w zaimportowanym projekcie?**  
A: Załaduj projekt przy użyciu `new Project("existing.mpp")`, pobierz żądany kalendarz, wprowadź zmiany i zapisz.

**Q: Czy Aspose.Tasks obsługuje także zadania cykliczne?**  
A: Tak, możesz tworzyć i edytować zadania cykliczne przy użyciu klasy `RecurringTask`.

## Podsumowanie
Teraz wiesz **jak ustawić kalendarz** w MS Project, definiować dni robocze, dodawać weekendowe dni pracy i konfigurować krótki harmonogram piątku — wszystko przy użyciu Aspose.Tasks dla Java. Zapisz wynik jako XML i zintegrować logikę kalendarza w dowolnym rozwiązaniu do zarządzania projektami opartym na Javie.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.11  
**Author:** Aspose

## Powiązane samouczki

- [Dodaj kalendarz do projektu przy użyciu Aspose.Tasks dla Java](/tasks/java/calendars/create/)
- [Określ dni robocze i godziny pracy przy użyciu Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [Dodaj święta do kalendarza i zapisz jako MPP przy użyciu Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
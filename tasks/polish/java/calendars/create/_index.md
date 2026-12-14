---
date: 2026-12-14
description: Dowiedz się, jak dodać calendar do MS Project programmatically przy użyciu
  Aspose.Tasks for Java, customize schedules oraz export projekt jako XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Dodaj Calendar do Project przy użyciu Aspose.Tasks
og_description: Dowiedz się, jak dodać calendar do MS Project programmatically przy
  użyciu Aspose.Tasks for Java, customize schedules oraz export projekt jako XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Jak dodać calendar do MS Project przy użyciu Aspose.Tasks for Java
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
title: Jak dodać calendar do MS Project przy użyciu Aspose.Tasks for Java
url: /pl/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak dodać kalendarz do MS Project przy użyciu Aspose.Tasks for Java

## Wprowadzenie
W nowoczesnych przepływach pracy zarządzania projektami, **how to add calendar** programowo jest częstym wymaganiem, które może wyeliminować godziny ręcznej edycji. Aspose.Tasks for Java oferuje czyste, typowo‑bezpieczne API, które pozwala manipulować plikami Microsoft Project bez uruchamiania klienta desktopowego. W tym samouczku nauczysz się, jak dodać kalendarz, dostosować jego dni robocze oraz zapisać projekt jako XML — wszystko przy użyciu kilku prostych instrukcji Java.

## Szybkie odpowiedzi
- **Co oznacza „add calendar” w MS Project?**  
  Oznacza to wstawienie nowej definicji czasu pracy (kalendarza) do pliku Microsoft Project za pomocą kodu.  
- **Która biblioteka zapewnia tę funkcjonalność?**  
  Aspose.Tasks for Java udostępnia klasę `Calendar` oraz kontener `Project` do zarządzania kalendarzami.  
- **Czy potrzebna jest licencja do rozwoju?**  
  Tymczasowa licencja ewaluacyjna wystarcza do testów; pełna licencja jest wymagana w środowisku produkcyjnym.  
- **Czy mogę wyeksportować wynik jako XML?**  
  Tak — użyj `SaveFileFormat.Xml`, aby wygenerować reprezentację projektu w formacie XML.  
- **Jakie są podstawowe wymagania?**  
  Java JDK 8+ oraz plik JAR Aspose.Tasks for Java w classpath.

## Co to jest tworzenie kalendarza w MS Project?
Tworzenie kalendarza w MS Project oznacza programowe dodanie nowej definicji kalendarza do pliku projektu, określenie dni roboczych, wyjątków oraz dziennych godzin pracy, a następnie przypisanie tego kalendarza do zadań, zasobów lub całego projektu, aby obliczenia harmonogramu uwzględniały zdefiniowany czas pracy.

## Dlaczego używać Aspose.Tasks for Java do dodawania kalendarza do projektu?
Aspose.Tasks for Java pozwala dodać kalendarz bez instalacji Microsoft Project, obsługuje wszystkie wersje Project od 2007‑2021 (ponad 5 wydań) i może eksportować do **12** różnych formatów — w tym XML, MPP i P6 — co umożliwia masową automatyzację kalendarzy na dowolnym serwerze. Dostarcza także bogaty zestaw API do obsługi zasobów, zadań i pól niestandardowych, umożliwiając programistom tworzenie kompleksowych rozwiązań zarządzania projektami bez ręcznej interwencji.

## Prerequisites
- **Java Development Kit (JDK) 8 lub nowszy** zainstalowany i skonfigurowany.  
- **Aspose.Tasks for Java** – pobierz z [oficjalnej strony](https://releases.aspose.com/tasks/java/) i dodaj plik JAR do classpath projektu.  
- Środowisko IDE lub narzędzie budujące (Maven/Gradle) według własnego wyboru.

## Przewodnik krok po kroku

### Krok 1: importuj wymagany pakiet Aspose.Tasks
`import com.aspose.tasks.*;` brings the Aspose.Tasks classes into scope so you can work with projects and calendars.

```java
import com.aspose.tasks.*;
```

### Krok 2: ustaw ścieżkę katalogu danych
Określ, gdzie zostanie zapisany wygenerowany plik projektu. Zastąp placeholder absolutną lub względną ścieżką na swoim komputerze.

```java
String dataDir = "Your Data Directory";
```

### Krok 3: utwórz nową instancję Project
Klasa `Project` jest podstawowym obiektem reprezentującym w pamięci plik Microsoft Project.

```java
Project prj = new Project();
```

### Krok 4: zdefiniuj kalendarze, które chcesz dodać
Klasa `Calendar` definiuje harmonogram z dniami roboczymi, wyjątkami i godzinami pracy dla projektu.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Wskazówka:** Po dodaniu kalendarza możesz dostosować jego dni robocze za pomocą `cal1.getWeekDays().add(...)` oraz ustawić dzienne godziny pracy używając `cal1.getBaseCalendar().setWorkingTime(...)`.

### Krok 5: zapisz projekt (zapisz projekt jako XML)
`SaveFileFormat.Xml` instruuje Aspose.Tasks, aby zapisał projekt w formacie XML.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Krok 6: wyświetl komunikat o zakończeniu
Poinformuj użytkownika, że operacja zakończyła się pomyślnie.

```java
System.out.println("Process completed Successfully");
```

Postępując zgodnie z tymi sześcioma zwięzłymi krokami, pomyślnie **dodałeś kalendarz do projektu** i zapisałeś wynik jako plik XML.

## Częste problemy i rozwiązania
| Problem | Przyczyna | Rozwiązanie |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | Obiekt projektu nie został poprawnie zainicjowany. | Upewnij się, że przed dostępem do kalendarzy wywołano `new Project()`. |
| **File not found when saving** | `dataDir` wskazuje na nieistniejący folder. | Utwórz najpierw katalog lub użyj ścieżki bezwzględnej. |
| **Calendar name appears as “no info”** | W przykładzie użyto nazw zastępczych. | Zastąp je znaczącymi nazwami odzwierciedlającymi harmonogram (np. „Kalendarz świąt USA”). |
| **Saved XML cannot be opened in MS Project** | Używana jest przestarzała wersja Aspose.Tasks. | Zaktualizuj do najnowszej wersji Aspose.Tasks for Java. |

## Najczęściej zadawane pytania

**Q: Czy Aspose.Tasks obsługuje złożone kalendarze z wieloma wyjątkami?**  
A: Tak — po dodaniu kalendarza możesz definiować wyjątki, godziny pracy i dni wolne, używając klasy `WeekDay` (reprezentuje pojedynczy dzień tygodnia wraz z jego godzinami pracy) oraz klasy `Exception` (reprezentuje wyjątkowy kalendarz przypisany do konkretnej daty).

**Q: Czy można przypisać nowy kalendarz do konkretnych zadań?**  
A: Oczywiście. Pobierz zadanie za pomocą `prj.getRootTask().getChildren().add("Task Name")` i ustaw `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` jest kluczem właściwości zadania, który przypisuje kalendarz do zadania.

**Q: Czy biblioteka obsługuje zapisy w innych formatach, takich jak MPP?**  
A: Tak. W razie potrzeby zamień `SaveFileFormat.Xml` na `SaveFileFormat.Mpp` lub `SaveFileFormat.P6`; Aspose.Tasks obsługuje **12** formatów wyjściowych.

**Q: Czy potrzebna jest licencja do wersji deweloperskich?**  
A: Tymczasowa licencja ewaluacyjna wystarcza do testów; pełna licencja jest wymagana w środowiskach produkcyjnych.

**Q: Gdzie mogę uzyskać pomoc w razie problemów?**  
A: Forum społeczności Aspose.Tasks jest doskonałym źródłem pomocy: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

**Ostatnia aktualizacja:** 2026-12-14  
**Testowano z:** Aspose.Tasks for Java 24.12 (najnowsza w momencie pisania)  
**Autor:** Aspose  



## Powiązane samouczki

- [Jak definiować dni tygodnia w kalendarzach MS Project – Aspose.Tasks Java](/tasks/java/calendars/)
- [Jak ustawić kalendarz projektu w Java przy użyciu Aspose.Tasks](/tasks/java/calendars/properties/)
- [Tworzenie niestandardowych wyjątków kalendarza przy użyciu Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
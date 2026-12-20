---
date: 2026-12-20
description: Dowiedz się, jak dodać domyślny kalendarz aspose.tasks w Javie. Ten przewodnik
  krok po kroku pokazuje, jak utworzyć standardowy kalendarz MS Project, ustawić go
  jako domyślny i szybko zapisać plik projektu.
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: Dodaj domyślny kalendarz z Aspose.Tasks
og_description: Dowiedz się, jak dodać domyślny kalendarz aspose.tasks w Javie. Stwórz
  standardowy kalendarz MS Project, ustaw go jako domyślny i zapisz plik w ciągu kilku
  minut.
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: Jak dodać domyślny kalendarz aspose.tasks w Javie
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to add default calendar aspose.tasks in Java. This step‑by‑step
    guide shows you how to create a standard MS Project calendar, set it as the default,
    and save the project file quickly.
  headline: How to add default calendar aspose.tasks in Java
  type: TechArticle
- description: Learn how to add default calendar aspose.tasks in Java. This step‑by‑step
    guide shows you how to create a standard MS Project calendar, set it as the default,
    and save the project file quickly.
  name: How to add default calendar aspose.tasks in Java
  steps:
  - name: set up the data directory
    text: Define where the generated project file will be saved. Replace `"Your Data
      Directory"` with the absolute path on your machine (e.g., `C:/Projects/Output/`).
  - name: create a project instance
    text: '`Project` is Aspose.Tasks'' top‑level object that represents a single Microsoft
      Project file in memory. Instantiating it gives you a container for calendars,
      tasks, resources, and other project data.'
  - name: define and make the calendar standard
    text: '`Calendar` is the class that models a working‑time schedule. Adding a new
      calendar named **“My Cal”** and calling `makeStandardCalendar` promotes it to
      the default calendar for the entire project. > **Pro tip:** The `makeStandardCalendar`
      method automatically marks the supplied calendar as the defau'
  - name: save the project
    text: SaveFileFormat is an enumeration that specifies the file format to use when
      saving a project. Persist the project (including the new calendar) to an XML
      file. You can change the file name or format (`SaveFileFormat.Pp`) if you prefer
      a different Project version.
  - name: display completion message
    text: Give yourself a visual cue that the process finished without errors.
  type: HowTo
- questions:
  - answer: Yes, Aspose.Tasks supports a wide range of Microsoft Project versions,
      from 2000 up to the latest releases.
    question: Is Aspose.Tasks compatible with all versions of Microsoft Project?
  - answer: Absolutely! You can modify working days, add exceptions, and define specific
      working times using the `WeekDay` and `WorkingTime` classes.
    question: Can I customize the calendar settings further?
  - answer: Certainly. The library is designed for high‑performance, scalable environments
      and offers comprehensive support for large Project files.
    question: Is Aspose.Tasks suitable for enterprise‑level applications?
  - answer: Yes, Aspose provides dedicated forums, ticket‑based support, and extensive
      documentation to help you resolve any issues quickly.
    question: Does Aspose.Tasks offer technical support for developers?
  - answer: Yes, you can explore a free trial version available on the [Aspose website](https://purchase.aspose.com/buy),
      allowing you to evaluate all features before committing.
    question: Can I try Aspose.Tasks before making a purchase?
  type: FAQPage
second_title: Aspose.Tasks Java API
tags:
- add default calendar
- aspose.tasks
- java project management
title: Jak dodać domyślny kalendarz aspose.tasks w Javie
url: /pl/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak dodać domyślny kalendarz aspose.tasks w Javie

## Wprowadzenie
W tym samouczku nauczysz się **jak dodać domyślny kalendarz aspose.tasks** do pliku Microsoft Project przy użyciu biblioteki Aspose.Tasks for Java. Przeprowadzimy Cię przez tworzenie standardowego kalendarza MS Project, promowanie go do domyślnego (standardowego) kalendarza oraz zapisanie pliku projektu. Po zakończeniu będziesz mógł osadzić tworzenie kalendarza w dowolnym rozwiązaniu do zarządzania projektami opartym na Javie.

## Szybkie odpowiedzi
- **Co oznacza „standardowy kalendarz”?** To domyślna definicja czasu pracy stosowana do zadań, które nie mają przypisanego własnego kalendarza.  
- **Która biblioteka jest wymagana?** Aspose.Tasks for Java – czyste API Java, które działa bez zainstalowanego Microsoft Project.  
- **Czy potrzebna jest licencja?** Darmowa wersja próbna działa w fazie rozwoju; licencja komercyjna jest wymagana w środowiskach produkcyjnych.  
- **Jaki format pliku jest generowany?** Plik Microsoft Project oparty na XML (`.xml`).  
- **Jak długo trwa implementacja?** Około 5‑10 minut dla podstawowej konfiguracji kalendarza.

## Jak dodać domyślny kalendarz aspose.tasks?
`Project` jest obiektem Aspose.Tasks reprezentującym plik Microsoft Project. `Calendar` modeluje harmonogram czasu pracy dla projektu. Załaduj nowy obiekt `Project`, utwórz `Calendar` o nazwie „My Cal”, wywołaj na nim `makeStandardCalendar()`, a następnie zapisz projekt. Ta sekwencja tworzy kalendarz, oznacza go jako domyślny dla projektu i zapisuje plik na dysku w kilku linijkach kodu Java.

## Co to jest standardowy kalendarz w Microsoft Project?
Standardowy kalendarz definiuje domyślne dni i godziny pracy dla projektu, zazwyczaj od poniedziałku do piątku, od 8 do 17. Gdy dodasz standardowy kalendarz, każde zadanie bez własnego kalendarza dziedziczy te godziny pracy, zapewniając spójne planowanie w całym projekcie.

## Dlaczego używać Aspose.Tasks do tworzenia kalendarza?
Aspose.Tasks for Java obsługuje **ponad 50 formatów wejściowych i wyjściowych** i może przetwarzać projekty zawierające do **10 000 zadań** bez ładowania całego pliku do pamięci. Ta czysta biblioteka Java umożliwia automatyzację tworzenia plików Project na serwerach, w pipeline'ach CI lub w dowolnej aplikacji Java, eliminując potrzebę posiadania licencjonowanego Microsoft Project.

## Wymagania wstępne
Zanim rozpoczniesz, upewnij się, że poniższe elementy są dostępne:

### Instalacja Java Development Kit (JDK)
Zainstaluj najnowszy JDK ze strony Oracle lub z dystrybucji OpenJDK.

### Biblioteka Aspose.Tasks for Java
Pobierz bibliotekę ze [strony pobierania](https://releases.aspose.com/tasks/java/). Dodaj plik JAR do classpathu swojego projektu.

## Importowanie pakietów
We need only one import for this tutorial:

```java
import com.aspose.tasks.*;
```

## Przewodnik krok po kroku

### Krok 1: ustaw katalog danych
Określ, gdzie zostanie zapisany wygenerowany plik projektu.

```java
String dataDir = "Your Data Directory";
```

Zastąp `"Your Data Directory"` absolutną ścieżką na swoim komputerze (np. `C:/Projects/Output/`).

### Krok 2: utwórz instancję projektu
`Project` jest obiektem najwyższego poziomu Aspose.Tasks, który reprezentuje pojedynczy plik Microsoft Project w pamięci. Utworzenie jego instancji daje Ci kontener na kalendarze, zadania, zasoby i inne dane projektu.

```java
Project project = new Project();
```

### Krok 3: zdefiniuj i ustaw kalendarz jako standardowy
`Calendar` jest klasą modelującą harmonogram czasu pracy. Dodanie nowego kalendarza o nazwie **„My Cal”** i wywołanie `makeStandardCalendar` promuje go do domyślnego kalendarza dla całego projektu.

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **Wskazówka:** Metoda `makeStandardCalendar` automatycznie oznacza podany kalendarz jako domyślny dla projektu, co jest dokładnie tym, czego potrzebujesz, gdy chcesz **dodać domyślny kalendarz**.

### Krok 4: zapisz projekt
`SaveFileFormat` jest wyliczeniem określającym format pliku używany przy zapisywaniu projektu. Zapisz projekt (wraz z nowym kalendarzem) do pliku XML.

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

Możesz zmienić nazwę pliku lub format (`SaveFileFormat.Pp`), jeśli wolisz inną wersję Project.

### Krok 5: wyświetl komunikat o zakończeniu
Daj sobie wizualny sygnał, że proces zakończył się bez błędów.

```java
System.out.println("Process completed Successfully");
```

## Typowe problemy i rozwiązania
| Problem | Przyczyna | Rozwiązanie |
|-------|-------|-----|
| **Plik nie znaleziony** | `dataDir` wskazuje na nieistniejący folder | Utwórz folder lub użyj ścieżki bezwzględnej |
| **Wyjątek licencyjny** | Uruchamianie bez ważnej licencji Aspose.Tasks w środowisku produkcyjnym | Zastosuj plik licencji za pomocą `License license = new License(); license.setLicense("Aspose.Tasks.lic");` |
| **Pusty kalendarz** | Zapomniano dodać definicje czasu pracy | Użyj `cal1.getWeekDays().add(WeekDay.DayType.Monday)` itp., jeśli potrzebujesz własnych godzin |

## Najczęściej zadawane pytania

**P: Czy Aspose.Tasks jest kompatybilny ze wszystkimi wersjami Microsoft Project?**  
O: Tak, Aspose.Tasks obsługuje szeroki zakres wersji Microsoft Project, od 2000 do najnowszych wydań.

**P: Czy mogę dalej dostosować ustawienia kalendarza?**  
O: Oczywiście! Możesz modyfikować dni robocze, dodawać wyjątki i definiować konkretne godziny pracy przy użyciu klas `WeekDay` i `WorkingTime`.

**P: Czy Aspose.Tasks nadaje się do aplikacji na poziomie przedsiębiorstwa?**  
O: Zdecydowanie. Biblioteka została zaprojektowana pod kątem wysokiej wydajności, skalowalnych środowisk i oferuje kompleksowe wsparcie dla dużych plików Project.

**P: Czy Aspose.Tasks oferuje wsparcie techniczne dla programistów?**  
O: Tak, Aspose zapewnia dedykowane fora, wsparcie oparte na zgłoszeniach oraz obszerną dokumentację, aby pomóc szybko rozwiązać wszelkie problemy.

**P: Czy mogę wypróbować Aspose.Tasks przed zakupem?**  
O: Tak, możesz wypróbować darmową wersję próbną dostępną na [stronie Aspose](https://purchase.aspose.com/buy), co pozwala ocenić wszystkie funkcje przed podjęciem decyzji.

**Ostatnia aktualizacja:** 2026-12-20  
**Testowano z:** Aspose.Tasks for Java 24.12  
**Autor:** Aspose

## Powiązane samouczki

- [Dodaj kalendarz do projektu przy użyciu Aspose.Tasks for Java](/tasks/java/calendars/create/)
- [Jak ustawić kalendarz projektu w Javie z Aspose.Tasks](/tasks/java/calendars/properties/)
- [Utwórz własne wyjątki kalendarza przy użyciu Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
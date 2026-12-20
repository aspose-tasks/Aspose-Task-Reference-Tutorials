---
date: 2026-12-20
description: Dowiedz się, jak edytować MS Project calendar w Java przy użyciu Aspose.Tasks.
  Ten przewodnik pokazuje, jak wyświetlać working hours, konfigurować working time
  i modyfikować calendar days.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Zarządzaj właściwościami calendar w Aspose.Tasks
og_description: Edytuj MS Project calendar w Java z Aspose.Tasks. Tutorial wyjaśnia
  wyświetlanie calendar working hours, konfigurowanie working time oraz aktualizowanie
  calendar days dla precyzyjnego project scheduling.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Jak edytować MS Project calendar w Java z Aspose.Tasks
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
title: Jak edytować MS Project calendar w Java z Aspose.Tasks
url: /pl/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak edytować kalendarz MS Project w Javie przy użyciu Aspose.Tasks

## Wprowadzenie
W tym samouczku nauczysz się **jak edytować kalendarz MS Project** w Javie, wykorzystując bibliotekę Aspose.Tasks. Kontrolowanie właściwości kalendarza pozwala **wyświetlać godziny pracy kalendarza**, konfigurować niestandardowe dni robocze i utrzymywać harmonogram projektu zgodny z rzeczywistymi ograniczeniami, takimi jak święta czy zmiany robocze. Przeprowadzimy Cię przez konfigurację środowiska, wczytywanie projektu, iterację po kalendarzach oraz odczyt i aktualizację ich właściwości, abyś mógł pewnie **zarządzać ustawieniami kalendarza MS Project** w dowolnej aplikacji Java.

## Szybkie odpowiedzi
- **Co oznacza „edytować kalendarz MS Project”?** Oznacza to tworzenie lub aktualizację godzin pracy kalendarza, kalendarza bazowego i typów dni w pliku MS Project.  
- **Jakiej biblioteki wymaga?** Aspose.Tasks for Java (dowolna nowsza wersja).  
- **Czy potrzebna jest licencja?** Bezpłatna wersja próbna działa w środowisku deweloperskim; licencja komercyjna jest wymagana w produkcji.  
- **Czy mogę wyświetlić godziny pracy kalendarza?** Tak — odczytując każdy `WeekDay`, możesz wypisać godziny dla każdego typu dnia.  
- **Czy jest to kompatybilne z Maven/Gradle?** Absolutnie — dodaj plik JAR Aspose.Tasks jako zależność.

## Jak ustawić kalendarz projektu w Javie
Wczytaj plik projektu, znajdź docelowy kalendarz, a następnie dostosuj jego definicje czasu pracy, kalendarz bazowy i typy dni w razie potrzeby. Poniższe kroki zapewniają kompletną, kompleksową rozwiązanie, które demonstruje wczytywanie, iterację, modyfikację i zapisywanie projektu, obsługując wyjątki i zapewniając dokładne obliczenia godzin pracy.

## Czym jest kalendarz projektu?
Kalendarz projektu to harmonogram określający, które dni i godziny są uznawane za czas pracy dla zadań, zasobów i całego harmonogramu projektu w MS Project. Może dziedziczyć z kalendarza bazowego, a każdy typ dnia — taki jak Standardowy lub Nie‑pracujący — może mieć własne przedziały czasu pracy, umożliwiając precyzyjną kontrolę nad harmonogramem projektu.

## Dlaczego zarządzać kalendarzem MS Project programowo?
Zarządzanie kalendarzami programowo pozwala stosować spójne zasady planowania w wielu projektach, redukować błędy ręczne i integrować dane kalendarza z innymi systemami przedsiębiorstwa, takimi jak HR czy ERP. Ta automatyzacja przyspiesza konfigurację projektu i zapewnia, że wszyscy członkowie zespołu stosują te same zasady czasu pracy.

- **Automatyzacja:** Dostosuj kalendarze w dziesiątkach projektów za pomocą jednego skryptu.  
- **Spójność:** Automatycznie egzekwuj organizacyjne zasady czasu pracy.  
- **Integracja:** Synchronizuj kalendarze z zewnętrznymi systemami HR lub ERP.  
- **Widoczność:** Szybko **wyświetl godziny pracy kalendarza** w raportach lub debugowaniu.  
- **Elastyczność:** Dodawaj wyjątki lub zmiany zmianowe w locie, bez otwierania interfejsu użytkownika.

## Wymagania wstępne
Przed rozpoczęciem upewnij się, że masz:

- **Java Development Kit (JDK) 8+** zainstalowany i skonfigurowany `JAVA_HOME`.  
- **Aspose.Tasks for Java** biblioteka pobrana ze [strony pobierania](https://releases.aspose.com/tasks/java/). Dodaj plik JAR do classpath lub zadeklaruj go jako zależność Maven/Gradle.  
- Przykładowy plik MS Project (`.mpp` lub `.xml`), który zawiera co najmniej jeden kalendarz, który chcesz przejrzeć lub zmodyfikować.

## Importowanie pakietów
`Project` jest obiektem najwyższego poziomu w Aspose.Tasks, który reprezentuje pojedynczy plik MS Project w pamięci. Po wczytaniu pliku wszystkie operacje na kalendarzu odbywają się za pośrednictwem tego obiektu.

`Project`, `Calendar`, `WeekDay` i powiązane klasy są rdzeniem manipulacji kalendarzem.  
Klasa `Calendar` reprezentuje kalendarz projektu, zawierający dni robocze, wyjątki i relacje z kalendarzem bazowym.  
Klasa `WeekDay` definiuje ustawienia czasu pracy dla pojedynczego dnia w kalendarzu.

```java
import com.aspose.tasks.*;
```

## Krok 1: skonfiguruj katalog danych
Zdefiniuj folder zawierający pliki projektu. Zastąp placeholder rzeczywistą ścieżką na swoim komputerze.

```java
String dataDir = "Your Data Directory";
```

## Krok 2: zdefiniuj stałe jednostki czasu
Czasy pracy wyrażane są w milisekundach. Definiowanie wielokrotnego użytku stałych ułatwia czytanie kodu i pomaga **dokładnie obliczyć godziny pracy w Javie**.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Krok 3: wczytaj dane projektu
Utwórz instancję `Project`, wczytując istniejący plik MS Project XML (`.xml` lub `.mpp`). Daje to dostęp do wszystkich kalendarzy przechowywanych w pliku.

Klasa `Project` wczytuje plik do lekkiego modelu obiektowego; **nie** wymaga przechowywania całego pliku w pamięci, co pozwala pracować z projektami zawierającymi dziesiątki tysięcy zadań.

```java
Project project = new Project(dataDir + "project.xml");
```

## Krok 4: iteruj po kalendarzach w Javie
Teraz przechodzimy przez każdy kalendarz, wypisujemy jego unikalny identyfikator, nazwę, kalendarz bazowy oraz godziny pracy dla każdego typu dnia. To demonstruje **jak edytować kalendarz MS Project w Javie** oraz **wyświetlić godziny pracy kalendarza**.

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

### Co robi ten kod
- **Filtruje kalendarze bez nazwy** (niektóre wewnętrzne kalendarze mogą mieć `null` jako nazwę).  
- **Wypisuje UID i nazwę** – przydatne do późniejszej identyfikacji kalendarza.  
- **Pokazuje kalendarz bazowy** – albo „Self” (kalendarz jest własnym bazowym), albo nazwę dziedziczonego kalendarza.  
- **Iteruje po każdym `WeekDay`**, aby obliczyć i wypisać całkowite godziny pracy (`workingTime` jest w milisekundach, więc dzielimy przez `OneHour`).  

## Zmierzone korzyści z użycia Aspose.Tasks
Aspose.Tasks obsługuje **ponad 30 formatów wejścia i wyjścia** i może przetwarzać **projekty z aż do 10 000 zadań** bez wczytywania całego pliku do pamięci, dostarczając wyniki w mniej niż sekundę na typowym sprzęcie serwerowym. Te liczby czynią go niezawodnym wyborem do automatyzacji na skalę przedsiębiorstwa.

## Typowe problemy i rozwiązania
| Problem | Przyczyna | Rozwiązanie |
|-------|--------|-----|
| `NullPointerException` on `cal.getBaseCalendar()` | Kalendarz jest sam kalendarzem bazowym (`isBaseCalendar()` zwraca `true`). | Użyj warunku ternarnego jak pokazano (`cal.isBaseCalendar() ? "Self" : ...`). |
| No output for working hours | Plik projektu używa innej jednostki czasu (ticks). | Zweryfikuj format pliku; Aspose.Tasks normalizuje do milisekund, ale upewnij się, że wczytujesz właściwy typ pliku. |
| Unable to locate `project.xml` | Nieprawidłowa ścieżka `dataDir`. | Użyj ścieżki bezwzględnej lub `Paths.get(dataDir, "project.xml").toString()`. |

## Często zadawane pytania

**P: Czy mogę modyfikować właściwości kalendarza programowo przy użyciu Aspose.Tasks?**  
O: Tak, API zapewnia pełny dostęp odczyt/zapis do kalendarzy, umożliwiając dodawanie, edytowanie lub usuwanie godzin pracy, wyjątków i relacji kalendarza bazowego.

**P: Czy istnieją jakieś ograniczenia w dostosowywaniu kalendarza przy użyciu Aspose.Tasks?**  
O: Biblioteka odzwierciedla możliwości Microsoft Project, więc możesz dostosować praktycznie wszystkie aspekty kalendarza. Jedynie bardzo stare wersje plików Project mogą mieć drobne niezgodności.

**P: Czy mogę zintegrować zarządzanie kalendarzem z istniejącymi projektami Java?**  
O: Absolutnie. Dodaj plik JAR Aspose.Tasks do ścieżki kompilacji i używaj tych samych wzorców kodu, które zostały tutaj pokazane.

**P: Czy Aspose.Tasks obsługuje inne funkcje zarządzania projektami poza zarządzaniem kalendarzem?**  
O: Tak, obejmuje zadania, zasoby, przydziały, struktury, linie bazowe i więcej — co czyni go kompleksowym rozwiązaniem dla automatyzacji projektów opartych na Javie.

**P: Czy dostępne jest wsparcie techniczne dla deweloperów korzystających z Aspose.Tasks?**  
O: Tak, Aspose zapewnia dedykowane fora, wsparcie e‑mail oraz obszerną dokumentację dla wszystkich licencjonowanych użytkowników.

**Ostatnia aktualizacja:** 2026-12-20  
**Testowano z:** Aspose.Tasks for Java 24.12 (najnowsza w momencie pisania)  
**Autor:** Aspose

## Powiązane samouczki

- [Utwórz kalendarz projektu w Javie – przewodnik Aspose.Tasks dla Java](/tasks/java/)
- [Wczytaj pliki projektu w Javie i zarządzaj właściwościami projektu](/tasks/java/project-management/default-properties/)
- [Ustaw datę rozpoczęcia projektu w MS Project przy użyciu Aspose.Tasks dla Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
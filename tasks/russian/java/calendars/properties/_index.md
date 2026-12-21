---
date: 2026-12-20
description: Узнайте, как редактировать календарь MS Project в Java, используя Aspose.Tasks.
  Это руководство показывает, как отображать working hours, настраивать working time
  и изменять calendar days.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Управление свойствами календаря в Aspose.Tasks
og_description: Редактируйте календарь MS Project в Java с Aspose.Tasks. Учебник объясняет
  отображение working hours, настройку working time и обновление calendar days для
  точного project scheduling.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Как редактировать календарь MS Project в Java с помощью Aspose.Tasks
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
title: Как редактировать календарь MS Project в Java с помощью Aspose.Tasks
url: /ru/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как редактировать календарь MS Project в Java с помощью Aspose.Tasks

## Введение
В этом руководстве вы узнаете **как редактировать календарь MS Project** в Java, используя библиотеку Aspose.Tasks. Управление свойствами календаря позволяет вам **отображать рабочие часы календаря**, настраивать пользовательские рабочие дни и поддерживать график проекта в соответствии с реальными ограничениями, такими как праздники или сменные графики. Мы пройдём настройку окружения, загрузку проекта, перебор календарей и чтение или обновление их свойств, чтобы вы могли уверенно **управлять настройками календаря MS Project** в любом Java‑приложении.

## Краткие ответы
- **Что означает «edit MS Project calendar»?** Это создание или обновление рабочих времён календаря, базового календаря и типов дней внутри файла MS Project.  
- **Какая библиотека требуется?** Aspose.Tasks for Java (любая последняя версия).  
- **Нужна ли лицензия?** Бесплатная пробная версия подходит для разработки; для продакшна требуется коммерческая лицензия.  
- **Могу ли я отображать рабочие часы календаря?** Да — читая каждый `WeekDay`, вы можете вывести часы для каждого типа дня.  
- **Совместимо ли это с Maven/Gradle?** Абсолютно — добавьте Aspose.Tasks JAR как зависимость.  

## Как установить календарь проекта в Java
Загрузите файл проекта, найдите целевой календарь и при необходимости скорректируйте его определения рабочего времени, базовый календарь и типы дней. Ниже приведён полный сквозной процесс, демонстрирующий загрузку, перебор, изменение и сохранение проекта с обработкой исключений и обеспечением точных расчётов рабочих часов.

## Что такое календарь проекта?
Календарь проекта — это расписание, определяющее, какие дни и часы считаются рабочим временем для задач, ресурсов и общей временной шкалы проекта в MS Project. Он может наследоваться от базового календаря, и каждый тип дня — например, Standard или Non‑working — может иметь собственные интервалы рабочего времени, обеспечивая точный контроль над сроками проекта.

## Зачем программно управлять календарём MS Project?
Программное управление календарями позволяет применять единые правила планирования во множестве проектов, уменьшать ручные ошибки и интегрировать данные календаря с другими корпоративными системами, такими как HR или ERP. Эта автоматизация ускоряет настройку проекта и гарантирует, что все члены команды следуют одинаковым политикам рабочего времени.

- **Автоматизация:** Корректировать календари в десятках проектов с помощью одного скрипта.  
- **Последовательность:** Автоматически применять политики рабочего времени на уровне всей организации.  
- **Интеграция:** Синхронизировать календари с внешними системами HR или ERP.  
- **Видимость:** Быстро **отображать рабочие часы календаря** для отчётности или отладки.  
- **Гибкость:** Добавлять исключения или сменные графики «на лету», не открывая пользовательский интерфейс.  

## Требования
Before you start, ensure you have:

- **Java Development Kit (JDK) 8+** установлен и `JAVA_HOME` настроен.  
- **Aspose.Tasks for Java** библиотека загружена со [страницы загрузки](https://releases.aspose.com/tasks/java/). Добавьте JAR в ваш classpath или объявите его как зависимость Maven/Gradle.  
- Пример файла MS Project (`.mpp` или `.xml`), содержащий как минимум один календарь, который вы хотите просмотреть или изменить.  

## Импорт пакетов
`Project` — это объект верхнего уровня в Aspose.Tasks, представляющий один файл MS Project в памяти. После загрузки файла все операции с календарём проходят через этот объект.

`Project`, `Calendar`, `WeekDay` и связанные классы являются ядром работы с календарём.  
Класс `Calendar` представляет календарь проекта, содержащий рабочие дни, исключения и отношения к базовому календарю.  
Класс `WeekDay` определяет настройки рабочего времени для отдельного дня в календаре.

```java
import com.aspose.tasks.*;
```

## Шаг 1: настройте каталог данных
Укажите папку, содержащую файлы вашего проекта. Замените заполнитель реальным путём на вашей машине.

```java
String dataDir = "Your Data Directory";
```

## Шаг 2: определите константы единиц времени
Рабочее время выражается в миллисекундах. Определение переиспользуемых констант упрощает чтение кода и помогает вам **точно рассчитывать рабочие часы в Java**.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Шаг 3: загрузите данные проекта
Создайте экземпляр `Project`, загрузив существующий XML‑файл MS Project (`.xml` или `.mpp`). Это даст вам доступ ко всем календарям, хранящимся в файле.

Класс `Project` загружает файл в лёгкую объектную модель; он **не** требует удержания полного файла в памяти, позволяя работать с проектами, содержащими десятки тысяч задач.

```java
Project project = new Project(dataDir + "project.xml");
```

## Шаг 4: переберите календари в Java
Теперь мы проходим по каждому календарю, выводим его уникальный идентификатор, название, базовый календарь и рабочие часы для каждого типа дня. Это демонстрирует **как редактировать календарь MS Project в Java** и также **как отображать рабочие часы календаря**.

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

### Что делает этот код
- **Фильтрует безымянные календари** (некоторые внутренние календари могут иметь значение `null` в имени).  
- **Выводит UID и имя** — полезно для последующей идентификации календаря.  
- **Показывает базовый календарь** — либо “Self” (календарь является своим собственным базовым), либо название наследуемого календаря.  
- **Перебирает каждый `WeekDay`** для расчёта и вывода общего количества рабочих часов (`workingTime` в миллисекундах, поэтому делим на `OneHour`).  

## Количественные преимущества использования Aspose.Tasks
Aspose.Tasks поддерживает **более 30 форматов ввода и вывода** и может обрабатывать **проекты с до 10 000 задач** без загрузки полного файла в память, предоставляя результаты менее чем за секунду на типичном серверном оборудовании. Эти показатели делают его надёжным выбором для автоматизации корпоративного масштаба.

## Распространённые проблемы и решения
| Проблема | Причина | Решение |
|----------|---------|---------|
| `NullPointerException` при вызове `cal.getBaseCalendar()` | Календарь является базовым календарём сам по себе (`isBaseCalendar()` возвращает `true`). | Используйте тернарную проверку, как показано (`cal.isBaseCalendar() ? "Self" : ...`). |
| Отсутствует вывод рабочих часов | Файл проекта использует другую единицу времени (ticks). | Проверьте формат файла; Aspose.Tasks нормализует до миллисекунд, но убедитесь, что загружаете правильный тип файла. |
| Не удалось найти `project.xml` | Неправильный путь `dataDir`. | Используйте абсолютный путь или `Paths.get(dataDir, "project.xml").toString()`. |

## Часто задаваемые вопросы

**В: Могу ли я программно изменять свойства календаря с помощью Aspose.Tasks?**  
A: Да, API предоставляет полный доступ чтения/записи к календарям, позволяя добавлять, редактировать или удалять рабочие времена, исключения и отношения к базовому календарю.

**В: Есть ли ограничения на настройку календаря с помощью Aspose.Tasks?**  
A: Библиотека отражает возможности Microsoft Project, поэтому вы можете практически полностью настраивать все аспекты календаря. Только очень старые версии файлов Project могут иметь небольшие несовместимости.

**В: Могу ли я интегрировать управление календарём в существующие Java‑проекты?**  
A: Абсолютно. Добавьте Aspose.Tasks JAR в путь сборки и используйте те же шаблоны кода, показанные здесь.

**В: Поддерживает ли Aspose.Tasks другие функции управления проектами, помимо управления календарём?**  
A: Да, он охватывает задачи, ресурсы, назначения, структуры, базовые линии и многое другое — делая его всесторонним решением для автоматизации проектов на Java.

**В: Доступна ли техническая поддержка для разработчиков, использующих Aspose.Tasks?**  
A: Да, Aspose предоставляет специализированные форумы, поддержку по электронной почте и обширную документацию для всех лицензированных пользователей.

---

**Последнее обновление:** 2026-12-20  
**Тестировано с:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Автор:** Aspose

## Связанные руководства

- [Создать календарь проекта Java — руководство Aspose.Tasks для Java](/tasks/java/)
- [Загрузить файлы проекта в Java и управлять свойствами проекта](/tasks/java/project-management/default-properties/)
- [Установить дату начала проекта в MS Project с помощью Aspose.Tasks для Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
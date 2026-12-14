---
date: 2026-12-14
description: Узнайте, как установить calendar в MS Project, задать daily working hours
  и добавить weekend working days с помощью Aspose.Tasks for Java. Сохраните проект
  как XML всего за несколько строк кода.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: Как установить calendar в MS Project и определить weekdays
og_description: Узнайте, как установить calendar в MS Project, определить weekdays
  и добавить weekend working days с помощью Aspose.Tasks for Java. Следуйте пошаговому
  руководству и сохраните как XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: Как установить calendar в MS Project – руководство по Java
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
title: Как установить calendar в MS Project и определить weekdays
url: /ru/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как установить календарь в MS Project и определить рабочие дни

В этом руководстве вы узнаете **как установить календарь** в файле MS Project программно, определить рабочие дни недели и настроить пользовательские рабочие дни с использованием библиотеки Aspose.Tasks для Java. Независимо от того, создаёте ли вы движок планирования, интегрируетесь с ERP‑системами или вам нужно сгенерировать план проекта без открытия Microsoft Project, ниже приведённые шаги покажут, как создать календарь, задать ежедневные рабочие часы и добавить рабочие дни в выходные всего в несколько строк кода.

## Быстрые ответы
- **Какая библиотека требуется?** Aspose.Tasks for Java.  
- **Можно ли добавить рабочие дни в выходные?** Да — просто пометьте субботу и воскресенье как рабочие дни.  
- **Как сохранить проект?** Вызовите `prj.save(..., SaveFileFormat.Xml)`.  
- **Нужна ли лицензия?** Бесплатная пробная версия подходит для оценки; для использования в продакшене требуется лицензия.  
- **Какая версия Java поддерживается?** Java 8 или выше.

## Что такое установка календаря в MS Project?
Установка календаря в MS Project определяет, какие дни считаются рабочими, сколько часов в каждом дне, а также любые особые исключения, такие как праздники. Эта информация управляет планированием задач, распределением ресурсов и общими сроками проекта, гарантируя, что расчёты учитывают реальные рабочие схемы организации.

## Почему стоит использовать Aspose.Tasks для работы с календарём?
Aspose.Tasks предоставляет программный контроль над календарями без запуска пользовательского интерфейса Microsoft Project. Он работает на любой операционной системе, поддерживающей Java, поддерживает **более 50 форматов ввода и вывода**, и может обрабатывать **многосотстраничные проекты без загрузки всего файла в память**, что делает его идеальным для серверной автоматизации.

## Предварительные требования
- **Java Development Kit (JDK) 8+** – загрузите с [сайта Oracle](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – получите последнюю JAR с [страницы загрузки Aspose.Tasks](https://releases.aspose.com/tasks/java/).  
- IDE или система сборки (Maven/Gradle) для добавления JAR‑файла Aspose.Tasks в ваш classpath.

## Импорт пакетов
`Project`, `Calendar`, `WeekDay` и связанные классы находятся в пространстве имён `com.aspose.tasks`. Импортируйте их перед началом кодирования. Класс `Project` представляет файл MS Project, `Calendar` определяет правила рабочего времени, а `WeekDay` задаёт ежедневные рабочие периоды.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Пошаговое руководство

### Шаг 1: создать экземпляр проекта
Класс `Project` — объект верхнего уровня, который хранит все данные проекта, включая календари и задачи.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### Шаг 2: определить новый календарь
Объект `Calendar` хранит рабочее время, исключения и праздники проекта.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### Шаг 3: добавить стандартные рабочие дни (понедельник‑четверг)
`WeekDay` определяет рабочие часы для конкретного дня недели.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### Шаг 4: добавить рабочие дни в выходные
Если ваш проект работает в выходные, добавьте субботу и воскресенье как обычные рабочие дни. Это демонстрирует **добавление рабочих дней в выходные**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### Шаг 5: задать пользовательский короткий рабочий день (пятница)
Настройте пятницу с утренней сменой (9 – 12) и послеобеденной сменой (13 – 16), чтобы продемонстрировать **установку ежедневных рабочих часов** и пользовательский короткий рабочий день.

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

### Шаг 6: сохранить проект в формате XML
Перечисление `SaveFileFormat` указывает формат файла, используемый при сохранении проекта.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Распространённые проблемы и решения

| Проблема | Решение |
|----------|---------|
| **Рабочее время не применено** | Убедитесь, что `setDayWorking(true)` вызывается для каждого пользовательского `WeekDay`. |
| **Файл не найден при сохранении** | Проверьте, что `dataDir` указывает на существующую папку и приложение имеет права записи. |
| **Календарь не отражён в задачах** | Назначьте только что созданный календарь ресурсам или задачам, используя `task.setCalendar(cal)`. |

## Часто задаваемые вопросы

**В: Можно ли определить пользовательские нерабочие дни с помощью Aspose.Tasks для Java?**  
О: Да. Установите свойство `DayWorking` в `false` для любого `WeekDay`, который вы хотите считать нерабочим.

**В: Как можно добавить праздники или общекорпоративные исключения?**  
О: Создайте объекты `CalendarException`, укажите даты исключений и добавьте их в `cal.getExceptions()`.

**В: Совместима ли библиотека со старыми версиями MS Project?**  
О: Абсолютно. Aspose.Tasks поддерживает форматы MPP, MPT и XML для множества версий Project.

**В: Можно ли изменить существующий календарь в импортированном проекте?**  
О: Загрузите проект с помощью `new Project("existing.mpp")`, получите нужный календарь, внесите изменения и сохраните.

**В: Обрабатывает ли Aspose.Tasks также повторяющиеся задачи?**  
О: Да, вы можете создавать и редактировать повторяющиеся задачи с помощью класса `RecurringTask`.

## Заключение
Теперь вы знаете **как установить календарь** в MS Project, определять рабочие дни недели, добавлять рабочие дни в выходные и настраивать короткий график для пятницы — всё с помощью Aspose.Tasks для Java. Сохраните результат в формате XML и интегрируйте логику календаря в любое Java‑основанное решение для управления проектами.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.11  
**Author:** Aspose

## Связанные руководства

- [Добавить календарь в проект с Aspose.Tasks для Java](/tasks/java/calendars/create/)
- [Определить рабочие дни и часы с Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [Добавить праздники в календарь и сохранить как MPP с Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
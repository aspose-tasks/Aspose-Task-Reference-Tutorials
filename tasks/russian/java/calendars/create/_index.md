---
date: 2026-12-14
description: Узнайте, как программно добавить календарь в MS Project с помощью Aspose.Tasks
  for Java, настроить расписания и экспортировать проект в формате XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Добавить календарь в проект с использованием Aspose.Tasks
og_description: Узнайте, как программно добавить календарь в MS Project с помощью
  Aspose.Tasks for Java, настроить расписания и экспортировать проект в формате XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Как добавить календарь в MS Project с помощью Aspose.Tasks for Java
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
title: Как добавить календарь в MS Project с помощью Aspose.Tasks for Java
url: /ru/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как добавить календарь в MS Project с помощью Aspose.Tasks для Java

## Введение
В современных рабочих процессах управления проектами **как добавить календарь** программно является частой задачей, позволяющей избавиться от часов ручного редактирования. Aspose.Tasks for Java предлагает чистый, типобезопасный API, который позволяет работать с файлами Microsoft Project без запуска настольного клиента. В этом руководстве вы узнаете, как добавить календарь, настроить его рабочие дни и сохранить проект в формате XML — всё с помощью нескольких простых операторов Java.

## Быстрые ответы
- **Что означает “add calendar” в MS Project?**  
  Это означает вставку нового определения рабочего времени (календаря) в файл Microsoft Project с помощью кода.  
- **Какая библиотека предоставляет эту возможность?**  
  Aspose.Tasks for Java поставляет класс `Calendar` и контейнер `Project` для управления календарями.  
- **Нужна ли лицензия для разработки?**  
  Временная оценочная лицензия подходит для тестирования; полная лицензия требуется для использования в продакшене.  
- **Можно ли экспортировать результат в XML?**  
  Да — используйте `SaveFileFormat.Xml` для создания XML‑представления проекта.  
- **Каковы базовые предпосылки?**  
  Java JDK 8+ и JAR‑файл Aspose.Tasks for Java в вашем classpath.

## Что такое создание календаря в MS Project?
Создание календаря MS Project означает программное добавление нового определения календаря в файл проекта, указание рабочих дней, исключений и ежедневных рабочих часов, а затем назначение этого календаря задачам, ресурсам или всему проекту, чтобы расчёты расписания учитывали определённое рабочее время.

## Почему стоит использовать Aspose.Tasks for Java для добавления календаря в проект?
Aspose.Tasks for Java позволяет добавить календарь без установки Microsoft Project, поддерживает все версии Project с 2007‑2021 (более 5 выпусков) и может экспортировать в **12** различных форматов — включая XML, MPP и P6 — делая массовую автоматизацию календарей возможной на любом сервере. Он также предоставляет богатый набор API для работы с ресурсами, задачами и пользовательскими полями, позволяя разработчикам создавать сквозные решения управления проектами без ручного вмешательства.

## Предпосылки
- **Java Development Kit (JDK) 8 или новее** установлен и настроен.  
- **Aspose.Tasks for Java** библиотека — скачайте с [официального сайта](https://releases.aspose.com/tasks/java/) и добавьте JAR в classpath вашего проекта.  
- IDE или система сборки (Maven/Gradle) по вашему выбору.

## Пошаговое руководство

### Шаг 1: импортировать необходимый пакет Aspose.Tasks
`import com.aspose.tasks.*;` импортирует классы Aspose.Tasks в область видимости, чтобы вы могли работать с проектами и календарями.

```java
import com.aspose.tasks.*;
```

### Шаг 2: установить путь к каталогу данных
Определите, куда будет записан сгенерированный файл проекта. Замените заполнитель абсолютным или относительным путём на вашей машине.

```java
String dataDir = "Your Data Directory";
```

### Шаг 3: создать новый экземпляр Project
Класс `Project` — это основной объект, представляющий файл Microsoft Project в памяти.

```java
Project prj = new Project();
```

### Шаг 4: определить календаря, которые вы хотите добавить
Класс `Calendar` определяет расписание с рабочими днями, исключениями и рабочими часами для проекта.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Подсказка:** После добавления календаря вы можете настроить его рабочие дни с помощью `cal1.getWeekDays().add(...)` и установить ежедневные рабочие часы, используя `cal1.getBaseCalendar().setWorkingTime(...)`.

### Шаг 5: сохранить проект (сохранить проект в XML)
`SaveFileFormat.Xml` указывает Aspose.Tasks записать проект в формате XML.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Шаг 6: вывести сообщение о завершении
Сообщите пользователю, что операция завершилась успешно.

```java
System.out.println("Process completed Successfully");
```

Следуя этим шести кратким шагам, вы успешно **добавили календарь в проект** и сохранили результат в виде XML‑файла.

## Распространённые проблемы и решения

| Проблема | Причина | Решение |
|----------|---------|----------|
| **`NullPointerException` on `prj.getCalendars()`** | Объект проекта инициализирован неправильно. | Убедитесь, что перед доступом к календарям вызван `new Project()`. |
| **File not found when saving** | `dataDir` указывает на несуществующую папку. | Сначала создайте каталог или используйте абсолютный путь. |
| **Calendar name appears as “no info”** | В примере использовались заполнители имён. | Замените их осмысленными названиями, отражающими расписание (например, “US Holiday Calendar”). |
| **Saved XML cannot be opened in MS Project** | Используется устаревшая версия Aspose.Tasks. | Обновите до последней версии Aspose.Tasks for Java. |

## Часто задаваемые вопросы

**Q: Может ли Aspose.Tasks работать со сложными календарями, содержащими несколько исключений?**  
A: Да — после добавления календаря вы можете определить исключения, рабочие часы и нерабочие дни, используя класс `WeekDay` (представляет один день недели с его рабочим временем) и класс `Exception` (представляет календарное исключение, специфичное для даты).

**Q: Можно ли назначить новый календарь конкретным задачам?**  
A: Абсолютно. Получите задачу через `prj.getRootTask().getChildren().add("Task Name")` и установите `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` — ключ свойства задачи, который назначает календарь задаче.

**Q: Поддерживает ли библиотека сохранение в другие форматы, например MPP?**  
A: Да. При необходимости замените `SaveFileFormat.Xml` на `SaveFileFormat.Mpp` или `SaveFileFormat.P6`; Aspose.Tasks поддерживает **12** форматов вывода.

**Q: Нужна ли лицензия для сборок разработки?**  
A: Временная оценочная лицензия достаточна для тестирования; полная лицензия требуется для продакшн‑развертываний.

**Q: Где можно получить помощь, если возникнут проблемы?**  
A: Сообщество форума Aspose.Tasks — отличный ресурс: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

---

**Последнее обновление:** 2026-12-14  
**Тестировано с:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Автор:** Aspose  

## Похожие руководства

- [Как определить будние дни в календарях MS Project – Aspose.Tasks Java](/tasks/java/calendars/)
- [Как установить календарь проекта в Java с Aspose.Tasks](/tasks/java/calendars/properties/)
- [Создать пользовательские исключения календаря с Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
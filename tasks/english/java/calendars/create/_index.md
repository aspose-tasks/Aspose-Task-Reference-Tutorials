---
date: 2026-12-14
description: Learn how to add calendar to MS Project programmatically with Aspose.Tasks
  for Java, customize schedules, and export the project as XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Add Calendar to Project using Aspose.Tasks
og_description: Learn how to add calendar to MS Project programmatically with Aspose.Tasks
  for Java, customize schedules, and export the project as XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: How to add calendar to MS Project with Aspose.Tasks for Java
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
title: How to add calendar to MS Project with Aspose.Tasks for Java
url: /java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to add calendar to MS Project with Aspose.Tasks for Java

## Introduction
In modern project‑management workflows, **how to add calendar** programmatically is a frequent requirement that can eliminate hours of manual editing. Aspose.Tasks for Java offers a clean, type‑safe API that lets you manipulate Microsoft Project files without ever launching the desktop client. In this tutorial you’ll learn how to add a calendar, customize its working days, and save the project as XML—all with a few straightforward Java statements.

## Quick Answers
- **What does “add calendar” mean in MS Project?**  
  It means inserting a new working‑time definition (calendar) into a Microsoft Project file via code.  
- **Which library provides this capability?**  
  Aspose.Tasks for Java supplies the `Calendar` class and `Project` container to manage calendars.  
- **Do I need a license for development?**  
  A temporary evaluation license works for testing; a full license is required for production use.  
- **Can I export the result as XML?**  
  Yes—use `SaveFileFormat.Xml` to generate an XML representation of the project.  
- **What are the basic prerequisites?**  
  Java JDK 8+ and the Aspose.Tasks for Java JAR on your classpath.

## What is create MS Project calendar?
Creating an MS Project calendar means programmatically adding a new calendar definition to a Project file, specifying working days, exceptions, and daily work hours, then assigning that calendar to tasks, resources, or the entire project so schedule calculations respect the defined working time.

## Why use Aspose.Tasks for Java to add calendar to project?
Aspose.Tasks for Java lets you add a calendar without installing Microsoft Project, supports all Project versions from 2007‑2021 (over 5 releases), and can export to **12** different formats—including XML, MPP, and P6—making bulk calendar automation feasible on any server. It also provides a rich set of APIs for handling resources, tasks, and custom fields, enabling developers to build end‑to‑end project‑management solutions without manual intervention.

## Prerequisites
- **Java Development Kit (JDK) 8 or newer** installed and configured.  
- **Aspose.Tasks for Java** library – download from the [official website](https://releases.aspose.com/tasks/java/) and add the JAR to your project’s classpath.  
- An IDE or build tool (Maven/Gradle) of your choice.

## Step‑by‑step guide

### Step 1: import the required Aspose.Tasks package
`import com.aspose.tasks.*;` brings the Aspose.Tasks classes into scope so you can work with projects and calendars.

```java
import com.aspose.tasks.*;
```

### Step 2: set the data directory path
Define where the generated project file will be written. Replace the placeholder with an absolute or relative path on your machine.

```java
String dataDir = "Your Data Directory";
```

### Step 3: create a new Project instance
The `Project` class is the core object that represents a Microsoft Project file in memory.

```java
Project prj = new Project();
```

### Step 4: define the calendars you want to add
The `Calendar` class defines a schedule with working days, exceptions, and working times for a project.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Pro tip:** After adding a calendar, you can customize its working days with `cal1.getWeekDays().add(...)` and set daily work hours using `cal1.getBaseCalendar().setWorkingTime(...)`.

### Step 5: save the project (save project as XML)
`SaveFileFormat.Xml` tells Aspose.Tasks to write the project in XML format.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Step 6: display a completion message
Let the user know the operation finished successfully.

```java
System.out.println("Process completed Successfully");
```

By following these six concise steps, you have successfully **added a calendar to a project** and saved the result as an XML file.

## Common issues and solutions
| Issue | Reason | Fix |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | Project object not initialized correctly. | Ensure `new Project()` is called before accessing calendars. |
| **File not found when saving** | `dataDir` points to a non‑existent folder. | Create the directory first or use an absolute path. |
| **Calendar name appears as “no info”** | Placeholder names were used in the sample. | Replace with meaningful names that reflect the schedule (e.g., “US Holiday Calendar”). |
| **Saved XML cannot be opened in MS Project** | Using an outdated Aspose.Tasks version. | Update to the latest Aspose.Tasks for Java release. |

## Frequently asked questions

**Q: Can Aspose.Tasks handle complex calendars with multiple exceptions?**  
A: Yes – after adding a calendar you can define exceptions, working hours, and non‑working days using the `WeekDay` class (represents a single day of the week with its working time) and the `Exception` class (represents a date‑specific calendar exception).

**Q: Is it possible to assign the new calendar to specific tasks?**  
A: Absolutely. Retrieve a task via `prj.getRootTask().getChildren().add("Task Name")` and set `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` is a task property key that assigns a calendar to a task.

**Q: Does the library support saving in other formats like MPP?**  
A: Yes. Replace `SaveFileFormat.Xml` with `SaveFileFormat.Mpp` or `SaveFileFormat.P6` as needed; Aspose.Tasks supports **12** output formats.

**Q: Do I need a license for development builds?**  
A: A temporary evaluation license is sufficient for testing; a full license is required for production deployments.

**Q: Where can I get help if I run into issues?**  
A: The Aspose.Tasks community forum is an excellent resource: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Author:** Aspose  



## Related Tutorials

- [How to Define Weekdays in MS Project Calendars – Aspose.Tasks Java](/tasks/java/calendars/)
- [How to Set Project Calendar Java with Aspose.Tasks](/tasks/java/calendars/properties/)
- [Create Custom Calendar Exceptions with Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
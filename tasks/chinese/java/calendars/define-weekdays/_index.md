---
date: 2026-12-14
description: 了解如何在 MS Project 中设置日历、设置每日工作时间，并使用 Aspose.Tasks for Java 添加周末工作日。只需几行代码即可将项目保存为
  XML。
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: 如何在 MS Project 中设置日历并定义工作日
og_description: 了解如何在 MS Project 中设置日历、定义工作日，并使用 Aspose.Tasks for Java 添加周末工作日。按照分步指南操作并保存为
  XML。
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: 如何在 MS Project 中设置日历 – Java 指南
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
title: 如何在 MS Project 中设置日历并定义工作日
url: /zh/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 MS Project 中设置日历并定义工作日

在本教程中，您将学习**如何设置日历**，以编程方式在 MS Project 文件中定义工作日，并使用 Aspose.Tasks for Java 库配置自定义工作日。无论您是构建调度引擎、与 ERP 系统集成，还是需要在不打开 Microsoft Project 的情况下生成项目计划，下面的步骤都展示了如何创建日历、设置每日工作时间以及仅用几行代码添加周末工作日。

## 快速回答
- **需要哪个库？** Aspose.Tasks for Java。  
- **可以添加周末工作日吗？** 可以——只需将星期六和星期日标记为工作日。  
- **如何保存项目？** 调用 `prj.save(..., SaveFileFormat.Xml)`。  
- **需要许可证吗？** 免费试用可用于评估；生产环境需要许可证。  
- **支持哪个 Java 版本？** Java 8 或更高。

## 什么是 set calendar ms project？
在 MS Project 中设置日历决定哪些天算作工作日、每天包含多少工作小时以及诸如假期等特殊例外。此信息驱动任务调度、资源分配和整体项目时间线，确保计算符合组织的实际工作模式。

## 为什么使用 Aspose.Tasks 进行日历操作？
Aspose.Tasks 让您无需启动 Microsoft Project UI 即可对日历进行编程控制。它可在任何支持 Java 的操作系统上运行，支持**超过 50 种输入和输出格式**，并且能够在不将整个文件加载到内存的情况下处理**数百页的项目**，非常适合服务器端自动化。

## 前置条件
- **Java Development Kit (JDK) 8+** – 从 [Oracle website](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) 下载。  
- **Aspose.Tasks for Java** – 从 [Aspose.Tasks download page](https://releases.aspose.com/tasks/java/) 获取最新 JAR。  
- 一个 IDE 或构建工具（Maven/Gradle），用于将 Aspose.Tasks JAR 添加到类路径。

## 导入包
`Project`、`Calendar`、`WeekDay` 以及相关类位于 `com.aspose.tasks` 命名空间。开始编码前请先导入它们。`Project` 类代表一个 MS Project 文件，`Calendar` 定义工作时间规则，`WeekDay` 指定每日工作时段。

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## 分步指南

### 步骤 1：创建项目实例
`Project` 类是顶层对象，保存所有项目数据，包括日历和任务。

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### 步骤 2：定义新日历
`Calendar` 对象存储项目的工作时间、例外和假期。

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### 步骤 3：添加标准工作日（星期一至星期四）
`WeekDay` 定义特定星期几的工作时间。

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### 步骤 4：添加周末工作日
如果项目在周末运行，可将星期六和星期日设为常规工作日。这演示了**添加周末工作日**。

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### 步骤 5：设置自定义短工作日（星期五）
为星期五配置上午班（9 am‑12 pm）和下午班（1 pm‑4 pm），以展示**设置每日工作时间**和自定义短工作日。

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

### 步骤 6：将项目保存为 XML
`SaveFileFormat` 枚举指定保存项目时使用的文件格式。

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## 常见问题与解决方案
| 问题 | 解决方案 |
|-------|----------|
| **工作时间未生效** | 确保在每个自定义 `WeekDay` 上调用 `setDayWorking(true)`。 |
| **保存时文件未找到** | 验证 `dataDir` 指向已存在的文件夹，并且应用程序具有写入权限。 |
| **日历未在任务中体现** | 使用 `task.setCalendar(cal)` 将新创建的日历分配给资源或任务。 |

## 常见问题

**Q: 可以使用 Aspose.Tasks for Java 定义自定义非工作日吗？**  
A: 可以。将任意 `WeekDay` 的 `DayWorking` 属性设为 `false` 即可将其视为非工作日。

**Q: 如何添加假期或全公司范围的例外？**  
A: 创建 `CalendarException` 对象，指定例外日期，然后将其添加到 `cal.getExceptions()`。

**Q: 该库是否兼容旧版 MS Project？**  
A: 完全兼容。Aspose.Tasks 支持 MPP、MPT 和 XML 格式，覆盖多个 Project 版本。

**Q: 能否修改已导入项目中的现有日历？**  
A: 可以，使用 `new Project("existing.mpp")` 加载项目，获取目标日历，进行修改后保存。

**Q: Aspose.Tasks 还能处理循环任务吗？**  
A: 能，您可以使用 `RecurringTask` 类创建和编辑循环任务。

## 结论
现在您已经掌握了**如何在 MS Project 中设置日历**，包括定义工作日、添加周末工作日以及配置短星期五工作时间——全部使用 Aspose.Tasks for Java。将结果保存为 XML，并将日历逻辑集成到任何基于 Java 的项目管理解决方案中。

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.11  
**Author:** Aspose

## 相关教程

- [Add calendar to project with Aspose.Tasks for Java](/tasks/java/calendars/create/)
- [Determine Working Days & Working Hours with Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [Add Holidays to Calendar and Save as MPP with Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
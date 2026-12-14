---
date: 2026-12-14
description: 了解如何使用 Aspose.Tasks for Java 以编程方式为 MS Project 添加日历、定制计划并将项目导出为 XML。
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: 使用 Aspose.Tasks 为项目添加日历
og_description: 了解如何使用 Aspose.Tasks for Java 以编程方式为 MS Project 添加日历、定制计划并将项目导出为 XML。
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: 如何使用 Aspose.Tasks for Java 为 MS Project 添加日历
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
title: 如何使用 Aspose.Tasks for Java 为 MS Project 添加日历
url: /zh/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.Tasks for Java 向 MS Project 添加日历

## 介绍
在现代项目管理工作流中，**如何添加日历** 通过编程实现是一个常见需求，可以消除数小时的手动编辑。Aspose.Tasks for Java 提供了干净、类型安全的 API，使您能够在不启动桌面客户端的情况下操作 Microsoft Project 文件。在本教程中，您将学习如何添加日历、定制其工作日，并将项目保存为 XML——只需几行简洁的 Java 语句。

## 快速答案
- **在 MS Project 中，“add calendar” 是什么意思？**  
  它指的是通过代码向 Microsoft Project 文件插入一个新的工作时间定义（日历）。  
- **哪个库提供此功能？**  
  Aspose.Tasks for Java 提供 `Calendar` 类和 `Project` 容器来管理日历。  
- **开发是否需要许可证？**  
  临时评估许可证可用于测试；生产使用需要正式许可证。  
- **我可以将结果导出为 XML 吗？**  
  可以——使用 `SaveFileFormat.Xml` 生成项目的 XML 表示。  
- **基本前提条件是什么？**  
  Java JDK 8 及以上，以及在类路径中的 Aspose.Tasks for Java JAR。

## 创建 MS Project 日历是什么？
创建 MS Project 日历是指通过编程向项目文件添加一个新的日历定义，指定工作日、例外以及每日工作时间，然后将该日历分配给任务、资源或整个项目，以便进度计算遵循定义的工作时间。

## 为什么使用 Aspose.Tasks for Java 向项目添加日历？
Aspose.Tasks for Java 让您无需安装 Microsoft Project 即可添加日历，支持从 2007 到 2021 的所有 Project 版本（超过 5 个版本），并且可以导出为 **12** 种不同格式——包括 XML、MPP 和 P6——使批量日历自动化在任何服务器上都可行。它还提供了丰富的 API 用于处理资源、任务和自定义字段，使开发者能够构建端到端的项目管理解决方案，而无需人工干预。

## 先决条件
- **Java Development Kit (JDK) 8 或更高** 已安装并配置。  
- **Aspose.Tasks for Java** 库 – 从 [official website](https://releases.aspose.com/tasks/java/) 下载并将 JAR 添加到项目的类路径。  
- 您选择的 IDE 或构建工具（Maven/Gradle）。

## 步骤指南

### 步骤 1：导入所需的 Aspose.Tasks 包
`import com.aspose.tasks.*;` 将 Aspose.Tasks 类引入作用域，以便您可以处理项目和日历。

```java
import com.aspose.tasks.*;
```

### 步骤 2：设置数据目录路径
定义生成的项目文件将写入的位置。将占位符替换为您机器上的绝对路径或相对路径。

```java
String dataDir = "Your Data Directory";
```

### 步骤 3：创建新的 Project 实例
`Project` 类是表示内存中 Microsoft Project 文件的核心对象。

```java
Project prj = new Project();
```

### 步骤 4：定义要添加的日历
`Calendar` 类为项目定义包含工作日、例外和工作时间的日程表。

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **技巧提示：** 添加日历后，您可以使用 `cal1.getWeekDays().add(...)` 自定义其工作日，并使用 `cal1.getBaseCalendar().setWorkingTime(...)` 设置每日工作时间。

### 步骤 5：保存项目（将项目保存为 XML）
`SaveFileFormat.Xml` 告诉 Aspose.Tasks 将项目以 XML 格式写入。

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### 步骤 6：显示完成消息
让用户知道操作已成功完成。

```java
System.out.println("Process completed Successfully");
```

通过遵循这六个简明步骤，您已成功 **向项目添加了日历** 并将结果保存为 XML 文件。

## 常见问题及解决方案
| 问题 | 原因 | 解决方案 |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | 项目对象未正确初始化。 | 确保在访问日历之前调用 `new Project()`。 |
| **保存时文件未找到** | `dataDir` 指向不存在的文件夹。 | 首先创建目录或使用绝对路径。 |
| **日历名称显示为 “no info”** | 示例中使用了占位符名称。 | 用能反映日程的有意义名称替换（例如，“美国假期日历”）。 |
| **保存的 XML 无法在 MS Project 中打开** | 使用了过期的 Aspose.Tasks 版本。 | 更新到最新的 Aspose.Tasks for Java 版本。 |

## 常见问题

**问：Aspose.Tasks 能处理具有多个例外的复杂日历吗？**  
答：可以——在添加日历后，您可以使用 `WeekDay` 类（表示一周中的单一天及其工作时间）和 `Exception` 类（表示特定日期的日历例外）来定义例外、工作时间和非工作日。

**问：是否可以将新日历分配给特定任务？**  
答：完全可以。通过 `prj.getRootTask().getChildren().add("Task Name")` 获取任务，并使用 `task.set(Tsk.CALENDAR, cal3);` 设置。`Tsk.CALENDAR` 是用于将日历分配给任务的任务属性键。

**问：库是否支持保存为其他格式，如 MPP？**  
答：支持。根据需要将 `SaveFileFormat.Xml` 替换为 `SaveFileFormat.Mpp` 或 `SaveFileFormat.P6`；Aspose.Tasks 支持 **12** 种输出格式。

**问：开发构建是否需要许可证？**  
答：临时评估许可证足以用于测试；生产部署需要正式许可证。

**问：如果遇到问题，我可以在哪里获取帮助？**  
答：Aspose.Tasks 社区论坛是极好的资源：[Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15)。

---

**最后更新：** 2026-12-14  
**测试环境：** Aspose.Tasks for Java 24.12（撰写时的最新版本）  
**作者：** Aspose  

## 相关教程

- [如何在 MS Project 日历中定义工作日 – Aspose.Tasks Java](/tasks/java/calendars/)
- [如何使用 Aspose.Tasks 设置项目日历（Java）](/tasks/java/calendars/properties/)
- [使用 Aspose.Tasks for Java 创建自定义日历例外](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
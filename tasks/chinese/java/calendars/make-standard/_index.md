---
date: 2026-12-20
description: 了解如何在 Java 中添加默认日历 aspose.tasks。此分步指南向您展示如何创建标准 MS Project 日历，将其设为默认，并快速保存项目文件。
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: 使用 Aspose.Tasks 添加默认日历
og_description: 了解如何在 Java 中添加默认日历 aspose.tasks。构建标准 MS Project 日历，将其设为默认，并在几分钟内保存文件。
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: 如何在 Java 中添加默认日历 aspose.tasks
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
title: 如何在 Java 中添加默认日历 aspose.tasks
url: /zh/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中添加默认日历 aspose.tasks

## 介绍
在本教程中，您将学习 **如何在 Java 中使用 Aspose.Tasks for Java 库向 Microsoft Project 文件添加默认日历 aspose.tasks**。我们将演示创建标准 MS Project 日历、将其提升为默认（标准）日历，并保存项目文件。完成后，您即可在任何基于 Java 的项目管理解决方案中嵌入日历创建功能。

## 快速答复
- **What does “standard calendar” mean?** 它是默认的工作时间定义，适用于未分配自定义日历的任务。  
- **Which library is required?** Aspose.Tasks for Java – 一个纯 Java API，无需安装 Microsoft Project 即可工作。  
- **Do I need a license?** 免费试用可用于开发；生产部署需要商业许可证。  
- **What file format is produced?** 基于 XML 的 Microsoft Project 文件（`.xml`）。  
- **How long does the implementation take?** 基本日历设置大约需要 5‑10 分钟。

## 如何添加默认日历 aspose.tasks？
`Project` 是表示 Microsoft Project 文件的 Aspose.Tasks 对象。`Calendar` 为项目建模工作时间表。加载一个新的 `Project` 对象，创建一个名为 “My Cal” 的 `Calendar`，对其调用 `makeStandardCalendar()`，然后保存项目。此序列创建日历，将其标记为项目默认日历，并在几行 Java 代码中将文件写入磁盘。

## 什么是 Microsoft Project 中的标准日历？
标准日历定义了项目的默认工作日和工作时间，通常为周一至周五，上午 8 点至下午 5 点。添加标准日历后，任何未分配自定义日历的任务都会继承这些工作时间，从而确保整个项目的调度一致。

## 为什么使用 Aspose.Tasks 创建日历？
Aspose.Tasks for Java 支持 **50+ 输入和输出格式**，并且能够在不将整个文件加载到内存的情况下处理多达 **10,000** 个任务的项目。该纯 Java 库让您能够在服务器、CI 流水线或任何 Java 应用程序上自动化 Project 文件的创建，省去对 Microsoft Project 授权安装的需求。

## 前提条件
在开始之前，请确保以下内容已就绪：

### Java Development Kit (JDK) 安装
从 Oracle 网站或 OpenJDK 发行版下载安装最新的 JDK。

### Aspose.Tasks for Java 库
从[下载页面](https://releases.aspose.com/tasks/java/)下载库。将 JAR 添加到项目的类路径中。

## 导入包
本教程只需要一个导入：

```java
import com.aspose.tasks.*;
```

## 步骤指南

### 步骤 1：设置数据目录
定义生成的项目文件将保存的位置。

```java
String dataDir = "Your Data Directory";
```

将 `"Your Data Directory"` 替换为您机器上的绝对路径（例如，`C:/Projects/Output/`）。

### 步骤 2：创建项目实例
`Project` 是 Aspose.Tasks 的顶层对象，表示内存中的单个 Microsoft Project 文件。实例化它后，您将获得一个用于存放日历、任务、资源和其他项目数据的容器。

```java
Project project = new Project();
```

### 步骤 3：定义并将日历设为标准
`Calendar` 是建模工作时间表的类。添加一个名为 **“My Cal”** 的新日历并调用 `makeStandardCalendar`，即可将其提升为整个项目的默认日历。

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **Pro tip:** `makeStandardCalendar` 方法会自动将提供的日历标记为项目的默认日历，这正是您在想要 **add default calendar** 功能时所需要的。

### 步骤 4：保存项目
`SaveFileFormat` 是一个枚举，指定保存项目时使用的文件格式。将项目（包括新日历）持久化为 XML 文件。

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

如果您想使用不同的 Project 版本，可以更改文件名或格式（`SaveFileFormat.Pp`）。

### 步骤 5：显示完成消息
给自己一个可视提示，表明过程已成功完成且没有错误。

```java
System.out.println("Process completed Successfully");
```

## 常见问题与解决方案
| 问题 | 原因 | 解决方案 |
|-------|-------|-----|
| **文件未找到** | `dataDir` 指向一个不存在的文件夹 | 创建该文件夹或使用绝对路径 |
| **License exception** | 在生产环境中未使用有效的 Aspose.Tasks 许可证运行 | 通过以下代码应用许可证文件：`License license = new License(); license.setLicense("Aspose.Tasks.lic");` |
| **Empty calendar** | 忘记添加工作时间定义 | 如果需要自定义工作时间，请使用 `cal1.getWeekDays().add(WeekDay.DayType.Monday)` 等方法。 |

## 常见问题

**Q: Aspose.Tasks 是否兼容所有版本的 Microsoft Project？**  
A: 是的，Aspose.Tasks 支持从 2000 版到最新发布的广泛 Microsoft Project 版本。

**Q: 我可以进一步自定义日历设置吗？**  
A: 当然！您可以使用 `WeekDay` 和 `WorkingTime` 类修改工作日、添加例外并定义特定的工作时间。

**Q: Aspose.Tasks 适用于企业级应用吗？**  
A: 完全适用。该库专为高性能、可扩展环境设计，并提供对大型 Project 文件的全面支持。

**Q: Aspose.Tasks 为开发者提供技术支持吗？**  
A: 是的，Aspose 提供专门的论坛、基于工单的支持以及丰富的文档，帮助您快速解决任何问题。

**Q: 我可以在购买前试用 Aspose.Tasks 吗？**  
A: 可以，您可以在 [Aspose 网站](https://purchase.aspose.com/buy) 上获取免费试用版，评估所有功能后再决定是否购买。

**最后更新：** 2026-12-20  
**已测试版本：** Aspose.Tasks for Java 24.12  
**作者：** Aspose

## 相关教程

- [使用 Aspose.Tasks for Java 将日历添加到项目](/tasks/java/calendars/create/)
- [如何使用 Aspose.Tasks 在 Java 中设置项目日历](/tasks/java/calendars/properties/)
- [使用 Aspose.Tasks for Java 创建自定义日历例外](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
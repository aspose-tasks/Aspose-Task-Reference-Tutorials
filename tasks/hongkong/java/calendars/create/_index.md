---
date: 2026-12-14
description: 了解如何以程式方式使用 Aspose.Tasks for Java 為 MS Project 新增行事曆、客製化排程，並將專案匯出為 XML。
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: 使用 Aspose.Tasks 為專案新增行事曆
og_description: 了解如何以程式方式使用 Aspose.Tasks for Java 為 MS Project 新增行事曆、客製化排程，並將專案匯出為
  XML。
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: 如何使用 Aspose.Tasks for Java 為 MS Project 新增行事曆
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
title: 如何使用 Aspose.Tasks for Java 為 MS Project 新增行事曆
url: /zh-hant/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 MS Project 中使用 Aspose.Tasks for Java 添加日曆

## 介紹
在現代的專案管理工作流程中，程式化 **如何新增日曆** 是常見需求，可省去大量手動編輯的時間。Aspose.Tasks for Java 提供乾淨且型別安全的 API，讓您無需啟動桌面客戶端即可操作 Microsoft Project 檔案。在本教學中，您將學會如何新增日曆、自訂其工作日，並將專案另存為 XML——只需幾行簡單的 Java 程式碼。

## 快速解答
- **在 MS Project 中「新增日曆」是什麼意思？**  
  這表示透過程式碼在 Microsoft Project 檔案中插入一個新的工作時間定義（日曆）。  
- **哪個函式庫提供此功能？**  
  Aspose.Tasks for Java 提供 `Calendar` 類別與 `Project` 容器來管理日曆。  
- **開發時需要授權嗎？**  
  測試時可使用臨時評估授權；正式上線則需完整授權。  
- **可以將結果匯出為 XML 嗎？**  
  可以——使用 `SaveFileFormat.Xml` 產生專案的 XML 表示。  
- **基本前置條件是什麼？**  
  Java JDK 8 以上，且在 classpath 中加入 Aspose.Tasks for Java 的 JAR。

## 什麼是建立 MS Project 日曆？
建立 MS Project 日曆是指以程式方式在專案檔案中新增一個日曆定義，設定工作日、例外與每日工時，然後將該日曆指派給工作、資源或整個專案，使排程計算遵循所定義的工作時間。

## 為何使用 Aspose.Tasks for Java 為專案新增日曆？
Aspose.Tasks for Java 讓您無需安裝 Microsoft Project 即可新增日曆，支援 2007‑2021 之間的所有 Project 版本（超過 5 個版本），且能匯出至 **12** 種不同格式——包括 XML、MPP 與 P6——使大量日曆自動化在任何伺服器上皆可行。它亦提供豐富的 API 以處理資源、工作與自訂欄位，讓開發者能構建端對端的專案管理解決方案，免除手動操作。

## 前置條件
- **Java Development Kit (JDK) 8 或更新版本** 已安裝並 **設定**。  
- **Aspose.Tasks for Java** 函式庫 – 從[官方網站](https://releases.aspose.com/tasks/java/)下載，並將 JAR 加入專案的 classpath。  
- 您選擇的 IDE 或建置工具（Maven/Gradle）。

## 步驟說明

### 步驟 1：匯入所需的 Aspose.Tasks 套件
`import com.aspose.tasks.*;` 會將 Aspose.Tasks 類別匯入作用域，讓您可以操作專案與日曆。

```java
import com.aspose.tasks.*;
```

### 步驟 2：設定資料目錄路徑
定義產生的專案檔案寫入位置。請將佔位符替換為您機器上的絕對或相對路徑。

```java
String dataDir = "Your Data Directory";
```

### 步驟 3：建立新的 Project 實例
`Project` 類別是代表記憶體中 Microsoft Project 檔案的核心物件。

```java
Project prj = new Project();
```

### 步驟 4：定義要新增的日曆
`Calendar` 類別用於定義專案的排程，包括工作日、例外與工作時間。

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **小技巧：** 新增日曆後，您可以使用 `cal1.getWeekDays().add(...)` 自訂其工作日，並透過 `cal1.getBaseCalendar().setWorkingTime(...)` 設定每日工時。

### 步驟 5：儲存專案（以 XML 形式儲存專案）
`SaveFileFormat.Xml` 告訴 Aspose.Tasks 以 XML 格式寫入專案。

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### 步驟 6：顯示完成訊息
讓使用者知道操作已成功完成。

```java
System.out.println("Process completed Successfully");
```

依照上述六個簡潔步驟，您已成功 **為專案新增日曆**，並將結果儲存為 XML 檔案。

## 常見問題與解決方案
| 問題 | 原因 | 解決方式 |
|-------|--------|-----|
| **`NullPointerException` 發生於 `prj.getCalendars()`** | Project 物件未正確初始化。 | 確保在存取日曆前已呼叫 `new Project()`。 |
| **儲存時找不到檔案** | `dataDir` 指向不存在的資料夾。 | 先建立該目錄或使用絕對路徑。 |
| **日曆名稱顯示為「no info」** | 範例中使用了佔位名稱。 | 改為能反映排程的具意義名稱（例如「美國假日日曆」）。 |
| **儲存的 XML 無法在 MS Project 中開啟** | 使用了過時的 Aspose.Tasks 版本。 | 更新至最新的 Aspose.Tasks for Java 版本。 |

## 常見問答

**Q：Aspose.Tasks 能處理具有多個例外的複雜日曆嗎？**  
A：可以——新增日曆後，您可以使用 `WeekDay` 類別（代表一週中的單一天及其工作時間）和 `Exception` 類別（代表特定日期的日曆例外）來定義例外、工作時段與非工作日。

**Q：可以將新日曆指派給特定工作嗎？**  
A：當然可以。透過 `prj.getRootTask().getChildren().add("Task Name")` 取得工作，然後使用 `task.set(Tsk.CALENDAR, cal3);` 設定。`Tsk.CALENDAR` 是指派日曆給工作的屬性鍵。

**Q：此函式庫支援儲存為其他格式，例如 MPP 嗎？**  
A：可以。視需求將 `SaveFileFormat.Xml` 替換為 `SaveFileFormat.Mpp` 或 `SaveFileFormat.P6`；Aspose.Tasks 支援 **12** 種輸出格式。

**Q：開發版需要授權嗎？**  
A：測試時臨時評估授權即可，正式部署則需完整授權。

**Q：如果遇到問題，該向哪裡尋求協助？**  
A：Aspose.Tasks 社群論壇是極佳的資源：[Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15)。

---

**最後更新：** 2026-12-14  
**測試環境：** Aspose.Tasks for Java 24.12（撰寫時的最新版本）  
**作者：** Aspose  

## 相關教學

- [如何在 MS Project 日曆中定義工作日 – Aspose.Tasks Java](/tasks/java/calendars/)
- [如何使用 Aspose.Tasks 設定 Java 專案日曆](/tasks/java/calendars/properties/)
- [使用 Aspose.Tasks for Java 建立自訂日曆例外](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
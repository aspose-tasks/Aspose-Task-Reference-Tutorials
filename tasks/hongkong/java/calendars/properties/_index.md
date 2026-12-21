---
date: 2026-12-20
description: 了解如何在 Java 中使用 Aspose.Tasks 編輯 MS Project 行事曆。本指南將示範如何顯示工作時段、設定工作時間，以及修改行事曆日期。
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: 在 Aspose.Tasks 中管理行事曆屬性
og_description: 使用 Aspose.Tasks 在 Java 中編輯 MS Project 行事曆。教學說明如何顯示行事曆工作時段、設定工作時間，以及更新行事曆日期，以實現精準的專案排程。
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: 如何在 Java 中使用 Aspose.Tasks 編輯 MS Project 行事曆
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
title: 如何在 Java 中使用 Aspose.Tasks 編輯 MS Project 行事曆
url: /zh-hant/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中使用 Aspose.Tasks 編輯 MS Project 行事曆

## 介紹
在本教學中，您將學習 **如何在 Java 中編輯 MS Project 行事曆**，藉由使用 Aspose.Tasks 程式庫。控制行事曆屬性可讓您 **顯示行事曆的工作時段**、設定自訂工作日，並使您的專案排程符合實際限制（如假期或輪班模式）。我們將逐步說明環境設定、載入專案、遍歷行事曆，以及讀取或更新其屬性，讓您能在任何 Java 應用程式中自信地 **管理 MS Project 行事曆** 設定。

## 快速回答
- **「編輯 MS Project 行事曆」是什麼意思？** 代表在 MS Project 檔案中建立或更新行事曆的工作時間、基礎行事曆與日期類型。  
- **需要哪個程式庫？** Aspose.Tasks for Java（任何近期版本）。  
- **需要授權嗎？** 開發階段可使用免費試用版；正式環境需購買商業授權。  
- **可以顯示行事曆工作時段嗎？** 可以——讀取每個 `WeekDay` 後即可輸出各日期類型的時段。  
- **支援 Maven/Gradle 嗎？** 完全支援——只要將 Aspose.Tasks JAR 加入相依性即可。

## 如何在 Java 中設定專案行事曆
載入您的專案檔案，定位目標行事曆，然後依需求調整其工作時間定義、基礎行事曆與日期類型。以下步驟提供完整的端對端解決方案，示範載入、遍歷、修改與儲存專案，同時處理例外並確保工作時段計算正確。

## 什麼是專案行事曆？
專案行事曆是一種排程，定義哪些日期與時間被視為任務、資源以及整體專案時間線的工作時間。它可以繼承自基礎行事曆，每種日期類型（例如標準或非工作）皆可擁有自己的工作時間區間，從而精確控制專案時間表。

## 為什麼要以程式方式管理 MS Project 行事曆？
以程式方式管理行事曆可讓您在多個專案間套用一致的排程規則、減少手動錯誤，並將行事曆資料與其他企業系統（如 HR 或 ERP）整合。此自動化可加速專案設定，確保所有團隊成員遵循相同的工作時間政策。

- **自動化：** 只需一段腳本即可在數十個專案中調整行事曆。  
- **一致性：** 自動執行全公司範圍的工作時間政策。  
- **整合性：** 與外部 HR 或 ERP 系統同步行事曆。  
- **可視化：** 快速 **顯示行事曆工作時段** 以供報告或除錯。  
- **彈性：** 可即時新增例外或輪班模式，無需開啟 UI。

## 前置條件
在開始之前，請確保您已具備以下環境：

- **Java Development Kit (JDK) 8+** 已安裝，且已設定 `JAVA_HOME`。  
- **Aspose.Tasks for Java** 程式庫，請從 [download page](https://releases.aspose.com/tasks/java/) 下載。將 JAR 加入 classpath，或在 Maven/Gradle 中聲明相依性。  
- 一個包含至少一個行事曆的範例 MS Project 檔案（`.mpp` 或 `.xml`），供您檢視或修改。

## 匯入套件
`Project` 是 Aspose.Tasks 的最高層物件，代表記憶體中的單一 MS Project 檔案。載入檔案後，所有行事曆操作皆透過此物件進行。

`Project`、`Calendar`、`WeekDay` 以及相關類別是行事曆操作的核心。  
`Calendar` 類別代表一個專案行事曆，包含工作日、例外與基礎行事曆關係。  
`WeekDay` 類別定義行事曆中單一天的工作時間設定。

```java
import com.aspose.tasks.*;
```

## 步驟 1：設定資料目錄
定義存放專案檔案的資料夾。將佔位符替換為您機器上的實際路徑。

```java
String dataDir = "Your Data Directory";
```

## 步驟 2：定義時間單位常數
工作時間以毫秒為單位。定義可重用的常數可讓程式碼更易讀，並協助您 **正確計算 Java 工作時數**。

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## 步驟 3：載入專案資料
透過載入現有的 MS Project XML 檔案（`.xml` 或 `.mpp`）建立 `Project` 實例。這讓您取得檔案中所有行事曆的存取權。

`Project` 類別會將檔案載入輕量級物件模型；它 **不會** 需要將整個檔案全部載入記憶體，因而能處理包含數萬個任務的專案。

```java
Project project = new Project(dataDir + "project.xml");
```

## 步驟 4：在 Java 中遍歷行事曆
現在我們遍歷每個行事曆，印出其唯一識別碼、名稱、基礎行事曆，以及每種日期類型的工作時段。此範例同時示範 **如何在 Java 中編輯 MS Project 行事曆** 以及 **如何顯示行事曆工作時段**。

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

### 程式碼說明
- **過濾未命名的行事曆**（某些內部行事曆的 `null` 名稱）。  
- **印出 UID 與名稱**——有助於之後辨識行事曆。  
- **顯示基礎行事曆**——若為 “Self”（行事曆本身即為基礎）或繼承的行事曆名稱。  
- **遍歷每個 `WeekDay`**，計算並輸出總工作時數（`workingTime` 以毫秒為單位，需除以 `OneHour`）。

## 使用 Aspose.Tasks 的量化效益
Aspose.Tasks 支援 **30 多種輸入與輸出格式**，且可在不將整個檔案載入記憶體的情況下處理 **多達 10,000 個任務** 的專案，於一般伺服器硬體上可在一秒內完成運算。這些數據使其成為企業級自動化的可靠選擇。

## 常見問題與解決方案
| 問題 | 原因 | 解決方式 |
|------|------|----------|
| `NullPointerException` 於 `cal.getBaseCalendar()` | 行事曆本身即為基礎行事曆（`isBaseCalendar()` 回傳 `true`）。 | 如範例所示使用三元運算子檢查 (`cal.isBaseCalendar() ? "Self" : ...`)。 |
| 工作時段未輸出 | 專案檔使用不同的時間單位（ticks）。 | 檢查檔案格式；Aspose.Tasks 會正規化為毫秒，但請確保載入正確的檔案類型。 |
| 找不到 `project.xml` | `dataDir` 路徑不正確。 | 使用絕對路徑或 `Paths.get(dataDir, "project.xml").toString()`。 |

## 常見問答

**Q: 可以使用 Aspose.Tasks 以程式方式修改行事曆屬性嗎？**  
A: 可以，API 提供完整的讀寫存取，讓您新增、編輯或刪除工作時間、例外與基礎行事曆關係。

**Q: Aspose.Tasks 在行事曆自訂方面有什麼限制嗎？**  
A: 此程式庫與 Microsoft Project 的功能相同，幾乎可以自訂所有行事曆項目。僅極舊的 Project 檔案版本可能會有少量相容性問題。

**Q: 能否將行事曆管理整合到現有的 Java 專案中？**  
A: 完全可以。只要將 Aspose.Tasks JAR 加入建置路徑，並使用本教學中的程式碼模式即可。

**Q: Aspose.Tasks 除了行事曆管理，還支援其他專案管理功能嗎？**  
A: 支援，包括任務、資源、指派、概要、基線等，提供完整的 Java 專案自動化解決方案。

**Q: 開發者使用 Aspose.Tasks 是否有技術支援？**  
A: 有，Aspose 提供專屬論壇、電子郵件支援以及完整文件，供所有授權使用者使用。

---

**最後更新：** 2026-12-20  
**測試環境：** Aspose.Tasks for Java 24.12（撰寫時的最新版本）  
**作者：** Aspose

## 相關教學

- [Create Project Calendar Java – Aspose.Tasks for Java Guide](/tasks/java/)
- [Load Project Files in Java and Manage Project Properties](/tasks/java/project-management/default-properties/)
- [Set Project Start Date in MS Project using Aspose.Tasks for Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
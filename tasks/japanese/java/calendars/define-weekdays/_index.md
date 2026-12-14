---
date: 2026-12-14
description: MS Projectでカレンダーを設定し、日々の作業時間を設定し、週末の作業日を追加する方法をAspose.Tasks for Javaを使用して学びます。数行のコードでプロジェクトをXMLとして保存できます。
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: MS Projectでカレンダーを設定し、平日を定義する方法
og_description: MS Projectでカレンダーを設定し、平日を定義し、週末の作業日を追加する方法をAspose.Tasks for Javaで学びます。ステップバイステップのガイドに従い、XMLとして保存できます。
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: MS Projectでカレンダーを設定する方法 – Javaガイド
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
title: MS Projectでカレンダーを設定し、平日を定義する方法
url: /ja/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# MS Project のカレンダー設定と平日の定義方法

このチュートリアルでは、MS Project ファイルに対してプログラムで **カレンダーを設定する方法** を学び、平日を定義し、Aspose.Tasks for Java ライブラリを使用してカスタム作業日を構成する方法を紹介します。スケジューリングエンジンの構築、ERP システムとの統合、または Microsoft Project を開かずにプロジェクト計画を生成する必要がある場合でも、以下の手順でカレンダーの作成、日々の作業時間の設定、週末作業日の追加を数行のコードで実現できます。

## クイック回答
- **必要なライブラリは？** Aspose.Tasks for Java.  
- **週末の作業日を追加できますか？** はい – 土曜日と日曜日を作業日としてマークするだけです。  
- **プロジェクトはどう保存しますか？** `prj.save(..., SaveFileFormat.Xml)` を呼び出します。  
- **ライセンスは必要ですか？** 評価には無料トライアルで動作しますが、本番利用にはライセンスが必要です。  
- **サポートされている Java バージョンは？** Java 8 以上。

## MS Project のカレンダー設定とは？
MS Project でカレンダーを設定すると、どの日が作業日としてカウントされるか、各日の作業時間は何時間か、祝日などの特別な例外があるかが決まります。この情報はタスクのスケジューリング、リソース割り当て、全体的なプロジェクトタイムラインに影響し、計算が組織の実際の作業パターンを反映するようにします。

## カレンダー操作に Aspose.Tasks を使用する理由
Aspose.Tasks を使用すると、Microsoft Project の UI を起動せずにカレンダーをプログラムで制御できます。Java をサポートする任意の OS 上で動作し、**50 以上の入力および出力フォーマットに対応**し、**ファイル全体をメモリに読み込まずに数百ページに及ぶプロジェクトを処理**できるため、サーバー側の自動化に最適です。

## 前提条件
- **Java Development Kit (JDK) 8+** – [Oracle のウェブサイト](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) からダウンロードしてください。  
- **Aspose.Tasks for Java** – 最新の JAR は [Aspose.Tasks ダウンロードページ](https://releases.aspose.com/tasks/java/) から取得してください。  
- IDE またはビルドツール (Maven/Gradle) を使用して Aspose.Tasks JAR をクラスパスに追加します。

## パッケージのインポート
`Project`、`Calendar`、`WeekDay` および関連クラスは `com.aspose.tasks` 名前空間にあります。コーディングを始める前にインポートしてください。`Project` クラスは MS Project ファイルを表し、`Calendar` は作業時間のルールを定義し、`WeekDay` は日々の作業期間を指定します。

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## ステップバイステップガイド

### 手順 1: プロジェクト インスタンスの作成
`Project` クラスは、カレンダーやタスクを含むすべてのプロジェクト データを保持する最上位オブジェクトです。

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### 手順 2: 新しいカレンダーの定義
`Calendar` オブジェクトは、プロジェクトの作業時間、例外、祝日を保存します。

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### 手順 3: 標準作業日（月曜〜木曜）の追加
`WeekDay` は、特定の曜日の作業時間を定義します。

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### 手順 4: 週末の作業日の追加
プロジェクトが週末にも実行される場合、土曜日と日曜日を通常の作業日として追加します。これは **週末の作業日を追加** する例です。

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### 手順 5: カスタムの短い作業日（金曜）の設定
金曜日を午前シフト（9 時〜12 時）と午後シフト（13 時〜16 時）で構成し、**日々の作業時間の設定** とカスタムの短い作業日を示します。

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

### 手順 6: プロジェクトを XML として保存
`SaveFileFormat` 列挙型は、プロジェクトを保存する際に使用するファイル形式を指定します。

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## よくある問題と解決策
| 問題 | 解決策 |
|-------|----------|
| **作業時間が適用されていない** | `setDayWorking(true)` が各カスタム `WeekDay` で呼び出されていることを確認してください。 |
| **保存時にファイルが見つからない** | `dataDir` が既存のフォルダーを指しており、アプリケーションに書き込み権限があることを確認してください。 |
| **カレンダーがタスクに反映されない** | 新しく作成したカレンダーを `task.setCalendar(cal)` を使用してリソースまたはタスクに割り当てます。 |

## よくある質問

**Q: Aspose.Tasks for Java を使用してカスタムの非作業日を定義できますか？**  
A: はい。非作業日として扱いたい任意の `WeekDay` の `DayWorking` プロパティを `false` に設定します。

**Q: 祝日や全社的な例外を追加するにはどうすればよいですか？**  
A: `CalendarException` オブジェクトを作成し、例外日付を指定して `cal.getExceptions()` に追加します。

**Q: ライブラリは古い MS Project バージョンと互換性がありますか？**  
A: もちろんです。Aspose.Tasks は複数の Project バージョンにわたって MPP、MPT、XML フォーマットをサポートしています。

**Q: インポートしたプロジェクト内の既存カレンダーを変更できますか？**  
A: `new Project("existing.mpp")` でプロジェクトをロードし、目的のカレンダーを取得して変更し、保存します。

**Q: Aspose.Tasks は繰り返しタスクも扱えますか？**  
A: はい、`RecurringTask` クラスを使用して繰り返しタスクの作成と編集が可能です。

## 結論
これで、MS Project で **カレンダーを設定する方法**、平日の定義、週末作業日の追加、短い金曜スケジュールの構成を Aspose.Tasks for Java を使用して理解できました。結果を XML として保存し、カレンダー ロジックを任意の Java ベースのプロジェクト管理ソリューションに統合できます。

---

**最終更新日:** 2026-12-14  
**テスト済みバージョン:** Aspose.Tasks for Java 24.11  
**著者:** Aspose

## 関連チュートリアル

- [Aspose.Tasks for Java を使用してプロジェクトにカレンダーを追加](/tasks/java/calendars/create/)
- [Aspose.Tasks を使用して作業日と作業時間を決定](/tasks/java/calendars/working-hours/)
- [Aspose.Tasks を使用してカレンダーに祝日を追加し、MPP として保存](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
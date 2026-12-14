---
date: 2026-12-14
description: Aspose.Tasks for Java を使用してプログラムで MS Project にカレンダーを追加し、スケジュールをカスタマイズし、プロジェクトを
  XML としてエクスポートする方法を学びます。
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Aspose.Tasks を使用してプロジェクトにカレンダーを追加
og_description: Aspose.Tasks for Java を使用してプログラムで MS Project にカレンダーを追加し、スケジュールをカスタマイズし、プロジェクトを
  XML としてエクスポートする方法を学びます。
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Aspose.Tasks for Java を使用して MS Project にカレンダーを追加する方法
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
title: Aspose.Tasks for Java を使用して MS Project にカレンダーを追加する方法
url: /ja/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# MS Project にカレンダーを追加する方法（Aspose.Tasks for Java）

## はじめに
最新のプロジェクト管理ワークフローでは、プログラムで **カレンダーを追加する方法** が頻繁に求められ、手作業の編集時間を何時間も削減できます。Aspose.Tasks for Java は、デスクトップクライアントを起動せずに Microsoft Project ファイルを操作できる、クリーンで型安全な API を提供します。このチュートリアルでは、カレンダーの追加方法、作業日数のカスタマイズ方法、プロジェクトを XML として保存する方法を、いくつかのシンプルな Java 文で学びます。

## クイック回答
- **MS Project における「カレンダーを追加する」ことは何ですか？**  
  コードで Microsoft Project ファイルに新しい作業時間定義（カレンダー）を挿入することを意味します。  
- **この機能を提供するライブラリはどれですか？**  
  Aspose.Tasks for Java は、カレンダーを管理するための `Calendar` クラスと `Project` コンテナを提供します。  
- **開発にライセンスは必要ですか？**  
  テストには一時的な評価ライセンスで動作しますが、本番環境ではフルライセンスが必要です。  
- **結果を XML としてエクスポートできますか？**  
  はい。`SaveFileFormat.Xml` を使用してプロジェクトの XML 表現を生成します。  
- **基本的な前提条件は何ですか？**  
  Java JDK 8 以上と、クラスパスに Aspose.Tasks for Java の JAR があることです。

## MS Project カレンダーの作成とは？
MS Project カレンダーの作成とは、プログラムで新しいカレンダー定義をプロジェクト ファイルに追加し、作業日、例外、日々の作業時間を指定した上で、そのカレンダーをタスク、リソース、またはプロジェクト全体に割り当て、スケジュール計算が定義された作業時間を尊重するようにすることです。

## なぜ Aspose.Tasks for Java を使ってプロジェクトにカレンダーを追加するのか？
Aspose.Tasks for Java は、Microsoft Project をインストールせずにカレンダーを追加でき、2007‑2021 のすべての Project バージョン（5 つ以上のリリース）をサポートし、**12** 種類の形式（XML、MPP、P6 など）へのエクスポートが可能です。これにより、サーバー上で大量のカレンダー自動化が実現できます。また、リソース、タスク、カスタム フィールドを扱う豊富な API を提供し、手作業なしでエンドツーエンドのプロジェクト管理ソリューションを構築できます。

## 前提条件
- **Java Development Kit (JDK) 8 以上** がインストールされ、設定されていること。  
- **Aspose.Tasks for Java** ライブラリ – [公式サイト](https://releases.aspose.com/tasks/java/) からダウンロードし、プロジェクトのクラスパスに JAR を追加してください。  
- お好みの IDE またはビルドツール（Maven/Gradle）。

## 手順ガイド

### 手順 1: 必要な Aspose.Tasks パッケージをインポート
`import com.aspose.tasks.*;` は Aspose.Tasks のクラスをスコープに持ち込み、プロジェクトやカレンダーを操作できるようにします。

```java
import com.aspose.tasks.*;
```

### 手順 2: データディレクトリのパスを設定
生成されたプロジェクト ファイルを書き込む場所を定義します。プレースホルダーをマシン上の絶対パスまたは相対パスに置き換えてください。

```java
String dataDir = "Your Data Directory";
```

### 手順 3: 新しい Project インスタンスを作成
`Project` クラスは、メモリ内で Microsoft Project ファイルを表すコア オブジェクトです。

```java
Project prj = new Project();
```

### 手順 4: 追加したいカレンダーを定義
`Calendar` クラスは、プロジェクトの作業日、例外、作業時間を含むスケジュールを定義します。

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **プロのコツ:** カレンダーを追加した後、`cal1.getWeekDays().add(...)` で作業日をカスタマイズでき、`cal1.getBaseCalendar().setWorkingTime(...)` で日々の作業時間を設定できます。

### 手順 5: プロジェクトを保存（XML として保存）
`SaveFileFormat.Xml` は Aspose.Tasks にプロジェクトを XML 形式で書き出すよう指示します。

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### 手順 6: 完了メッセージを表示
操作が正常に完了したことをユーザーに通知します。

```java
System.out.println("Process completed Successfully");
```

これらの 6 つの簡潔な手順に従うことで、**プロジェクトにカレンダーを追加し**、結果を XML ファイルとして保存することに成功しました。

## よくある問題と解決策
| 問題 | 原因 | 対策 |
|-------|--------|-----|
| **`prj.getCalendars()` の `NullPointerException`** | Project オブジェクトが正しく初期化されていません。 | `new Project()` を呼び出してからカレンダーにアクセスしてください。 |
| **保存時にファイルが見つからない** | `dataDir` が存在しないフォルダーを指しています。 | まずディレクトリを作成するか、絶対パスを使用してください。 |
| **カレンダー名が「no info」と表示される** | サンプルでプレースホルダー名が使用されていました。 | スケジュールを表す意味のある名前（例: “US Holiday Calendar”）に置き換えてください。 |
| **保存した XML が MS Project で開けない** | 古いバージョンの Aspose.Tasks を使用しているためです。 | 最新の Aspose.Tasks for Java リリースに更新してください。 |

## よくある質問

**Q: Aspose.Tasks は複数の例外を持つ複雑なカレンダーを扱えますか？**  
A: はい。カレンダーを追加した後、`WeekDay` クラス（週の単一の日とその作業時間を表す）や `Exception` クラス（日付固有のカレンダー例外を表す）を使用して例外、作業時間、非作業日を定義できます。

**Q: 新しいカレンダーを特定のタスクに割り当てることは可能ですか？**  
A: もちろん可能です。`prj.getRootTask().getChildren().add("Task Name")` でタスクを取得し、`task.set(Tsk.CALENDAR, cal3);` と設定します。`Tsk.CALENDAR` はタスクにカレンダーを割り当てるプロパティ キーです。

**Q: ライブラリは MPP など他の形式での保存をサポートしていますか？**  
A: はい。必要に応じて `SaveFileFormat.Xml` を `SaveFileFormat.Mpp` や `SaveFileFormat.P6` に置き換えてください。Aspose.Tasks は **12** の出力形式をサポートしています。

**Q: 開発ビルドにライセンスは必要ですか？**  
A: テストには一時的な評価ライセンスで十分ですが、本番環境ではフルライセンスが必要です。

**Q: 問題が発生した場合、どこでサポートを受けられますか？**  
A: Aspose.Tasks コミュニティ フォーラムが優れたリソースです: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15)。

---

**最終更新日:** 2026-12-14  
**テスト環境:** Aspose.Tasks for Java 24.12（執筆時点での最新）  
**作者:** Aspose  

## 関連チュートリアル

- [MS Project カレンダーで平日を定義する方法 – Aspose.Tasks Java](/tasks/java/calendars/)
- [Aspose.Tasks を使用した Java のプロジェクト カレンダー設定方法](/tasks/java/calendars/properties/)
- [Aspose.Tasks for Java でカスタム カレンダー例外を作成する方法](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
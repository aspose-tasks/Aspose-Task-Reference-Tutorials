---
date: 2026-12-14
description: Tìm hiểu cách thêm lịch vào MS Project một cách lập trình bằng Aspose.Tasks
  for Java, tùy chỉnh lịch trình và xuất dự án dưới dạng XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Thêm Lịch vào Project bằng Aspose.Tasks
og_description: Tìm hiểu cách thêm lịch vào MS Project một cách lập trình bằng Aspose.Tasks
  for Java, tùy chỉnh lịch trình và xuất dự án dưới dạng XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Cách thêm lịch vào MS Project bằng Aspose.Tasks for Java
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
title: Cách thêm lịch vào MS Project bằng Aspose.Tasks for Java
url: /vi/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách thêm lịch vào MS Project với Aspose.Tasks cho Java

## Giới thiệu
Trong các quy trình quản lý dự án hiện đại, **how to add calendar** bằng chương trình là một yêu cầu thường gặp có thể loại bỏ hàng giờ chỉnh sửa thủ công. Aspose.Tasks cho Java cung cấp một API sạch sẽ, an toàn về kiểu dữ liệu, cho phép bạn thao tác các tệp Microsoft Project mà không cần khởi chạy ứng dụng desktop. Trong hướng dẫn này, bạn sẽ học cách thêm một lịch, tùy chỉnh các ngày làm việc của nó, và lưu dự án dưới dạng XML — tất cả chỉ với một vài câu lệnh Java đơn giản.

## Câu trả lời nhanh
- **What does “add calendar” mean in MS Project?**  
  Nó có nghĩa là chèn một định nghĩa thời gian làm việc mới (lịch) vào tệp Microsoft Project bằng mã.  
- **Which library provides this capability?**  
  Thư viện Aspose.Tasks cho Java cung cấp lớp `Calendar` và container `Project` để quản lý lịch.  
- **Do I need a license for development?**  
  Giấy phép đánh giá tạm thời đủ cho việc thử nghiệm; cần giấy phép đầy đủ cho môi trường sản xuất.  
- **Can I export the result as XML?**  
  Có — sử dụng `SaveFileFormat.Xml` để tạo ra biểu diễn XML của dự án.  
- **What are the basic prerequisites?**  
  Java JDK 8+ và tệp JAR Aspose.Tasks cho Java trong classpath của bạn.

## Tạo lịch MS Project là gì?
Tạo một lịch MS Project có nghĩa là thêm một định nghĩa lịch mới vào tệp Project bằng chương trình, chỉ định các ngày làm việc, các ngoại lệ và giờ làm việc hàng ngày, sau đó gán lịch đó cho các công việc, nguồn lực, hoặc toàn bộ dự án để các phép tính lịch trình tuân theo thời gian làm việc đã định.

## Tại sao nên sử dụng Aspose.Tasks cho Java để thêm lịch vào dự án?
Aspose.Tasks cho Java cho phép bạn thêm lịch mà không cần cài đặt Microsoft Project, hỗ trợ tất cả các phiên bản Project từ 2007‑2021 (hơn 5 bản phát hành), và có thể xuất ra **12** định dạng khác nhau — bao gồm XML, MPP và P6 — giúp việc tự động hoá lịch hàng loạt trên bất kỳ máy chủ nào trở nên khả thi. Nó cũng cung cấp một bộ API phong phú để xử lý nguồn lực, công việc và các trường tùy chỉnh, cho phép các nhà phát triển xây dựng các giải pháp quản lý dự án đầu‑đến‑cuối mà không cần can thiệp thủ công.

## Yêu cầu trước
- **Java Development Kit (JDK) 8 hoặc mới hơn** đã được cài đặt và cấu hình.  
- **Aspose.Tasks for Java** library – download from the [official website](https://releases.aspose.com/tasks/java/) and add the JAR to your project’s classpath.  
- Một IDE hoặc công cụ xây dựng (Maven/Gradle) mà bạn lựa chọn.

## Hướng dẫn từng bước

### Bước 1: nhập gói Aspose.Tasks cần thiết
`import com.aspose.tasks.*;` brings the Aspose.Tasks classes into scope so you can work with projects and calendars.

```java
import com.aspose.tasks.*;
```

### Bước 2: đặt đường dẫn thư mục dữ liệu
Xác định nơi tệp dự án được tạo sẽ được ghi. Thay thế phần giữ chỗ bằng một đường dẫn tuyệt đối hoặc tương đối trên máy của bạn.

```java
String dataDir = "Your Data Directory";
```

### Bước 3: tạo một thể hiện Project mới
Lớp `Project` là đối tượng cốt lõi đại diện cho một tệp Microsoft Project trong bộ nhớ.

```java
Project prj = new Project();
```

### Bước 4: xác định các lịch bạn muốn thêm
Lớp `Calendar` định nghĩa một lịch trình với các ngày làm việc, ngoại lệ và thời gian làm việc cho một dự án.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Mẹo:** Sau khi thêm một lịch, bạn có thể tùy chỉnh các ngày làm việc của nó bằng `cal1.getWeekDays().add(...)` và đặt giờ làm việc hàng ngày bằng `cal1.getBaseCalendar().setWorkingTime(...)`.

### Bước 5: lưu dự án (lưu dự án dưới dạng XML)
`SaveFileFormat.Xml` chỉ cho Aspose.Tasks ghi dự án ở định dạng XML.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Bước 6: hiển thị thông báo hoàn thành
Thông báo cho người dùng biết thao tác đã hoàn thành thành công.

```java
System.out.println("Process completed Successfully");
```

Bằng cách thực hiện sáu bước ngắn gọn này, bạn đã thành công **thêm một lịch vào dự án** và lưu kết quả dưới dạng tệp XML.

## Các vấn đề thường gặp và giải pháp
| Issue | Reason | Fix |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | Đối tượng Project chưa được khởi tạo đúng cách. | Đảm bảo gọi `new Project()` trước khi truy cập lịch. |
| **File not found when saving** | `dataDir` trỏ tới một thư mục không tồn tại. | Tạo thư mục trước hoặc sử dụng đường dẫn tuyệt đối. |
| **Calendar name appears as “no info”** | Các tên giữ chỗ đã được sử dụng trong mẫu. | Thay thế bằng các tên có ý nghĩa phản ánh lịch trình (ví dụ: “Lịch nghỉ lễ Mỹ”). |
| **Saved XML cannot be opened in MS Project** | Sử dụng phiên bản Aspose.Tasks lỗi thời. | Cập nhật lên phiên bản Aspose.Tasks for Java mới nhất. |

## Câu hỏi thường gặp

**Q: Aspose.Tasks có thể xử lý các lịch phức tạp với nhiều ngoại lệ không?**  
A: Có — sau khi thêm một lịch, bạn có thể định nghĩa các ngoại lệ, giờ làm việc và ngày không làm việc bằng cách sử dụng lớp `WeekDay` (đại diện cho một ngày trong tuần với thời gian làm việc của nó) và lớp `Exception` (đại diện cho một ngoại lệ lịch cụ thể theo ngày).

**Q: Có thể gán lịch mới cho các công việc cụ thể không?**  
A: Chắc chắn. Lấy một công việc bằng `prj.getRootTask().getChildren().add("Task Name")` và thiết lập `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` là khóa thuộc tính công việc dùng để gán lịch cho công việc.

**Q: Thư viện có hỗ trợ lưu ở các định dạng khác như MPP không?**  
A: Có. Thay `SaveFileFormat.Xml` bằng `SaveFileFormat.Mpp` hoặc `SaveFileFormat.P6` tùy nhu cầu; Aspose.Tasks hỗ trợ **12** định dạng xuất.

**Q: Tôi có cần giấy phép cho các bản dựng phát triển không?**  
A: Giấy phép đánh giá tạm thời đủ cho việc thử nghiệm; giấy phép đầy đủ cần thiết cho triển khai sản xuất.

**Q: Tôi có thể nhận được hỗ trợ ở đâu nếu gặp vấn đề?**  
A: Diễn đàn cộng đồng Aspose.Tasks là một nguồn tài nguyên tuyệt vời: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

**Cập nhật lần cuối:** 2026-12-14  
**Được kiểm tra với:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Tác giả:** Aspose  



## Các hướng dẫn liên quan

- [Cách xác định các ngày trong tuần trong Lịch MS Project – Aspose.Tasks Java](/tasks/java/calendars/)
- [Cách đặt Lịch dự án Java với Aspose.Tasks](/tasks/java/calendars/properties/)
- [Tạo ngoại lệ Lịch tùy chỉnh với Aspose.Tasks cho Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
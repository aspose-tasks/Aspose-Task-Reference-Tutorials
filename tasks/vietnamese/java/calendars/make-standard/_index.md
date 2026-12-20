---
date: 2026-12-20
description: Tìm hiểu cách thêm lịch mặc định aspose.tasks trong Java. Hướng dẫn từng
  bước này chỉ cho bạn cách tạo lịch chuẩn MS Project, đặt làm mặc định và lưu tệp
  dự án nhanh chóng.
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: Thêm lịch mặc định với Aspose.Tasks
og_description: Tìm hiểu cách thêm lịch mặc định aspose.tasks trong Java. Tạo lịch
  chuẩn MS Project, đặt làm mặc định và lưu tệp trong vài phút.
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: Cách thêm lịch mặc định aspose.tasks trong Java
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
title: Cách thêm lịch mặc định aspose.tasks trong Java
url: /vi/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách thêm lịch mặc định aspose.tasks trong Java

## Giới thiệu
Trong hướng dẫn này, bạn sẽ học **how to add default calendar aspose.tasks** vào một tệp Microsoft Project bằng thư viện Aspose.Tasks cho Java. Chúng tôi sẽ hướng dẫn tạo một lịch chuẩn MS Project, nâng nó lên lịch mặc định (chuẩn), và lưu tệp dự án. Khi hoàn thành, bạn sẽ có thể nhúng việc tạo lịch vào bất kỳ giải pháp quản lý dự án dựa trên Java nào.

## Câu trả lời nhanh
- **“standard calendar” có nghĩa là gì?** Đó là định nghĩa thời gian làm việc mặc định được áp dụng cho các nhiệm vụ không có lịch tùy chỉnh được chỉ định.  
- **Thư viện nào được yêu cầu?** Aspose.Tasks for Java – một API thuần Java hoạt động mà không cần cài đặt Microsoft Project.  
- **Tôi có cần giấy phép không?** Bản dùng thử miễn phí hoạt động cho việc phát triển; giấy phép thương mại cần thiết cho triển khai sản xuất.  
- **Định dạng tệp nào được tạo?** Một tệp Microsoft Project dựa trên XML (`.xml`).  
- **Thời gian thực hiện mất bao lâu?** Khoảng 5‑10 phút cho việc thiết lập lịch cơ bản.

## Cách thêm lịch mặc định aspose.tasks?
`Project` là đối tượng Aspose.Tasks đại diện cho một tệp Microsoft Project. `Calendar` mô hình lịch trình thời gian làm việc cho dự án. Tải một đối tượng `Project` mới, tạo một `Calendar` có tên “My Cal”, gọi `makeStandardCalendar()` trên nó, và sau đó lưu dự án. Trình tự này tạo lịch, đánh dấu nó là mặc định của dự án, và ghi tệp ra đĩa chỉ trong vài dòng mã Java.

## Lịch chuẩn trong Microsoft Project là gì?
Một lịch chuẩn xác định các ngày và giờ làm việc mặc định cho dự án, thường là từ Thứ Hai đến Thứ Sáu, 8 sáng đến 5 chiều. Khi bạn thêm một lịch chuẩn, bất kỳ nhiệm vụ nào không có lịch tùy chỉnh được chỉ định sẽ kế thừa các thời gian làm việc này, đảm bảo lịch trình nhất quán trong toàn dự án.

## Tại sao nên sử dụng Aspose.Tasks để tạo lịch?
Aspose.Tasks cho Java hỗ trợ **hơn 50 định dạng đầu vào và đầu ra** và có thể xử lý các dự án lên tới **10.000 nhiệm vụ** mà không cần tải toàn bộ tệp vào bộ nhớ. Thư viện thuần Java này cho phép bạn tự động tạo tệp Project trên máy chủ, pipeline CI, hoặc bất kỳ ứng dụng Java nào, loại bỏ nhu cầu cài đặt Microsoft Project có giấy phép.

## Yêu cầu trước
Trước khi bắt đầu, hãy đảm bảo các điều sau đã sẵn sàng:

### Cài đặt Java Development Kit (JDK)
Cài đặt JDK mới nhất từ trang web Oracle hoặc một bản phân phối OpenJDK.

### Thư viện Aspose.Tasks cho Java
Tải thư viện từ [trang tải xuống](https://releases.aspose.com/tasks/java/). Thêm JAR vào classpath của dự án.

## Nhập gói
Chúng ta chỉ cần một import cho hướng dẫn này:

```java
import com.aspose.tasks.*;
```

## Hướng dẫn từng bước

### Bước 1: thiết lập thư mục dữ liệu
Xác định nơi tệp dự án được tạo sẽ được lưu.

```java
String dataDir = "Your Data Directory";
```

Thay thế `"Your Data Directory"` bằng đường dẫn tuyệt đối trên máy của bạn (ví dụ, `C:/Projects/Output/`).

### Bước 2: tạo một thể hiện dự án
`Project` là đối tượng cấp cao nhất của Aspose.Tasks đại diện cho một tệp Microsoft Project duy nhất trong bộ nhớ. Khi khởi tạo nó, bạn sẽ có một container cho lịch, nhiệm vụ, tài nguyên và các dữ liệu dự án khác.

```java
Project project = new Project();
```

### Bước 3: định nghĩa và đặt lịch làm chuẩn
`Calendar` là lớp mô hình lịch trình thời gian làm việc. Thêm một lịch mới có tên **“My Cal”** và gọi `makeStandardCalendar` sẽ nâng nó lên lịch mặc định cho toàn bộ dự án.

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **Mẹo:** Phương thức `makeStandardCalendar` tự động đánh dấu lịch được cung cấp là mặc định cho dự án, chính xác là những gì bạn cần khi muốn **add default calendar**.

### Bước 4: lưu dự án
`SaveFileFormat` là một enumeration xác định định dạng tệp sẽ sử dụng khi lưu dự án. Lưu dự án (bao gồm lịch mới) vào một tệp XML.

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

Bạn có thể thay đổi tên tệp hoặc định dạng (`SaveFileFormat.Pp`) nếu muốn một phiên bản Project khác.

### Bước 5: hiển thị thông báo hoàn thành
Cung cấp cho bạn một dấu hiệu trực quan rằng quá trình đã hoàn thành mà không có lỗi.

```java
System.out.println("Process completed Successfully");
```

## Các vấn đề thường gặp & giải pháp
| Issue | Cause | Fix |
|-------|-------|-----|
| **Không tìm thấy tệp** | `dataDir` trỏ tới một thư mục không tồn tại | Tạo thư mục hoặc sử dụng đường dẫn tuyệt đối |
| **Lỗi giấy phép** | Chạy mà không có giấy phép Aspose.Tasks hợp lệ trong môi trường sản xuất | Áp dụng tệp giấy phép bằng cách sử dụng `License license = new License(); license.setLicense("Aspose.Tasks.lic");` |
| **Lịch trống** | Quên thêm định nghĩa thời gian làm việc | Sử dụng `cal1.getWeekDays().add(WeekDay.DayType.Monday)` v.v., nếu bạn cần giờ làm việc tùy chỉnh |

## Câu hỏi thường gặp

**Q: Aspose.Tasks có tương thích với tất cả các phiên bản của Microsoft Project không?**  
A: Có, Aspose.Tasks hỗ trợ nhiều phiên bản Microsoft Project, từ 2000 tới các bản phát hành mới nhất.

**Q: Tôi có thể tùy chỉnh thêm cài đặt lịch không?**  
A: Chắc chắn! Bạn có thể sửa đổi ngày làm việc, thêm ngoại lệ, và định nghĩa thời gian làm việc cụ thể bằng các lớp `WeekDay` và `WorkingTime`.

**Q: Aspose.Tasks có phù hợp cho các ứng dụng cấp doanh nghiệp không?**  
A: Chắc chắn. Thư viện được thiết kế cho môi trường hiệu năng cao, mở rộng được và cung cấp hỗ trợ toàn diện cho các tệp Project lớn.

**Q: Aspose.Tasks có cung cấp hỗ trợ kỹ thuật cho nhà phát triển không?**  
A: Có, Aspose cung cấp các diễn đàn chuyên biệt, hỗ trợ qua ticket, và tài liệu phong phú để giúp bạn giải quyết các vấn đề nhanh chóng.

**Q: Tôi có thể dùng thử Aspose.Tasks trước khi mua không?**  
A: Có, bạn có thể khám phá phiên bản dùng thử miễn phí có trên [trang web Aspose](https://purchase.aspose.com/buy), cho phép bạn đánh giá tất cả các tính năng trước khi quyết định.

---

**Cập nhật lần cuối:** 2026-12-20  
**Kiểm tra với:** Aspose.Tasks for Java 24.12  
**Tác giả:** Aspose

## Các hướng dẫn liên quan

- [Thêm lịch vào dự án với Aspose.Tasks cho Java](/tasks/java/calendars/create/)
- [Cách thiết lập lịch dự án Java với Aspose.Tasks](/tasks/java/calendars/properties/)
- [Tạo ngoại lệ lịch tùy chỉnh với Aspose.Tasks cho Java](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
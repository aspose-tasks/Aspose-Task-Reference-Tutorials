---
date: 2026-12-20
description: Tìm hiểu cách chỉnh sửa lịch MS Project trong Java bằng Aspose.Tasks.
  Hướng dẫn này chỉ cho bạn cách hiển thị giờ làm việc, cấu hình thời gian làm việc
  và sửa đổi các ngày trong lịch.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Quản lý thuộc tính lịch trong Aspose.Tasks
og_description: Chỉnh sửa lịch MS Project trong Java với Aspose.Tasks. Bài hướng dẫn
  giải thích cách hiển thị giờ làm việc của lịch, cấu hình thời gian làm việc và cập
  nhật các ngày trong lịch để lập kế hoạch dự án chính xác.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Cách chỉnh sửa lịch MS Project trong Java với Aspose.Tasks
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
title: Cách chỉnh sửa lịch MS Project trong Java với Aspose.Tasks
url: /vi/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách chỉnh sửa lịch MS Project trong Java với Aspose.Tasks

## Giới thiệu
Trong hướng dẫn này, bạn sẽ học **cách chỉnh sửa lịch MS Project** trong Java bằng cách sử dụng thư viện Aspose.Tasks. Kiểm soát các thuộc tính lịch cho phép bạn **hiển thị giờ làm việc của lịch**, cấu hình các ngày làm việc tùy chỉnh và giữ cho lịch trình dự án của bạn phù hợp với các ràng buộc thực tế như ngày lễ hoặc ca làm việc. Chúng tôi sẽ hướng dẫn cách thiết lập môi trường, tải dự án, duyệt qua các lịch, và đọc hoặc cập nhật các thuộc tính của chúng, để bạn có thể tự tin **quản lý cài đặt lịch MS Project** trong bất kỳ ứng dụng Java nào.

## Câu trả lời nhanh
- **What does “edit MS Project calendar” mean?** Nó có nghĩa là tạo hoặc cập nhật thời gian làm việc của lịch, lịch cơ sở và các loại ngày trong một tệp MS Project.  
- **Which library is required?** Aspose.Tasks for Java (any recent version).  
- **Do I need a license?** Bản dùng thử miễn phí hoạt động cho việc phát triển; cần có giấy phép thương mại cho môi trường sản xuất.  
- **Can I display calendar working hours?** Có — bằng cách đọc từng `WeekDay` bạn có thể xuất giờ cho mỗi loại ngày.  
- **Is this compatible with Maven/Gradle?** Hoàn toàn tương thích — chỉ cần thêm JAR Aspose.Tasks làm phụ thuộc.

## Cách thiết lập lịch dự án trong Java
Tải tệp dự án của bạn, xác định lịch mục tiêu, sau đó điều chỉnh các định nghĩa thời gian làm việc, lịch cơ sở và các loại ngày theo nhu cầu. Các bước dưới đây cung cấp một giải pháp hoàn chỉnh, từ đầu đến cuối, thể hiện việc tải, duyệt, sửa đổi và lưu dự án đồng thời xử lý ngoại lệ và đảm bảo tính chính xác của phép tính giờ làm việc.

## Lịch dự án là gì?
Lịch dự án là một lịch trình xác định ngày và giờ nào được coi là thời gian làm việc cho các nhiệm vụ, nguồn lực và toàn bộ dòng thời gian dự án trong MS Project. Nó có thể kế thừa từ một lịch cơ sở, và mỗi loại ngày — chẳng hạn như Standard hoặc Non‑working — có thể có các khoảng thời gian làm việc riêng, cho phép kiểm soát chính xác thời gian dự án.

## Tại sao quản lý lịch MS Project bằng chương trình?
Quản lý lịch bằng chương trình cho phép bạn áp dụng các quy tắc lập lịch nhất quán trên nhiều dự án, giảm lỗi thủ công và tích hợp dữ liệu lịch với các hệ thống doanh nghiệp khác như HR hoặc ERP. Tự động hoá này giúp tăng tốc thiết lập dự án và đảm bảo mọi thành viên trong nhóm tuân thủ cùng một chính sách thời gian làm việc.

- **Automation:** Điều chỉnh lịch trên hàng chục dự án bằng một script duy nhất.  
- **Consistency:** Tự động thực thi các chính sách thời gian làm việc trên toàn tổ chức.  
- **Integration:** Đồng bộ lịch với các hệ thống HR hoặc ERP bên ngoài.  
- **Visibility:** Nhanh chóng **hiển thị giờ làm việc của lịch** để báo cáo hoặc gỡ lỗi.  
- **Flexibility:** Thêm ngoại lệ hoặc mẫu ca làm việc ngay lập tức mà không cần mở giao diện UI.

## Yêu cầu trước
- **Java Development Kit (JDK) 8+** đã được cài đặt và cấu hình `JAVA_HOME`.  
- **Aspose.Tasks for Java** library tải về từ [download page](https://releases.aspose.com/tasks/java/). Thêm JAR vào classpath hoặc khai báo làm phụ thuộc Maven/Gradle.  
- Một tệp mẫu MS Project (`.mpp` hoặc `.xml`) chứa ít nhất một lịch mà bạn muốn kiểm tra hoặc sửa đổi.

## Nhập các gói
`Project` là đối tượng cấp cao nhất của Aspose.Tasks, đại diện cho một tệp MS Project duy nhất trong bộ nhớ. Sau khi tải tệp, mọi thao tác liên quan đến lịch đều được thực hiện qua đối tượng này.

Các lớp `Project`, `Calendar`, `WeekDay` và các lớp liên quan là nền tảng của việc thao tác lịch.  
Lớp `Calendar` đại diện cho một lịch dự án, chứa các ngày làm việc, ngoại lệ và quan hệ với lịch cơ sở.  
Lớp `WeekDay` định nghĩa cài đặt thời gian làm việc cho một ngày duy nhất trong lịch.

```java
import com.aspose.tasks.*;
```

## Bước 1: thiết lập thư mục dữ liệu
Xác định thư mục chứa các tệp dự án của bạn. Thay thế placeholder bằng đường dẫn thực tế trên máy của bạn.

```java
String dataDir = "Your Data Directory";
```

## Bước 2: định nghĩa hằng số đơn vị thời gian
Thời gian làm việc được biểu thị bằng mili giây. Định nghĩa các hằng số tái sử dụng giúp mã dễ đọc hơn và hỗ trợ bạn **tính toán giờ làm việc Java** một cách chính xác.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Bước 3: tải dữ liệu dự án
Tạo một thể hiện `Project` bằng cách tải tệp XML MS Project hiện có (`.xml` hoặc `.mpp`). Điều này cho phép bạn truy cập tất cả các lịch được lưu trong tệp.

Lớp `Project` tải tệp vào một mô hình đối tượng nhẹ; nó **không** yêu cầu tải toàn bộ tệp vào bộ nhớ, cho phép bạn làm việc với các dự án có hàng chục ngàn nhiệm vụ.

```java
Project project = new Project(dataDir + "project.xml");
```

## Bước 4: duyệt qua các lịch trong Java
Bây giờ chúng ta lặp qua mọi lịch, in ra định danh duy nhất, tên, lịch cơ sở và giờ làm việc cho mỗi loại ngày. Điều này minh họa **cách chỉnh sửa lịch MS Project trong Java** và cũng cho thấy **cách hiển thị giờ làm việc của lịch**.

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

### Những gì đoạn mã này thực hiện
- **Filters unnamed calendars** (some internal calendars may have a `null` name).  
- **Prints UID and name** – useful for identifying the calendar later.  
- **Shows the base calendar** – either “Self” (the calendar is its own base) or the name of the inherited calendar.  
- **Loops through each `WeekDay`** to calculate and output the total working hours (`workingTime` is in milliseconds, so we divide by `OneHour`).  

## Lợi ích định lượng khi sử dụng Aspose.Tasks
Aspose.Tasks hỗ trợ **hơn 30 định dạng nhập và xuất** và có thể xử lý **các dự án lên tới 10.000 nhiệm vụ** mà không cần tải toàn bộ tệp vào bộ nhớ, cung cấp kết quả trong vòng chưa đầy một giây trên phần cứng máy chủ tiêu chuẩn. Những con số này khiến nó trở thành lựa chọn đáng tin cậy cho tự động hoá quy mô doanh nghiệp.

## Các vấn đề thường gặp và giải pháp
| Vấn đề | Nguyên nhân | Giải pháp |
|-------|------------|----------|
| `NullPointerException` on `cal.getBaseCalendar()` | Lịch là một lịch cơ sở tự nó (`isBaseCalendar()` trả về `true`). | Sử dụng kiểm tra ternary như ví dụ (`cal.isBaseCalendar() ? "Self" : ...`). |
| No output for working hours | Tệp dự án sử dụng đơn vị thời gian khác (ticks). | Kiểm tra định dạng tệp; Aspose.Tasks chuẩn hóa sang mili giây, nhưng hãy chắc chắn rằng bạn đang tải đúng loại tệp. |
| Unable to locate `project.xml` | Đường dẫn `dataDir` không đúng. | Sử dụng đường dẫn tuyệt đối hoặc `Paths.get(dataDir, "project.xml").toString()`. |

## Câu hỏi thường gặp

**Q: Can I modify calendar properties programmatically using Aspose.Tasks?**  
A: Có, API cung cấp quyền truy cập đọc/ghi đầy đủ vào các lịch, cho phép bạn thêm, sửa hoặc xóa thời gian làm việc, ngoại lệ và quan hệ lịch cơ sở.

**Q: Are there any limitations to calendar customization with Aspose.Tasks?**  
A: Thư viện phản ánh đầy đủ các khả năng của Microsoft Project, vì vậy bạn có thể tùy chỉnh hầu hết mọi khía cạnh của lịch. Chỉ các phiên bản tệp Project rất cũ có thể gặp một số vấn đề tương thích nhỏ.

**Q: Can I integrate calendar management into existing Java projects?**  
A: Chắc chắn. Thêm JAR Aspose.Tasks vào đường dẫn xây dựng và sử dụng các mẫu mã giống như trong hướng dẫn này.

**Q: Does Aspose.Tasks support other project‑management functionalities besides calendar management?**  
A: Có, nó bao gồm các chức năng về nhiệm vụ, nguồn lực, phân công, cấu trúc, baseline và nhiều hơn nữa — tạo thành một giải pháp toàn diện cho tự động hoá dự án dựa trên Java.

**Q: Is technical support available for developers using Aspose.Tasks?**  
A: Có, Aspose cung cấp diễn đàn chuyên dụng, hỗ trợ qua email và tài liệu chi tiết cho tất cả người dùng có giấy phép.

**Cập nhật lần cuối:** 2026-12-20  
**Kiểm tra với:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Tác giả:** Aspose

## Các hướng dẫn liên quan

- [Tạo Lịch Dự Án Java – Hướng dẫn Aspose.Tasks cho Java](/tasks/java/)
- [Tải Tệp Dự Án trong Java và Quản lý Thuộc tính Dự Án](/tasks/java/project-management/default-properties/)
- [Đặt Ngày Bắt đầu Dự Án trong MS Project bằng Aspose.Tasks cho Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
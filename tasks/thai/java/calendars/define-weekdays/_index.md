---
date: 2026-12-14
description: เรียนรู้วิธีตั้งปฏิทินใน MS Project, ตั้งชั่วโมงทำงานต่อวัน, และเพิ่มวันทำงานในวันหยุดสุดสัปดาห์โดยใช้
  Aspose.Tasks for Java. บันทึกโครงการเป็น XML ด้วยเพียงไม่กี่บรรทัดของโค้ด.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: วิธีตั้งปฏิทินใน MS Project และกำหนดวันทำงาน
og_description: เรียนรู้วิธีตั้งปฏิทินใน MS Project, กำหนดวันทำงาน, และเพิ่มวันทำงานในวันหยุดสุดสัปดาห์โดยใช้
  Aspose.Tasks for Java. ทำตามคู่มือขั้นตอนต่อขั้นตอนและบันทึกเป็น XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: วิธีตั้งปฏิทินใน MS Project – คู่มือ Java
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
title: วิธีตั้งปฏิทินใน MS Project และกำหนดวันทำงาน
url: /th/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีตั้งปฏิทิน ms project และกำหนดวันทำงาน

ในบทแนะนำนี้คุณจะได้เรียนรู้ **วิธีตั้งปฏิทิน** ในไฟล์ MS Project อย่างโปรแกรมเมติก, กำหนดวันทำงาน, และกำหนดวันทำงานแบบกำหนดเองโดยใช้ไลบรารี Aspose.Tasks สำหรับ Java ไม่ว่าคุณจะกำลังสร้างเครื่องมือกำหนดเวลา, ผสานรวมกับระบบ ERP, หรือจำเป็นต้องสร้างแผนโครงการโดยไม่เปิด Microsoft Project, ขั้นตอนต่อไปนี้จะแสดงวิธีสร้างปฏิทิน, ตั้งชั่วโมงทำงานต่อวัน, และเพิ่มวันทำงานในวันหยุดสุดสัปดาห์ด้วยเพียงไม่กี่บรรทัดของโค้ด.

## คำตอบอย่างรวดเร็ว
- **ไลบรารีที่ต้องการคืออะไร?** Aspose.Tasks for Java.  
- **ฉันสามารถเพิ่มวันทำงานในวันหยุดสุดสัปดาห์ได้หรือไม่?** ใช่ – เพียงทำเครื่องหมายวันเสาร์และวันอาทิตย์เป็นวันทำงาน.  
- **ฉันจะบันทึกโครงการอย่างไร?** เรียก `prj.save(..., SaveFileFormat.Xml)`.  
- **ต้องการใบอนุญาตหรือไม่?** การทดลองใช้ฟรีทำงานสำหรับการประเมิน; จำเป็นต้องมีใบอนุญาตสำหรับการใช้งานในสภาพแวดล้อมจริง.  
- **เวอร์ชัน Java ที่รองรับคืออะไร?** Java 8 หรือสูงกว่า.

## การตั้งปฏิทินใน MS Project คืออะไร?
การตั้งปฏิทินใน MS Project กำหนดว่าวันใดเป็นวันทำงาน, จำนวนชั่วโมงต่อวัน, และข้อยกเว้นพิเศษเช่นวันหยุด ข้อมูลนี้เป็นตัวขับเคลื่อนการกำหนดตารางงาน, การจัดสรรทรัพยากร, และไทม์ไลน์ของโครงการทั้งหมด, เพื่อให้การคำนวณสอดคล้องกับรูปแบบการทำงานจริงขององค์กร.

## ทำไมต้องใช้ Aspose.Tasks สำหรับการจัดการปฏิทิน?
Aspose.Tasks ให้คุณควบคุมปฏิทินด้วยโปรแกรมเมติกโดยไม่ต้องเปิด UI ของ Microsoft Project มันทำงานบนระบบปฏิบัติการใดก็ได้ที่รองรับ Java, รองรับ **รูปแบบการนำเข้าและส่งออกมากกว่า 50 รูปแบบ**, และสามารถประมวลผล **โครงการหลายร้อยหน้าโดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ**, ทำให้เหมาะสำหรับการทำงานอัตโนมัติบนเซิร์ฟเวอร์.

## ข้อกำหนดเบื้องต้น
- **Java Development Kit (JDK) 8+** – ดาวน์โหลดจาก [Oracle website](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – รับ JAR เวอร์ชันล่าสุดจาก [Aspose.Tasks download page](https://releases.aspose.com/tasks/java/).  
- IDE หรือเครื่องมือสร้าง (Maven/Gradle) เพื่อเพิ่ม Aspose.Tasks JAR ไปยัง classpath ของคุณ.

## นำเข้าแพ็กเกจ
`Project`, `Calendar`, `WeekDay`, และคลาสที่เกี่ยวข้องอยู่ในเนมสเปซ `com.aspose.tasks` นำเข้าก่อนเริ่มเขียนโค้ด คลาส `Project` แทนไฟล์ MS Project, ส่วน `Calendar` กำหนดกฎเวลาการทำงาน, และ `WeekDay` ระบุช่วงเวลาการทำงานต่อวัน.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## คู่มือแบบขั้นตอน

### ขั้นตอนที่ 1: สร้างอินสแตนซ์ของโครงการ
คลาส `Project` เป็นอ็อบเจ็กต์ระดับบนสุดที่เก็บข้อมูลโครงการทั้งหมด รวมถึงปฏิทินและงาน.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### ขั้นตอนที่ 2: กำหนดปฏิทินใหม่
อ็อบเจ็กต์ `Calendar` เก็บเวลาการทำงาน, ข้อยกเว้น, และวันหยุดสำหรับโครงการ.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### ขั้นตอนที่ 3: เพิ่มวันทำงานมาตรฐาน (วันจันทร์‑วันพฤหัสบดี)
`WeekDay` กำหนดชั่วโมงทำงานสำหรับวันเฉพาะของสัปดาห์.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### ขั้นตอนที่ 4: เพิ่มวันทำงานในวันหยุดสุดสัปดาห์
หากโครงการของคุณทำงานในวันหยุดสุดสัปดาห์, ให้เพิ่มวันเสาร์และวันอาทิตย์เป็นวันทำงานปกติ นี้เป็นการสาธิต **add weekend working days**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### ขั้นตอนที่ 5: ตั้งวันทำงานสั้นแบบกำหนดเอง (วันศุกร์)
กำหนดวันศุกร์ด้วยกะเช้า (9 am‑12 pm) และกะบ่าย (1 pm‑4 pm) เพื่อแสดง **set daily working hours** และวันทำงานสั้นแบบกำหนดเอง.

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

### ขั้นตอนที่ 6: บันทึกโครงการเป็น XML
enum `SaveFileFormat` ระบุรูปแบบไฟล์ที่ใช้เมื่อบันทึกโครงการ.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## ปัญหาทั่วไป & วิธีแก้
| ปัญหา | วิธีแก้ |
|-------|----------|
| **เวลาการทำงานไม่ถูกนำไปใช้** | ตรวจสอบว่าได้เรียก `setDayWorking(true)` กับแต่ละ `WeekDay` ที่กำหนดเองแล้ว. |
| **ไม่พบไฟล์เมื่อบันทึก** | ตรวจสอบว่า `dataDir` ชี้ไปยังโฟลเดอร์ที่มีอยู่และแอปพลิเคชันมีสิทธิ์การเขียน. |
| **ปฏิทินไม่แสดงในงาน** | กำหนดปฏิทินที่สร้างใหม่ให้กับทรัพยากรหรืองานโดยใช้ `task.setCalendar(cal)`. |

## คำถามที่พบบ่อย

**Q: สามารถกำหนดวันไม่ทำงานแบบกำหนดเองโดยใช้ Aspose.Tasks for Java ได้หรือไม่?**  
A: ใช่. ตั้งค่า `DayWorking` เป็น `false` สำหรับ `WeekDay` ใด ๆ ที่ต้องการให้เป็นวันไม่ทำงาน.

**Q: ฉันจะเพิ่มวันหยุดหรือข้อยกเว้นระดับบริษัทได้อย่างไร?**  
A: สร้างอ็อบเจ็กต์ `CalendarException`, ระบุวันที่ยกเว้น, และเพิ่มลงใน `cal.getExceptions()`.

**Q: ไลบรารีนี้เข้ากันได้กับเวอร์ชัน MS Project เก่าไหม?**  
A: แน่นอน. Aspose.Tasks รองรับรูปแบบ MPP, MPT, และ XML ในหลายเวอร์ชันของ Project.

**Q: ฉันสามารถแก้ไขปฏิทินที่มีอยู่ในโครงการที่นำเข้าได้หรือไม่?**  
A: โหลดโครงการด้วย `new Project("existing.mpp")`, ดึงปฏิทินที่ต้องการ, ทำการเปลี่ยนแปลง, แล้วบันทึก.

**Q: Aspose.Tasks รองรับงานที่ทำซ้ำได้หรือไม่?**  
A: ใช่, คุณสามารถสร้างและแก้ไขงานที่ทำซ้ำโดยใช้คลาส `RecurringTask`.

## สรุป
คุณตอนนี้รู้แล้ว **วิธีตั้งปฏิทิน** ใน MS Project, กำหนดวันทำงาน, เพิ่มวันทำงานในวันหยุดสุดสัปดาห์, และกำหนดตารางวันศุกร์สั้น — ทั้งหมดนี้ด้วย Aspose.Tasks for Java. บันทึกผลลัพธ์เป็น XML และรวมตรรกะปฏิทินเข้าไปในโซลูชันการจัดการโครงการที่ใช้ Java ใด ๆ.

---

**อัปเดตล่าสุด:** 2026-12-14  
**ทดสอบกับ:** Aspose.Tasks for Java 24.11  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [เพิ่มปฏิทินลงในโครงการด้วย Aspose.Tasks for Java](/tasks/java/calendars/create/)
- [กำหนดวันทำงานและชั่วโมงทำงานด้วย Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [เพิ่มวันหยุดลงในปฏิทินและบันทึกเป็น MPP ด้วย Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
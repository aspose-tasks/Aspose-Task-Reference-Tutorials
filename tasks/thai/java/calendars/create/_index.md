---
date: 2026-12-14
description: เรียนรู้วิธีเพิ่มปฏิทินใน MS Project อย่างอัตโนมัติด้วย Aspose.Tasks
  for Java ปรับแต่งกำหนดการ และส่งออกโครงการเป็น XML
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: เพิ่มปฏิทินในโครงการโดยใช้ Aspose.Tasks
og_description: เรียนรู้วิธีเพิ่มปฏิทินใน MS Project อย่างอัตโนมัติด้วย Aspose.Tasks
  for Java ปรับแต่งกำหนดการ และส่งออกโครงการเป็น XML
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: วิธีเพิ่มปฏิทินใน MS Project ด้วย Aspose.Tasks for Java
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
title: วิธีเพิ่มปฏิทินใน MS Project ด้วย Aspose.Tasks for Java
url: /th/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีเพิ่มปฏิทินใน MS Project ด้วย Aspose.Tasks for Java

## บทนำ
ในกระบวนการทำงานการจัดการโครงการสมัยใหม่, **วิธีเพิ่มปฏิทิน** ผ่านโปรแกรมเป็นความต้องการที่พบบ่อยซึ่งสามารถลดเวลาการแก้ไขด้วยมือหลายชั่วโมงได้ Aspose.Tasks for Java มี API ที่สะอาดและปลอดภัยต่อประเภทที่ทำให้คุณสามารถจัดการไฟล์ Microsoft Project ได้โดยไม่ต้องเปิดไคลเอนต์บนเดสก์ท็อป ในบทเรียนนี้คุณจะได้เรียนรู้วิธีเพิ่มปฏิทิน, ปรับแต่งวันทำงานของมัน, และบันทึกโครงการเป็น XML—ทั้งหมดด้วยคำสั่ง Java ไม่กี่บรรทัด

## คำตอบสั้น
- **“add calendar” หมายถึงอะไรใน MS Project?**  
  มันหมายถึงการแทรกการกำหนดเวลาทำงานใหม่ (ปฏิทิน) เข้าไปในไฟล์ Microsoft Project ผ่านโค้ด.  
- **ไลบรารีใดที่ให้ความสามารถนี้?**  
  Aspose.Tasks for Java มีคลาส `Calendar` และคอนเทนเนอร์ `Project` เพื่อจัดการปฏิทิน.  
- **ฉันต้องการไลเซนส์สำหรับการพัฒนาหรือไม่?**  
  ไลเซนส์ทดลองชั่วคราวใช้ได้สำหรับการทดสอบ; จำเป็นต้องมีไลเซนส์เต็มสำหรับการใช้งานในสภาพแวดล้อมการผลิต.  
- **ฉันสามารถส่งออกผลลัพธ์เป็น XML ได้หรือไม่?**  
  ได้—ใช้ `SaveFileFormat.Xml` เพื่อสร้างการแสดงผล XML ของโครงการ.  
- **ข้อกำหนดเบื้องต้นคืออะไร?**  
  Java JDK 8+ และไฟล์ JAR ของ Aspose.Tasks for Java บน classpath ของคุณ.

## การสร้างปฏิทิน MS Project คืออะไร?
การสร้างปฏิทิน MS Project หมายถึงการเพิ่มการกำหนดปฏิทินใหม่ผ่านโปรแกรมลงในไฟล์ Project, ระบุวันทำงาน, ข้อยกเว้น, และชั่วโมงทำงานต่อวัน, จากนั้นกำหนดปฏิทินนั้นให้กับงาน, ทรัพยากร, หรือโครงการทั้งหมดเพื่อให้การคำนวณตารางเวลาเคารพเวลาทำงานที่กำหนดไว้

## ทำไมต้องใช้ Aspose.Tasks for Java เพื่อเพิ่มปฏิทินในโครงการ?
Aspose.Tasks for Java ให้คุณเพิ่มปฏิทินโดยไม่ต้องติดตั้ง Microsoft Project, รองรับเวอร์ชัน Project ทั้งหมดตั้งแต่ 2007‑2021 (มากกว่า 5 รุ่น), และสามารถส่งออกเป็นรูปแบบ **12** แบบต่าง ๆ—รวมถึง XML, MPP, และ P6—ทำให้การทำอัตโนมัติปฏิทินเป็นจำนวนมากเป็นไปได้บนเซิร์ฟเวอร์ใด ๆ นอกจากนี้ยังมีชุด API ที่ครอบคลุมสำหรับการจัดการทรัพยากร, งาน, และฟิลด์กำหนดเอง, ช่วยให้นักพัฒนาสร้างโซลูชันการจัดการโครงการแบบครบวงจรโดยไม่ต้องทำการแทรกแซงด้วยมือ

## ข้อกำหนดเบื้องต้น
- **Java Development Kit (JDK) 8 หรือใหม่กว่า** ที่ติดตั้งและกำหนดค่าแล้ว.  
- **Aspose.Tasks for Java** ไลบรารี – ดาวน์โหลดจาก [official website](https://releases.aspose.com/tasks/java/) และเพิ่มไฟล์ JAR ไปยัง classpath ของโครงการของคุณ.  
- IDE หรือเครื่องมือสร้าง (Maven/Gradle) ตามที่คุณเลือก.

## คู่มือแบบขั้นตอน

### ขั้นตอนที่ 1: นำเข้าแพคเกจ Aspose.Tasks ที่จำเป็น
`import com.aspose.tasks.*;` นำคลาสของ Aspose.Tasks เข้ามาในสโคปเพื่อให้คุณสามารถทำงานกับโครงการและปฏิทินได้.

```java
import com.aspose.tasks.*;
```

### ขั้นตอนที่ 2: ตั้งค่าพาธไดเรกทอรีข้อมูล
กำหนดตำแหน่งที่ไฟล์โครงการที่สร้างขึ้นจะถูกเขียนออกไป. แทนที่ตัวแสดงตำแหน่งด้วยพาธแบบเต็มหรือแบบสัมพันธ์บนเครื่องของคุณ.

```java
String dataDir = "Your Data Directory";
```

### ขั้นตอนที่ 3: สร้างอินสแตนซ์ Project ใหม่
คลาส `Project` เป็นออบเจ็กต์หลักที่แทนไฟล์ Microsoft Project ในหน่วยความจำ.

```java
Project prj = new Project();
```

### ขั้นตอนที่ 4: กำหนดปฏิทินที่คุณต้องการเพิ่ม
คลาส `Calendar` กำหนดตารางเวลาที่มีวันทำงาน, ข้อยกเว้น, และเวลาทำงานสำหรับโครงการ.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **เคล็ดลับ:** หลังจากเพิ่มปฏิทินแล้ว, คุณสามารถปรับแต่งวันทำงานของมันด้วย `cal1.getWeekDays().add(...)` และตั้งชั่วโมงทำงานต่อวันโดยใช้ `cal1.getBaseCalendar().setWorkingTime(...)`.

### ขั้นตอนที่ 5: บันทึกโครงการ (บันทึกโครงการเป็น XML)
`SaveFileFormat.Xml` บอก Aspose.Tasks ให้เขียนโครงการในรูปแบบ XML.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### ขั้นตอนที่ 6: แสดงข้อความเสร็จสิ้น
แจ้งให้ผู้ใช้ทราบว่าการดำเนินการเสร็จสมบูรณ์อย่างประสบความสำเร็จ.

```java
System.out.println("Process completed Successfully");
```

โดยทำตามหกขั้นตอนสั้น ๆ นี้, คุณได้ **เพิ่มปฏิทินลงในโครงการ** อย่างสำเร็จและบันทึกผลลัพธ์เป็นไฟล์ XML.

## ปัญหาที่พบบ่อยและวิธีแก้ไข
| ปัญหา | สาเหตุ | วิธีแก้ |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | อ็อบเจ็กต์ Project ไม่ได้ถูกกำหนดค่าอย่างถูกต้อง. | ตรวจสอบให้แน่ใจว่าได้เรียก `new Project()` ก่อนเข้าถึงปฏิทิน. |
| **File not found when saving** | `dataDir` ชี้ไปยังโฟลเดอร์ที่ไม่มีอยู่. | สร้างโฟลเดอร์ก่อนหรือใช้พาธแบบเต็ม. |
| **Calendar name appears as “no info”** | ใช้ชื่อตัวแทนในตัวอย่าง. | แทนที่ด้วยชื่อที่มีความหมายซึ่งสะท้อนตารางเวลา (เช่น “US Holiday Calendar”). |
| **Saved XML cannot be opened in MS Project** | ใช้เวอร์ชัน Aspose.Tasks ที่ล้าสมัย. | อัปเดตเป็นเวอร์ชันล่าสุดของ Aspose.Tasks for Java. |

## คำถามที่พบบ่อย

**Q: Aspose.Tasks สามารถจัดการปฏิทินซับซ้อนที่มีหลายข้อยกเว้นได้หรือไม่?**  
A: ได้ – หลังจากเพิ่มปฏิทินแล้วคุณสามารถกำหนดข้อยกเว้น, ชั่วโมงทำงาน, และวันหยุดโดยใช้คลาส `WeekDay` (แสดงวันหนึ่งของสัปดาห์พร้อมเวลาทำงาน) และคลาส `Exception` (แสดงข้อยกเว้นของปฏิทินตามวันที่)

**Q: สามารถกำหนดปฏิทินใหม่ให้กับงานเฉพาะได้หรือไม่?**  
A: แน่นอน. ดึงงานโดยใช้ `prj.getRootTask().getChildren().add("Task Name")` แล้วตั้งค่า `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` เป็นคีย์คุณสมบัติของงานที่กำหนดปฏิทินให้กับงาน.

**Q: ไลบรารีนี้รองรับการบันทึกในรูปแบบอื่นเช่น MPP หรือไม่?**  
A: ได้. แทนที่ `SaveFileFormat.Xml` ด้วย `SaveFileFormat.Mpp` หรือ `SaveFileFormat.P6` ตามต้องการ; Aspose.Tasks รองรับ **12** รูปแบบผลลัพธ์.

**Q: ฉันต้องการไลเซนส์สำหรับการสร้างรุ่นพัฒนาหรือไม่?**  
A: ไลเซนส์ทดลองชั่วคราวเพียงพอสำหรับการทดสอบ; จำเป็นต้องมีไลเซนส์เต็มสำหรับการใช้งานในสภาพแวดล้อมการผลิต.

**Q: จะหาแนวทางช่วยเหลือได้จากที่ไหนหากเจอปัญหา?**  
A: ฟอรั่มชุมชนของ Aspose.Tasks เป็นแหล่งข้อมูลที่ยอดเยี่ยม: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

**อัปเดตล่าสุด:** 2026-12-14  
**ทดสอบด้วย:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**ผู้เขียน:** Aspose  



## บทแนะนำที่เกี่ยวข้อง

- [วิธีกำหนดวันทำงานในปฏิทิน MS Project – Aspose.Tasks Java](/tasks/java/calendars/)
- [วิธีตั้งค่าปฏิทินโครงการ Java ด้วย Aspose.Tasks](/tasks/java/calendars/properties/)
- [สร้างข้อยกเว้นปฏิทินแบบกำหนดเองด้วย Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
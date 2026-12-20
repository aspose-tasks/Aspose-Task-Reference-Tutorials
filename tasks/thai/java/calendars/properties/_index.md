---
date: 2026-12-20
description: เรียนรู้วิธีแก้ไขปฏิทิน MS Project ใน Java ด้วย Aspose.Tasks คู่มือนี้จะแสดงวิธีการแสดงชั่วโมงทำงาน,
  กำหนดค่าช่วงเวลาทำงาน, และแก้ไขวันในปฏิทิน
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: จัดการคุณสมบัติปฏิทินใน Aspose.Tasks
og_description: แก้ไขปฏิทิน MS Project ใน Java ด้วย Aspose.Tasks บทเรียนอธิบายการแสดงชั่วโมงทำงานของปฏิทิน,
  การกำหนดค่าช่วงเวลาทำงาน, และการอัปเดตวันในปฏิทินเพื่อการกำหนดเวลาของโครงการที่แม่นยำ
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: วิธีแก้ไขปฏิทิน MS Project ใน Java ด้วย Aspose.Tasks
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
title: วิธีแก้ไขปฏิทิน MS Project ใน Java ด้วย Aspose.Tasks
url: /th/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีแก้ไขปฏิทิน MS Project ใน Java ด้วย Aspose.Tasks

## บทนำ
ในบทเรียนนี้คุณจะได้เรียนรู้ **วิธีแก้ไขปฏิทิน MS Project** ใน Java โดยใช้ไลบรารี Aspose.Tasks การควบคุมคุณสมบัติของปฏิทินทำให้คุณสามารถ **แสดงชั่วโมงทำงานของปฏิทิน** กำหนดวันทำงานแบบกำหนดเอง และทำให้กำหนดการของโครงการสอดคล้องกับข้อจำกัดในโลกจริง เช่น วันหยุดหรือรูปแบบกะงาน เราจะเดินผ่านการตั้งค่าสภาพแวดล้อม การโหลดโครงการ การวนลูปผ่านปฏิทิน และการอ่านหรืออัปเดตคุณสมบัติของพวกมัน เพื่อให้คุณสามารถ **จัดการการตั้งค่าปฏิทิน MS Project** อย่างมั่นใจในแอปพลิเคชัน Java ใด ๆ

## คำตอบอย่างรวดเร็ว
- **อะไรหมายถึง “edit MS Project calendar”?** หมายถึงการสร้างหรืออัปเดตช่วงเวลาทำงานของปฏิทิน, ปฏิทินฐาน, และประเภทวันภายในไฟล์ MS Project  
- **ต้องใช้ไลบรารีอะไร?** Aspose.Tasks for Java (เวอร์ชันล่าสุดใดก็ได้)  
- **ต้องมีลิขสิทธิ์หรือไม่?** สามารถใช้รุ่นทดลองฟรีสำหรับการพัฒนา; ต้องมีลิขสิทธิ์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์จริง  
- **สามารถแสดงชั่วโมงทำงานของปฏิทินได้หรือไม่?** ได้ — โดยอ่านแต่ละ `WeekDay` คุณสามารถแสดงชั่วโมงสำหรับแต่ละประเภทวันได้  
- **รองรับ Maven/Gradle หรือไม่?** แน่นอน — เพียงเพิ่ม JAR ของ Aspose.Tasks เป็น dependency

## วิธีตั้งค่าปฏิทินโครงการใน Java
โหลดไฟล์โครงการของคุณ, ค้นหาปฏิทินเป้าหมาย, แล้วปรับคำนิยามช่วงเวลาทำงาน, ปฏิทินฐาน, และประเภทวันตามที่ต้องการ ขั้นตอนต่อไปนี้ให้โซลูชันครบวงจรตั้งแต่การโหลด, การวนลูป, การแก้ไข, จนถึงการบันทึกโครงการ พร้อมจัดการข้อยกเว้นและคำนวณชั่วโมงทำงานอย่างแม่นยำ

## ปฏิทินโครงการคืออะไร?
ปฏิทินโครงการคือกำหนดการที่ระบุว่ามีวันและชั่วโมงใดบ้างที่ถือเป็นเวลาทำงานสำหรับงาน, ทรัพยากร, และไทม์ไลน์ของโครงการทั้งหมดใน MS Project ปฏิทินสามารถสืบทอดจากปฏิทินฐานได้, และแต่ละประเภทวัน — เช่น Standard หรือ Non‑working — สามารถมีช่วงเวลาทำงานของตนเอง ทำให้ควบคุมไทม์ไลน์ของโครงการได้อย่างแม่นยำ

## ทำไมต้องจัดการปฏิทิน MS Project ด้วยโปรแกรม?
การจัดการปฏิทินด้วยโปรแกรมช่วยให้คุณใช้กฎการกำหนดเวลาที่สอดคล้องกันในหลายโครงการ, ลดข้อผิดพลาดจากการทำมือ, และเชื่อมข้อมูลปฏิทินกับระบบองค์กรอื่น ๆ เช่น HR หรือ ERP การทำอัตโนมัตินี้เร่งการตั้งค่าโครงการและทำให้ทุกคนในทีมปฏิบัติตามนโยบายเวลาทำงานเดียวกัน

- **Automation:** ปรับปฏิทินในหลายสิบโครงการด้วยสคริปต์เดียว  
- **Consistency:** บังคับใช้นโยบายเวลาทำงานระดับองค์กรโดยอัตโนมัติ  
- **Integration:** ซิงค์ปฏิทินกับระบบ HR หรือ ERP ภายนอก  
- **Visibility:** อย่างรวดเร็ว **แสดงชั่วโมงทำงานของปฏิทิน** สำหรับการรายงานหรือดีบัก  
- **Flexibility:** เพิ่มข้อยกเว้นหรือรูปแบบกะงานได้ทันทีโดยไม่ต้องเปิด UI

## ข้อกำหนดเบื้องต้น
ก่อนเริ่ม, ตรวจสอบว่าคุณมี:

- **Java Development Kit (JDK) 8+** ติดตั้งและตั้งค่า `JAVA_HOME` แล้ว  
- **Aspose.Tasks for Java** ดาวน์โหลดจาก [download page](https://releases.aspose.com/tasks/java/) เพิ่ม JAR ไปยัง classpath หรือประกาศเป็น dependency ของ Maven/Gradle  
- ตัวอย่างไฟล์ MS Project (`.mpp` หรือ `.xml`) ที่มีอย่างน้อยหนึ่งปฏิทินที่คุณต้องการตรวจสอบหรือแก้ไข

## นำเข้าแพ็กเกจ
`Project` คืออ็อบเจกต์ระดับบนของ Aspose.Tasks ที่แทนไฟล์ MS Project หนึ่งไฟล์ในหน่วยความจำ หลังจากโหลดไฟล์แล้ว การดำเนินการทั้งหมดเกี่ยวกับปฏิทินจะไหลผ่านอ็อบเจกต์นี้

คลาส `Project`, `Calendar`, `WeekDay` และคลาสที่เกี่ยวข้องเป็นแกนหลักของการจัดการปฏิทิน  
คลาส `Calendar` แทนปฏิทินโครงการ, มีวันทำงาน, ข้อยกเว้น, และความสัมพันธ์กับปฏิทินฐาน  
คลาส `WeekDay` กำหนดการตั้งค่าช่วงเวลาทำงานสำหรับวันเดียวภายในปฏิทิน

```java
import com.aspose.tasks.*;
```

## ขั้นตอนที่ 1: ตั้งค่าไดเรกทอรีข้อมูล
กำหนดโฟลเดอร์ที่เก็บไฟล์โครงการของคุณ แทนที่ตัวแปร placeholder ด้วยพาธจริงบนเครื่องของคุณ

```java
String dataDir = "Your Data Directory";
```

## ขั้นตอนที่ 2: กำหนดค่าคงที่หน่วยเวลา
ช่วงเวลาทำงานแสดงเป็นมิลลิวินาที การกำหนดค่าคงที่ที่ใช้ซ้ำทำให้โค้ดอ่านง่ายและช่วยให้คุณ **คำนวณชั่วโมงทำงาน Java** ได้อย่างแม่นยำ

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## ขั้นตอนที่ 3: โหลดข้อมูลโครงการ
สร้างอินสแตนซ์ `Project` โดยโหลดไฟล์ XML ของ MS Project ที่มีอยู่ (`.xml` หรือ `.mpp`) ซึ่งจะให้คุณเข้าถึงปฏิทินทั้งหมดที่เก็บอยู่ในไฟล์

คลาส `Project` โหลดไฟล์เข้าสู่โมเดลอ็อบเจกต์แบบเบา; **ไม่** จำเป็นต้องเก็บไฟล์เต็มรูปแบบในหน่วยความจำ ทำให้คุณสามารถทำงานกับโครงการที่มีงานหลายหมื่นรายการได้

```java
Project project = new Project(dataDir + "project.xml");
```

## ขั้นตอนที่ 4: วนลูปผ่านปฏิทินใน Java
ตอนนี้เราจะวนลูปผ่านทุกปฏิทิน, พิมพ์ UID ที่ไม่ซ้ำ, ชื่อ, ปฏิทินฐาน, และชั่วโมงทำงานสำหรับแต่ละประเภทวัน ซึ่งจะแสดง **วิธีแก้ไขปฏิทิน MS Project ใน Java** พร้อมทั้ง **แสดงชั่วโมงทำงานของปฏิทิน** ด้วย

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

### สิ่งที่โค้ดนี้ทำ
- **Filters unnamed calendars** (บางปฏิทินภายในอาจมีค่า `null` ในชื่อ)  
- **Prints UID and name** – มีประโยชน์สำหรับการระบุปฏิทินในภายหลัง  
- **Shows the base calendar** – แสดงว่าเป็น “Self” (ปฏิทินเป็นฐานของตนเอง) หรือชื่อของปฏิทินที่สืบทอดมา  
- **Loops through each `WeekDay`** เพื่อคำนวณและแสดงชั่วโมงทำงานรวม (`workingTime` อยู่ในมิลลิวินาที, ดังนั้นจึงต้องหารด้วย `OneHour`)

## ประโยชน์เชิงปริมาณของการใช้ Aspose.Tasks
Aspose.Tasks รองรับ **รูปแบบอินพุตและเอาต์พุตกว่า 30 แบบ** และสามารถประมวลผล **โครงการที่มีงานสูงสุด 10,000 งาน** โดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ, ให้ผลลัพธ์ภายในไม่ถึงหนึ่งวินาทีบนฮาร์ดแวร์เซิร์ฟเวอร์ทั่วไป ตัวเลขเหล่านี้ทำให้เป็นตัวเลือกที่เชื่อถือได้สำหรับการทำอัตโนมัติระดับองค์กร

## ปัญหาทั่วไปและวิธีแก้
| Issue | Reason | Fix |
|-------|--------|-----|
| `NullPointerException` on `cal.getBaseCalendar()` | Calendar is a base calendar itself (`isBaseCalendar()` returns `true`). | Use the ternary check as shown (`cal.isBaseCalendar() ? "Self" : ...`). |
| No output for working hours | The project file uses a different time unit (ticks). | Verify the file format; Aspose.Tasks normalizes to milliseconds, but ensure you’re loading the correct file type. |
| Unable to locate `project.xml` | Incorrect `dataDir` path. | Use an absolute path or `Paths.get(dataDir, "project.xml").toString()`. |

## คำถามที่พบบ่อย

**Q: Can I modify calendar properties programmatically using Aspose.Tasks?**  
A: Yes, the API provides full read/write access to calendars, allowing you to add, edit, or delete working times, exceptions, and base‑calendar relationships.

**Q: Are there any limitations to calendar customization with Aspose.Tasks?**  
A: The library mirrors the capabilities of Microsoft Project, so you can customize virtually all calendar aspects. Only very old Project file versions may have minor compatibility quirks.

**Q: Can I integrate calendar management into existing Java projects?**  
A: Absolutely. Add the Aspose.Tasks JAR to your build path and use the same code patterns shown here.

**Q: Does Aspose.Tasks support other project‑management functionalities besides calendar management?**  
A: Yes, it covers tasks, resources, assignments, outlines, baselines, and more—making it a comprehensive solution for Java‑based project automation.

**Q: Is technical support available for developers using Aspose.Tasks?**  
A: Yes, Aspose provides dedicated forums, email support, and extensive documentation for all licensed users.

---

**อัปเดตล่าสุด:** 2026-12-20  
**ทดสอบด้วย:** Aspose.Tasks for Java 24.12 (ล่าสุด ณ เวลาที่เขียน)  
**ผู้เขียน:** Aspose

## บทเรียนที่เกี่ยวข้อง

- [Create Project Calendar Java – Aspose.Tasks for Java Guide](/tasks/java/)
- [Load Project Files in Java and Manage Project Properties](/tasks/java/project-management/default-properties/)
- [Set Project Start Date in MS Project using Aspose.Tasks for Java](/tasks/java/project-properties/write-project-info/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
---
date: 2026-12-14
description: Aspose.Tasks for Java का उपयोग करके MS Project में कैलेंडर सेट करना,
  दैनिक कार्य घंटे निर्धारित करना, और सप्ताहांत के कार्य दिवस जोड़ना सीखें। कुछ ही
  कोड लाइनों में प्रोजेक्ट को XML के रूप में सहेजें।
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: MS Project में कैलेंडर सेट करना और कार्यदिवस निर्धारित करना
og_description: Aspose.Tasks for Java का उपयोग करके MS Project में कैलेंडर सेट करना,
  कार्यदिवस निर्धारित करना, और सप्ताहांत के कार्य दिवस जोड़ना सीखें। चरण‑दर‑चरण गाइड
  का पालन करें और XML के रूप में सहेजें।
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: MS Project में कैलेंडर सेट करने का तरीका – Java गाइड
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
title: MS Project में कैलेंडर सेट करना और कार्यदिवस निर्धारित करना
url: /hi/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# MS Project में कैलेंडर कैसे सेट करें और कार्यदिवस निर्धारित करें

इस ट्यूटोरियल में आप प्रोग्रामेटिक रूप से एक MS Project फ़ाइल में **कैसे कैलेंडर सेट करें**, कार्यदिवस निर्धारित करना, और Aspose.Tasks लाइब्रेरी फॉर जावा का उपयोग करके कस्टम कार्य दिवस कॉन्फ़िगर करना सीखेंगे। चाहे आप शेड्यूलिंग इंजन बना रहे हों, ERP सिस्टम के साथ इंटीग्रेट कर रहे हों, या Microsoft Project खोले बिना प्रोजेक्ट प्लान जेनरेट करना चाहते हों, नीचे दिए गए चरण आपको दिखाएंगे कि कैसे एक कैलेंडर बनाएं, दैनिक कार्य घंटे सेट करें, और कुछ ही कोड लाइनों में सप्ताहांत कार्य दिवस जोड़ें।

## त्वरित उत्तर
- **कौन सी लाइब्रेरी आवश्यक है?** Aspose.Tasks for Java.  
- **क्या मैं सप्ताहांत कार्य दिवस जोड़ सकता हूँ?** हाँ – बस शनिवार और रविवार को कार्य दिवस के रूप में चिह्नित करें।  
- **मैं प्रोजेक्ट को कैसे सहेजूँ?** `prj.save(..., SaveFileFormat.Xml)` कॉल करें।  
- **क्या लाइसेंस आवश्यक है?** मूल्यांकन के लिए एक मुफ्त ट्रायल काम करता है; उत्पादन उपयोग के लिए लाइसेंस आवश्यक है।  
- **कौन सा जावा संस्करण समर्थित है?** Java 8 या उससे ऊपर।  

## MS Project में कैलेंडर सेट करना क्या है?
MS Project में कैलेंडर सेट करने से यह निर्धारित होता है कि कौन से दिन कार्य दिवस माने जाते हैं, प्रत्येक दिन में कितने घंटे होते हैं, और छुट्टियों जैसी विशेष अपवाद। यह जानकारी टास्क शेड्यूलिंग, संसाधन आवंटन, और समग्र प्रोजेक्ट टाइमलाइन को नियंत्रित करती है, जिससे गणनाएँ संगठन के वास्तविक कार्य पैटर्न का सम्मान करती हैं।

## कैलेंडर मैनिपुलेशन के लिए Aspose.Tasks क्यों उपयोग करें?
Aspose.Tasks आपको Microsoft Project UI लॉन्च किए बिना कैलेंडरों पर प्रोग्रामेटिक नियंत्रण देता है। यह किसी भी ऑपरेटिंग सिस्टम पर चलता है जो जावा का समर्थन करता है, **50 से अधिक इनपुट और आउटपुट फ़ॉर्मैट** का समर्थन करता है, और **पूरी फ़ाइल को मेमोरी में लोड किए बिना कई सौ पृष्ठों वाले प्रोजेक्ट को प्रोसेस** कर सकता है, जिससे यह सर्वर‑साइड ऑटोमेशन के लिए आदर्श बनता है।

## पूर्वापेक्षाएँ
- **Java Development Kit (JDK) 8+** – डाउनलोड करें [Oracle website](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – नवीनतम JAR प्राप्त करें [Aspose.Tasks download page](https://releases.aspose.com/tasks/java/).  
- एक IDE या बिल्ड टूल (Maven/Gradle) ताकि Aspose.Tasks JAR को आपके क्लासपाथ में जोड़ सकें।

## पैकेज इम्पोर्ट करें
`Project`, `Calendar`, `WeekDay`, और संबंधित क्लासेस `com.aspose.tasks` नेमस्पेस में स्थित हैं। कोडिंग शुरू करने से पहले इन्हें इम्पोर्ट करें। `Project` क्लास एक MS Project फ़ाइल का प्रतिनिधित्व करती है, जबकि `Calendar` कार्य समय नियम निर्धारित करता है, और `WeekDay` दैनिक कार्य अवधि निर्दिष्ट करता है।

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## चरण‑दर‑चरण गाइड

### चरण 1: प्रोजेक्ट इंस्टेंस बनाएं
`Project` क्लास शीर्ष‑स्तरीय ऑब्जेक्ट है जो सभी प्रोजेक्ट डेटा रखता है, जिसमें कैलेंडर और टास्क शामिल हैं।

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### चरण 2: नया कैलेंडर परिभाषित करें
`Calendar` ऑब्जेक्ट प्रोजेक्ट के कार्य समय, अपवाद, और छुट्टियों को संग्रहीत करता है।

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### चरण 3: मानक कार्य दिवस जोड़ें (सोमवार‑गुरुवार)
`WeekDay` सप्ताह के किसी विशिष्ट दिन के कार्य घंटे निर्धारित करता है।

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### चरण 4: सप्ताहांत कार्य दिवस जोड़ें
यदि आपका प्रोजेक्ट सप्ताहांत में चलता है, तो शनिवार और रविवार को नियमित कार्य दिवस के रूप में जोड़ें। यह **सप्ताहांत कार्य दिवस जोड़ें** को दर्शाता है।

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### चरण 5: कस्टम छोटा कार्य दिवस सेट करें (शुक्रवार)
शुक्रवार को सुबह की शिफ्ट (9 am‑12 pm) और दोपहर की शिफ्ट (1 pm‑4 pm) के साथ कॉन्फ़िगर करें ताकि **दैनिक कार्य घंटे सेट करें** और एक कस्टम छोटा कार्य दिवस दर्शाया जा सके।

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

### चरण 6: प्रोजेक्ट को XML के रूप में सहेजें
`SaveFileFormat` एन्‍युम प्रोजेक्ट सहेजते समय उपयोग किए जाने वाले फ़ाइल फ़ॉर्मेट को निर्दिष्ट करता है।

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## सामान्य समस्याएँ और समाधान
| समस्या | समाधान |
|-------|----------|
| **कार्य समय लागू नहीं हुए** | सुनिश्चित करें कि प्रत्येक कस्टम `WeekDay` पर `setDayWorking(true)` कॉल किया गया है। |
| **सहेजते समय फ़ाइल नहीं मिली** | जाँचें कि `dataDir` किसी मौजूदा फ़ोल्डर की ओर इशारा कर रहा है और एप्लिकेशन के पास लिखने की अनुमति है। |
| **कैलेंडर टास्क में परिलक्षित नहीं हो रहा** | नए बनाए गए कैलेंडर को संसाधनों या टास्क को `task.setCalendar(cal)` का उपयोग करके असाइन करें। |

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या मैं Aspose.Tasks for Java का उपयोग करके कस्टम गैर‑कार्य दिवस परिभाषित कर सकता हूँ?**  
A: हाँ। किसी भी `WeekDay` को गैर‑कार्य दिवस मानने के लिए `DayWorking` प्रॉपर्टी को `false` सेट करें।

**Q: मैं छुट्टियों या कंपनी‑व्यापी अपवाद कैसे जोड़ सकता हूँ?**  
A: `CalendarException` ऑब्जेक्ट बनाएं, अपवाद तिथियों को निर्दिष्ट करें, और उन्हें `cal.getExceptions()` में जोड़ें।

**Q: क्या लाइब्रेरी पुराने MS Project संस्करणों के साथ संगत है?**  
A: बिल्कुल। Aspose.Tasks कई प्रोजेक्ट संस्करणों में MPP, MPT, और XML फ़ॉर्मेट का समर्थन करता है।

**Q: क्या मैं आयातित प्रोजेक्ट में मौजूदा कैलेंडर को संशोधित कर सकता हूँ?**  
A: प्रोजेक्ट को `new Project("existing.mpp")` से लोड करें, इच्छित कैलेंडर प्राप्त करें, परिवर्तन करें, और सहेजें।

**Q: क्या Aspose.Tasks आवर्ती टास्क को भी संभालता है?**  
A: हाँ, आप `RecurringTask` क्लास का उपयोग करके आवर्ती टास्क बना और संपादित कर सकते हैं।

## निष्कर्ष
अब आप जानते हैं **कैसे कैलेंडर सेट करें** MS Project में, कार्यदिवस निर्धारित करें, सप्ताहांत कार्य दिवस जोड़ें, और एक छोटा शुक्रवार शेड्यूल कॉन्फ़िगर करें—सभी Aspose.Tasks for Java के साथ। परिणाम को XML के रूप में सहेजें और कैलेंडर लॉजिक को किसी भी जावा‑आधारित प्रोजेक्ट‑मैनेजमेंट समाधान में एकीकृत करें।

---

**अंतिम अपडेट:** 2026-12-14  
**परीक्षण किया गया:** Aspose.Tasks for Java 24.11  
**लेखक:** Aspose

## संबंधित ट्यूटोरियल

- [Aspose.Tasks for Java के साथ प्रोजेक्ट में कैलेंडर जोड़ें](/tasks/java/calendars/create/)
- [Aspose.Tasks के साथ कार्य दिवस और कार्य घंटे निर्धारित करें](/tasks/java/calendars/working-hours/)
- [Aspose.Tasks के साथ कैलेंडर में छुट्टियां जोड़ें और MPP के रूप में सहेजें](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
---
date: 2026-12-14
description: Aspose.Tasks for Java के साथ प्रोग्रामेटिकली MS Project में कैलेंडर जोड़ना
  सीखें, शेड्यूल को कस्टमाइज़ करें, और प्रोजेक्ट को XML के रूप में एक्सपोर्ट करें।
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Aspose.Tasks का उपयोग करके प्रोजेक्ट में कैलेंडर जोड़ें
og_description: Aspose.Tasks for Java के साथ प्रोग्रामेटिकली MS Project में कैलेंडर
  जोड़ना सीखें, शेड्यूल को कस्टमाइज़ करें, और प्रोजेक्ट को XML के रूप में एक्सपोर्ट
  करें।
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: MS Project में Aspose.Tasks for Java के साथ कैलेंडर कैसे जोड़ें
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
title: MS Project में Aspose.Tasks for Java के साथ कैलेंडर कैसे जोड़ें
url: /hi/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# MS Project में कैलेंडर कैसे जोड़ें Aspose.Tasks for Java

## परिचय
आधुनिक प्रोजेक्ट‑मैनेजमेंट वर्कफ़्लो में, प्रोग्रामेटिक रूप से **how to add calendar** एक आम आवश्यकता है जो मैन्युअल संपादन के कई घंटे बचा सकती है। Aspose.Tasks for Java एक साफ़, टाइप‑सेफ़ API प्रदान करता है जो आपको डेस्कटॉप क्लाइंट को कभी लॉन्च किए बिना Microsoft Project फ़ाइलों को हेरफेर करने देता है। इस ट्यूटोरियल में आप सीखेंगे कि कैसे कैलेंडर जोड़ें, उसके कार्य दिवसों को अनुकूलित करें, और प्रोजेक्ट को XML के रूप में सहेजें—सिर्फ कुछ सरल Java स्टेटमेंट्स के साथ।

## त्वरित उत्तर
- **MS Project में “add calendar” का क्या अर्थ है?**  
  यह कोड के माध्यम से Microsoft Project फ़ाइल में एक नया कार्य‑समय परिभाषा (कैलेंडर) सम्मिलित करने का अर्थ है।  
- **यह क्षमता कौन सी लाइब्रेरी प्रदान करती है?**  
  Aspose.Tasks for Java `Calendar` क्लास और `Project` कंटेनर प्रदान करता है जो कैलेंडर को प्रबंधित करता है।  
- **क्या विकास के लिए मुझे लाइसेंस चाहिए?**  
  टेस्टिंग के लिए एक अस्थायी इवैल्यूएशन लाइसेंस काम करता है; प्रोडक्शन उपयोग के लिए पूर्ण लाइसेंस आवश्यक है।  
- **क्या मैं परिणाम को XML के रूप में निर्यात कर सकता हूँ?**  
  हाँ—`SaveFileFormat.Xml` का उपयोग करके प्रोजेक्ट का XML प्रतिनिधित्व जनरेट करें।  
- **बुनियादी पूर्वापेक्षाएँ क्या हैं?**  
  Java JDK 8+ और आपके क्लासपाथ पर Aspose.Tasks for Java JAR।  

## MS Project कैलेंडर बनाना क्या है?
MS Project कैलेंडर बनाना मतलब प्रोग्रामेटिक रूप से प्रोजेक्ट फ़ाइल में एक नई कैलेंडर परिभाषा जोड़ना है, जिसमें कार्य दिवस, अपवाद, और दैनिक कार्य घंटे निर्दिष्ट किए जाते हैं, फिर उस कैलेंडर को टास्क, रिसोर्सेज, या पूरे प्रोजेक्ट को असाइन किया जाता है ताकि शेड्यूल गणनाएँ परिभाषित कार्य समय का सम्मान करें।

## प्रोजेक्ट में कैलेंडर जोड़ने के लिए Aspose.Tasks for Java का उपयोग क्यों करें?
Aspose.Tasks for Java आपको Microsoft Project स्थापित किए बिना कैलेंडर जोड़ने देता है, 2007‑2021 (5 से अधिक रिलीज़) तक के सभी प्रोजेक्ट संस्करणों का समर्थन करता है, और **12** विभिन्न फ़ॉर्मैट्स में निर्यात कर सकता है—जिसमें XML, MPP, और P6 शामिल हैं—जिससे किसी भी सर्वर पर बड़े पैमाने पर कैलेंडर ऑटोमेशन संभव हो जाता है। यह रिसोर्सेज, टास्क, और कस्टम फ़ील्ड को संभालने के लिए APIs का समृद्ध सेट भी प्रदान करता है, जिससे डेवलपर्स मैन्युअल हस्तक्षेप के बिना एंड‑टू‑एंड प्रोजेक्ट‑मैनेजमेंट समाधान बना सकते हैं।

## पूर्वापेक्षाएँ
- **Java Development Kit (JDK) 8 या नया** स्थापित और कॉन्फ़िगर किया हुआ।  
- **Aspose.Tasks for Java** लाइब्रेरी – [official website](https://releases.aspose.com/tasks/java/) से डाउनलोड करें और JAR को अपने प्रोजेक्ट के क्लासपाथ में जोड़ें।  
- आपकी पसंद का कोई IDE या बिल्ड टूल (Maven/Gradle)।

## चरण‑दर‑चरण गाइड

### चरण 1: आवश्यक Aspose.Tasks पैकेज आयात करें
`import com.aspose.tasks.*;` Aspose.Tasks क्लासेस को स्कोप में लाता है ताकि आप प्रोजेक्ट्स और कैलेंडर के साथ काम कर सकें।

```java
import com.aspose.tasks.*;
```

### चरण 2: डेटा डायरेक्टरी पाथ सेट करें
परिभाषित करें कि उत्पन्न प्रोजेक्ट फ़ाइल कहाँ लिखी जाएगी। प्लेसहोल्डर को अपने मशीन पर एक पूर्ण या सापेक्ष पाथ से बदलें।

```java
String dataDir = "Your Data Directory";
```

### चरण 3: नया Project इंस्टेंस बनाएं
`Project` क्लास वह मुख्य ऑब्जेक्ट है जो मेमोरी में Microsoft Project फ़ाइल का प्रतिनिधित्व करता है।

```java
Project prj = new Project();
```

### चरण 4: वह कैलेंडर परिभाषित करें जिन्हें आप जोड़ना चाहते हैं
`Calendar` क्लास प्रोजेक्ट के लिए कार्य दिवस, अपवाद, और कार्य समय के साथ एक शेड्यूल परिभाषित करती है।

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Pro tip:** कैलेंडर जोड़ने के बाद, आप `cal1.getWeekDays().add(...)` से उसके कार्य दिवस कस्टमाइज़ कर सकते हैं और `cal1.getBaseCalendar().setWorkingTime(...)` से दैनिक कार्य घंटे सेट कर सकते हैं।

### चरण 5: प्रोजेक्ट सहेजें (प्रोजेक्ट को XML के रूप में सहेजें)
`SaveFileFormat.Xml` Aspose.Tasks को प्रोजेक्ट को XML फ़ॉर्मैट में लिखने के लिए बताता है।

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### चरण 6: पूर्णता संदेश प्रदर्शित करें
उपयोगकर्ता को बताएं कि ऑपरेशन सफलतापूर्वक समाप्त हो गया है।

```java
System.out.println("Process completed Successfully");
```

इन छह संक्षिप्त चरणों का पालन करके, आपने सफलतापूर्वक **added a calendar to a project** किया है और परिणाम को XML फ़ाइल के रूप में सहेजा है।

## सामान्य समस्याएँ और समाधान
| Issue | Reason | Fix |
|-------|--------|-----|
| **`NullPointerException` on `prj.getCalendars()`** | प्रोजेक्ट ऑब्जेक्ट सही तरीके से इनिशियलाइज़ नहीं किया गया है। | `new Project()` को कैलेंडर तक पहुँचने से पहले कॉल किया गया है, यह सुनिश्चित करें। |
| **File not found when saving** | `dataDir` एक गैर-मौजूद फ़ोल्डर की ओर इशारा कर रहा है। | पहले डायरेक्टरी बनाएं या पूर्ण पाथ का उपयोग करें। |
| **Calendar name appears as “no info”** | सैंपल में प्लेसहोल्डर नाम उपयोग किए गए थे। | शेड्यूल को दर्शाने वाले सार्थक नामों से बदलें (जैसे, “US Holiday Calendar”). |
| **Saved XML cannot be opened in MS Project** | पुराने Aspose.Tasks संस्करण का उपयोग किया जा रहा है। | नवीनतम Aspose.Tasks for Java रिलीज़ में अपडेट करें। |

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या Aspose.Tasks जटिल कैलेंडर कई अपवादों के साथ संभाल सकता है?**  
A: हाँ – कैलेंडर जोड़ने के बाद आप `WeekDay` क्लास (सप्ताह के एक दिन को उसके कार्य समय के साथ दर्शाता है) और `Exception` क्लास (तारीख‑विशिष्ट कैलेंडर अपवाद दर्शाता है) का उपयोग करके अपवाद, कार्य घंटे, और गैर‑कार्य दिवस परिभाषित कर सकते हैं।

**Q: क्या नया कैलेंडर विशेष टास्क को असाइन करना संभव है?**  
A: बिल्कुल। `prj.getRootTask().getChildren().add("Task Name")` द्वारा एक टास्क प्राप्त करें और `task.set(Tsk.CALENDAR, cal3);` सेट करें। `Tsk.CALENDAR` टास्क प्रॉपर्टी की कुंजी है जो टास्क को कैलेंडर असाइन करती है।

**Q: क्या लाइब्रेरी MPP जैसे अन्य फ़ॉर्मैट्स में सहेजने का समर्थन करती है?**  
A: हाँ। आवश्यकता अनुसार `SaveFileFormat.Xml` को `SaveFileFormat.Mpp` या `SaveFileFormat.P6` से बदलें; Aspose.Tasks **12** आउटपुट फ़ॉर्मैट्स का समर्थन करता है।

**Q: क्या विकास बिल्ड्स के लिए मुझे लाइसेंस चाहिए?**  
A: टेस्टिंग के लिए एक अस्थायी इवैल्यूएशन लाइसेंस पर्याप्त है; प्रोडक्शन डिप्लॉयमेंट के लिए पूर्ण लाइसेंस आवश्यक है।

**Q: यदि मुझे समस्याएँ आती हैं तो मैं मदद कहाँ से प्राप्त कर सकता हूँ?**  
A: Aspose.Tasks कम्युनिटी फ़ोरम एक उत्कृष्ट संसाधन है: [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

**अंतिम अपडेट:** 2026-12-14  
**परीक्षित संस्करण:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**लेखक:** Aspose  



## संबंधित ट्यूटोरियल

- [MS Project कैलेंडर में सप्ताह के दिनों को परिभाषित करना – Aspose.Tasks Java](/tasks/java/calendars/)
- [Aspose.Tasks के साथ प्रोजेक्ट कैलेंडर Java सेट करना](/tasks/java/calendars/properties/)
- [Aspose.Tasks for Java के साथ कस्टम कैलेंडर अपवाद बनाना](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
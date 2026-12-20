---
date: 2026-12-20
description: Java में default calendar aspose.tasks कैसे जोड़ना सीखें। यह चरण‑दर‑चरण
  गाइड आपको दिखाता है कि कैसे एक मानक MS Project कैलेंडर बनाएं, उसे डिफ़ॉल्ट सेट करें,
  और प्रोजेक्ट फ़ाइल को जल्दी सहेजें।
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: Aspose.Tasks के साथ default calendar जोड़ें
og_description: Java में default calendar aspose.tasks कैसे जोड़ना सीखें। एक मानक
  MS Project कैलेंडर बनाएं, उसे डिफ़ॉल्ट सेट करें, और फ़ाइल को मिनटों में सहेजें।
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: Java में default calendar aspose.tasks कैसे जोड़ें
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
title: Java में default calendar aspose.tasks कैसे जोड़ें
url: /hi/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java में डिफ़ॉल्ट कैलेंडर aspose.tasks कैसे जोड़ें

## परिचय
इस ट्यूटोरियल में आप Aspose.Tasks for Java लाइब्रेरी का उपयोग करके Microsoft Project फ़ाइल में **how to add default calendar aspose.tasks** जोड़ना सीखेंगे। हम एक मानक MS Project कैलेंडर बनाने, उसे डिफ़ॉल्ट (स्टैंडर्ड) कैलेंडर के रूप में प्रमोट करने, और प्रोजेक्ट फ़ाइल को सेव करने की प्रक्रिया दिखाएंगे। अंत तक, आप किसी भी Java‑आधारित प्रोजेक्ट‑मैनेजमेंट समाधान में कैलेंडर निर्माण को एम्बेड कर सकेंगे।

## त्वरित उत्तर
- **What does “standard calendar” mean?** यह डिफ़ॉल्ट कार्य‑समय परिभाषा है जो उन कार्यों पर लागू होती है जिनके पास कस्टम कैलेंडर असाइन नहीं किया गया है।  
- **Which library is required?** Aspose.Tasks for Java – एक शुद्ध‑Java API जो Microsoft Project स्थापित किए बिना काम करता है।  
- **Do I need a license?** विकास के लिए एक मुफ्त ट्रायल काम करता है; उत्पादन परिनियोजन के लिए एक व्यावसायिक लाइसेंस आवश्यक है।  
- **What file format is produced?** एक XML‑आधारित Microsoft Project फ़ाइल (`.xml`)।  
- **How long does the implementation take?** एक बुनियादी कैलेंडर सेटअप के लिए लगभग 5‑10 मिनट।

## डिफ़ॉल्ट कैलेंडर aspose.tasks कैसे जोड़ें?
`Project` Aspose.Tasks ऑब्जेक्ट है जो एक Microsoft Project फ़ाइल का प्रतिनिधित्व करता है। `Calendar` प्रोजेक्ट के लिए कार्य‑समय शेड्यूल को मॉडल करता है। एक नया `Project` ऑब्जेक्ट लोड करें, “My Cal” नाम का एक `Calendar` बनाएं, उस पर `makeStandardCalendar()` कॉल करें, और फिर प्रोजेक्ट को सेव करें। यह क्रम कैलेंडर बनाता है, उसे प्रोजेक्ट का डिफ़ॉल्ट बनाता है, और कुछ ही Java कोड लाइनों में फ़ाइल को डिस्क पर लिखता है।

## Microsoft Project में मानक कैलेंडर क्या है?
एक मानक कैलेंडर प्रोजेक्ट के लिए डिफ़ॉल्ट कार्य दिवस और घंटे निर्धारित करता है, आमतौर पर सोमवार से शुक्रवार, सुबह 8 से शाम 5 बजे तक। जब आप एक मानक कैलेंडर जोड़ते हैं, तो कोई भी कार्य जो कस्टम कैलेंडर असाइन नहीं किया गया है, इन कार्य समयों को विरासत में लेता है, जिससे प्रोजेक्ट में निरंतर शेड्यूलिंग सुनिश्चित होती है।

## कैलेंडर बनाने के लिए Aspose.Tasks का उपयोग क्यों करें?
Aspose.Tasks for Java **50+ इनपुट और आउटपुट फ़ॉर्मेट** का समर्थन करता है और **10,000 कार्य** तक के प्रोजेक्ट को पूरी फ़ाइल को मेमोरी में लोड किए बिना प्रोसेस कर सकता है। यह शुद्ध‑Java लाइब्रेरी आपको सर्वरों, CI पाइपलाइन, या किसी भी Java एप्लिकेशन पर Project फ़ाइल निर्माण को स्वचालित करने देती है, जिससे लाइसेंस प्राप्त Microsoft Project इंस्टॉलेशन की आवश्यकता समाप्त हो जाती है।

## पूर्वापेक्षाएँ
शुरू करने से पहले, सुनिश्चित करें कि निम्नलिखित उपलब्ध हैं:

### Java Development Kit (JDK) स्थापना
Oracle वेबसाइट या किसी OpenJDK वितरण से नवीनतम JDK स्थापित करें।

### Aspose.Tasks for Java लाइब्रेरी
लाइब्रेरी को [download page](https://releases.aspose.com/tasks/java/) से डाउनलोड करें। JAR को अपने प्रोजेक्ट के क्लासपाथ में जोड़ें।

## इम्पोर्ट पैकेज
इस ट्यूटोरियल के लिए हमें केवल एक इम्पोर्ट की आवश्यकता है:

```java
import com.aspose.tasks.*;
```

## स्टेप‑बाय‑स्टेप गाइड

### चरण 1: डेटा डायरेक्टरी सेट करें
परिभाषित करें कि उत्पन्न प्रोजेक्ट फ़ाइल कहाँ सहेजी जाएगी।

```java
String dataDir = "Your Data Directory";
```

`"Your Data Directory"` को अपने मशीन पर पूर्ण पथ से बदलें (उदाहरण के लिए, `C:/Projects/Output/`)।

### चरण 2: प्रोजेक्ट इंस्टेंस बनाएं
`Project` Aspose.Tasks का शीर्ष‑स्तरीय ऑब्जेक्ट है जो मेमोरी में एकल Microsoft Project फ़ाइल का प्रतिनिधित्व करता है। इसे इंस्टैंशिएट करने से आपको कैलेंडर, कार्य, संसाधन, और अन्य प्रोजेक्ट डेटा के लिए एक कंटेनर मिलता है।

```java
Project project = new Project();
```

### चरण 3: कैलेंडर को परिभाषित करें और उसे मानक बनाएं
`Calendar` वह क्लास है जो कार्य‑समय शेड्यूल को मॉडल करता है। **“My Cal”** नाम का नया कैलेंडर जोड़ना और `makeStandardCalendar` को कॉल करना इसे पूरे प्रोजेक्ट के लिए डिफ़ॉल्ट कैलेंडर बनाता है।

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **Pro tip:** `makeStandardCalendar` मेथड स्वचालित रूप से प्रदान किए गए कैलेंडर को प्रोजेक्ट के डिफ़ॉल्ट के रूप में चिह्नित करता है, जो बिल्कुल वही है जिसकी आपको आवश्यकता है जब आप **add default calendar** फ़ंक्शनालिटी चाहते हैं।

### चरण 4: प्रोजेक्ट को सेव करें
`SaveFileFormat` एक एनेमरेशन है जो प्रोजेक्ट को सेव करते समय उपयोग किए जाने वाले फ़ाइल फ़ॉर्मेट को निर्दिष्ट करता है। प्रोजेक्ट (नए कैलेंडर सहित) को एक XML फ़ाइल में सहेजें।

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

यदि आप अलग प्रोजेक्ट संस्करण पसंद करते हैं तो फ़ाइल नाम या फ़ॉर्मेट (`SaveFileFormat.Pp`) बदल सकते हैं।

### चरण 5: पूर्णता संदेश दिखाएँ
प्रक्रिया के बिना त्रुटियों के समाप्त होने का एक दृश्य संकेत दें।

```java
System.out.println("Process completed Successfully");
```

## सामान्य समस्याएँ और समाधान
| Issue | Cause | Fix |
|-------|-------|-----|
| **फ़ाइल नहीं मिली** | `dataDir` एक गैर‑मौजूद फ़ोल्डर की ओर इशारा करता है | फ़ोल्डर बनाएं या पूर्ण पथ का उपयोग करें |
| **लाइसेंस अपवाद** | उत्पादन में वैध Aspose.Tasks लाइसेंस के बिना चलाना | `License license = new License(); license.setLicense("Aspose.Tasks.lic");` के माध्यम से लाइसेंस फ़ाइल लागू करें |
| **खाली कैलेंडर** | कार्य समय परिभाषाएँ जोड़ना भूल जाना | यदि आपको कस्टम घंटे चाहिए तो `cal1.getWeekDays().add(WeekDay.DayType.Monday)` आदि का उपयोग करें |

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या Aspose.Tasks सभी Microsoft Project संस्करणों के साथ संगत है?**  
A: हाँ, Aspose.Tasks Microsoft Project के कई संस्करणों का समर्थन करता है, 2000 से लेकर नवीनतम रिलीज़ तक।

**Q: क्या मैं कैलेंडर सेटिंग्स को आगे कस्टमाइज़ कर सकता हूँ?**  
A: बिल्कुल! आप कार्य दिवसों को बदल सकते हैं, अपवाद जोड़ सकते हैं, और `WeekDay` और `WorkingTime` क्लासेज़ का उपयोग करके विशिष्ट कार्य समय निर्धारित कर सकते हैं।

**Q: क्या Aspose.Tasks एंटरप्राइज़‑स्तर के अनुप्रयोगों के लिए उपयुक्त है?**  
A: निश्चित रूप से। यह लाइब्रेरी उच्च‑प्रदर्शन, स्केलेबल वातावरण के लिए डिज़ाइन की गई है और बड़े प्रोजेक्ट फ़ाइलों के लिए व्यापक समर्थन प्रदान करती है।

**Q: क्या Aspose.Tasks डेवलपर्स के लिए तकनीकी समर्थन प्रदान करता है?**  
A: हाँ, Aspose समर्पित फ़ोरम, टिकट‑आधारित समर्थन, और विस्तृत दस्तावेज़ीकरण प्रदान करता है जिससे आप किसी भी समस्या को जल्दी हल कर सकते हैं।

**Q: क्या मैं खरीदारी से पहले Aspose.Tasks को आज़मा सकता हूँ?**  
A: हाँ, आप [Aspose वेबसाइट](https://purchase.aspose.com/buy) पर उपलब्ध मुफ्त ट्रायल संस्करण का उपयोग कर सकते हैं, जिससे आप सभी सुविधाओं का मूल्यांकन कर सकते हैं।

---

**अंतिम अपडेट:** 2026-12-20  
**परीक्षण किया गया:** Aspose.Tasks for Java 24.12  
**लेखक:** Aspose

## संबंधित ट्यूटोरियल

- [Aspose.Tasks for Java के साथ प्रोजेक्ट में कैलेंडर जोड़ें](/tasks/java/calendars/create/)
- [Aspose.Tasks के साथ Java में प्रोजेक्ट कैलेंडर सेट करने का तरीका](/tasks/java/calendars/properties/)
- [Aspose.Tasks for Java के साथ कस्टम कैलेंडर अपवाद बनाएं](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
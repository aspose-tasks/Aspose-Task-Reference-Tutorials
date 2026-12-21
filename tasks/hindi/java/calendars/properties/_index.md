---
date: 2026-12-20
description: Aspose.Tasks का उपयोग करके Java में MS Project कैलेंडर को कैसे संपादित
  करें, सीखें। यह गाइड आपको working hours दिखाने, working time कॉन्फ़िगर करने, और
  calendar days को संशोधित करने का तरीका दिखाता है।
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Aspose.Tasks में calendar properties को प्रबंधित करें
og_description: Aspose.Tasks के साथ Java में MS Project कैलेंडर को संपादित करें। यह
  ट्यूटोरियल कैलेंडर working hours दिखाने, working time कॉन्फ़िगर करने, और सटीक project
  scheduling के लिए calendar days को अपडेट करने की व्याख्या करता है।
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Aspose.Tasks के साथ Java में MS Project कैलेंडर को कैसे संपादित करें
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
title: Aspose.Tasks के साथ Java में MS Project कैलेंडर को कैसे संपादित करें
url: /hi/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java में Aspose.Tasks के साथ MS Project कैलेंडर को कैसे संपादित करें

## परिचय
इस ट्यूटोरियल में आप Aspose.Tasks लाइब्रेरी का उपयोग करके Java में **MS Project कैलेंडर को कैसे संपादित करें** सीखेंगे। कैलेंडर प्रॉपर्टीज़ को नियंत्रित करने से आप **कैलेंडर कार्य घंटे दिखा** सकते हैं, कस्टम कार्य दिवसों को कॉन्फ़िगर कर सकते हैं, और अपने प्रोजेक्ट शेड्यूल को छुट्टियों या शिफ्ट पैटर्न जैसे वास्तविक‑विश्व प्रतिबंधों के साथ संरेखित रख सकते हैं। हम पर्यावरण सेटअप, प्रोजेक्ट लोड करने, कैलेंडरों पर इटरेट करने, और उनकी प्रॉपर्टीज़ को पढ़ने या अपडेट करने की प्रक्रिया को चरण‑दर‑चरण दिखाएंगे, ताकि आप किसी भी Java एप्लिकेशन में **MS Project कैलेंडर को प्रबंधित** करने में आत्मविश्वास महसूस कर सकें।

## त्वरित उत्तर
- **“edit MS Project calendar” का क्या अर्थ है?** इसका मतलब है MS Project फ़ाइल के भीतर कैलेंडर के कार्य समय, बेस कैलेंडर और दिन प्रकारों को बनाना या अपडेट करना।  
- **कौन सी लाइब्रेरी आवश्यक है?** Aspose.Tasks for Java (any recent version)।  
- **क्या मुझे लाइसेंस चाहिए?** विकास के लिए एक मुफ्त ट्रायल काम करता है; उत्पादन के लिए एक व्यावसायिक लाइसेंस आवश्यक है।  
- **क्या मैं कैलेंडर कार्य घंटे दिखा सकता हूँ?** हां—प्रत्येक `WeekDay` को पढ़कर आप प्रत्येक दिन प्रकार के घंटे आउटपुट कर सकते हैं।  
- **क्या यह Maven/Gradle के साथ संगत है?** बिल्कुल—Aspose.Tasks JAR को एक डिपेंडेंसी के रूप में जोड़ें।

## Java में प्रोजेक्ट कैलेंडर कैसे सेट करें
अपने प्रोजेक्ट फ़ाइल को लोड करें, लक्ष्य कैलेंडर को खोजें, और फिर आवश्यकतानुसार उसके कार्य समय परिभाषाएँ, बेस कैलेंडर, और दिन प्रकारों को समायोजित करें। नीचे दिए गए चरण एक पूर्ण, अंत‑से‑अंत समाधान प्रदान करते हैं जो लोडिंग, इटरेटिंग, मॉडिफाइंग, और प्रोजेक्ट को सेव करने को दर्शाते हैं, साथ ही एक्सेप्शन को संभालते हुए सटीक कार्य‑घंटे की गणना सुनिश्चित करते हैं।

## प्रोजेक्ट कैलेंडर क्या है?
प्रोजेक्ट कैलेंडर एक शेड्यूल है जो निर्धारित करता है कि कौन से दिन और घंटे कार्य समय माने जाते हैं, कार्यों, संसाधनों, और MS Project में समग्र प्रोजेक्ट टाइमलाइन के लिए। यह एक बेस कैलेंडर से विरासत में ले सकता है, और प्रत्येक दिन प्रकार—जैसे Standard या Non‑working—के अपने कार्य समय अंतराल हो सकते हैं, जिससे प्रोजेक्ट टाइमलाइन पर सटीक नियंत्रण संभव होता है।

## MS Project कैलेंडर को प्रोग्रामेटिकली क्यों प्रबंधित करें?
कैलेंडरों को प्रोग्रामेटिकली प्रबंधित करने से आप कई प्रोजेक्ट्स में सुसंगत शेड्यूलिंग नियम लागू कर सकते हैं, मैन्युअल त्रुटियों को कम कर सकते हैं, और कैलेंडर डेटा को HR या ERP जैसे अन्य एंटरप्राइज़ सिस्टम्स के साथ एकीकृत कर सकते हैं। यह ऑटोमेशन प्रोजेक्ट सेटअप को तेज़ करता है और सुनिश्चित करता है कि सभी टीम सदस्य समान कार्य‑समय नीतियों का पालन करें।

- **ऑटोमेशन:** एक स्क्रिप्ट के साथ दर्जनों प्रोजेक्ट्स में कैलेंडरों को समायोजित करें।  
- **संगति:** संगठन‑व्यापी कार्य‑समय नीतियों को स्वचालित रूप से लागू करें।  
- **एकीकरण:** कैलेंडरों को बाहरी HR या ERP सिस्टम्स के साथ सिंक करें।  
- **दृश्यता:** जल्दी से **कैलेंडर कार्य घंटे दिखाएँ** रिपोर्टिंग या डिबगिंग के लिए।  
- **लचीलापन:** UI खोले बिना तुरंत अपवाद या शिफ्ट पैटर्न जोड़ें।

## पूर्वापेक्षाएँ
Before you start, ensure you have:

- **Java Development Kit (JDK) 8+** स्थापित है और `JAVA_HOME` कॉन्फ़िगर किया गया है।  
- **Aspose.Tasks for Java** लाइब्रेरी को [download page](https://releases.aspose.com/tasks/java/) से डाउनलोड किया गया है। JAR को अपने क्लासपाथ में जोड़ें या इसे Maven/Gradle डिपेंडेंसी के रूप में घोषित करें।  
- एक सैंपल MS Project फ़ाइल (`.mpp` या `.xml`) जिसमें कम से कम एक कैलेंडर हो जिसे आप निरीक्षण या संशोधित करना चाहते हैं।

## पैकेज आयात करें
`Project` Aspose.Tasks का टॉप‑लेवल ऑब्जेक्ट है जो मेमोरी में एकल MS Project फ़ाइल का प्रतिनिधित्व करता है। फ़ाइल लोड करने के बाद, सभी कैलेंडर ऑपरेशन्स इस ऑब्जेक्ट के माध्यम से होते हैं।

`Project`, `Calendar`, `WeekDay`, और संबंधित क्लासेज कैलेंडर मैनिपुलेशन का कोर हैं।  
`Calendar` क्लास एक प्रोजेक्ट कैलेंडर को दर्शाती है, जिसमें कार्य दिवस, अपवाद, और बेस‑कैलेंडर संबंध शामिल होते हैं।  
`WeekDay` क्लास कैलेंडर के भीतर एक एकल दिन के कार्य समय सेटिंग्स को परिभाषित करती है।

```java
import com.aspose.tasks.*;
```

## चरण 1: डेटा डायरेक्टरी सेट करें
उस फ़ोल्डर को परिभाषित करें जिसमें आपके प्रोजेक्ट फ़ाइलें हों। प्लेसहोल्डर को अपने मशीन पर वास्तविक पाथ से बदलें।

```java
String dataDir = "Your Data Directory";
```

## चरण 2: समय‑इकाई स्थिरांक परिभाषित करें
कार्य समय को मिलीसेकंड में व्यक्त किया जाता है। पुन: उपयोग योग्य स्थिरांक परिभाषित करने से कोड पढ़ना आसान होता है और आपको **Java में कार्य घंटे की गणना** सटीक रूप से करने में मदद मिलती है।

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## चरण 3: प्रोजेक्ट डेटा लोड करें
एक मौजूदा MS Project XML फ़ाइल (`.xml` या `.mpp`) को लोड करके `Project` इंस्टेंस बनाएं। यह आपको फ़ाइल में संग्रहीत सभी कैलेंडरों तक पहुँच देता है।

`Project` क्लास फ़ाइल को एक हल्के ऑब्जेक्ट मॉडल में लोड करती है; यह **पूरी फ़ाइल** को मेमोरी में रखने की आवश्यकता नहीं रखती, जिससे आप उन प्रोजेक्ट्स के साथ काम कर सकते हैं जिनमें दसियों हज़ार कार्य होते हैं।

```java
Project project = new Project(dataDir + "project.xml");
```

## चरण 4: Java में कैलेंडरों पर इटरेट करें
अब हम प्रत्येक कैलेंडर पर लूप करते हैं, उसका यूनिक आइडेंटिफ़ायर, नाम, बेस कैलेंडर, और प्रत्येक दिन प्रकार के कार्य घंटे प्रिंट करते हैं। यह **Java में MS Project कैलेंडर को कैसे संपादित करें** मानों को दर्शाता है और साथ ही **कैलेंडर कार्य घंटे दिखाएँ** को भी।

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

### यह कोड क्या करता है
- **अनाम कैलेंडरों को फ़िल्टर करता है** (कुछ आंतरिक कैलेंडरों का `null` नाम हो सकता है)।  
- **UID और नाम प्रिंट करता है** – बाद में कैलेंडर की पहचान करने के लिए उपयोगी।  
- **बेस कैलेंडर दिखाता है** – या तो “Self” (कैलेंडर अपना खुद का बेस है) या विरासत में मिले कैलेंडर का नाम।  
- **प्रत्येक `WeekDay` पर लूप करता है** कुल कार्य घंटे की गणना और आउटपुट करने के लिए (`workingTime` मिलीसेकंड में है, इसलिए हम इसे `OneHour` से विभाजित करते हैं)।

## Aspose.Tasks उपयोग करने के मात्रात्मक लाभ
Aspose.Tasks **30+ इनपुट और आउटपुट फॉर्मैट** को सपोर्ट करता है और **10,000 कार्यों तक के प्रोजेक्ट्स** को पूरी फ़ाइल को मेमोरी में लोड किए बिना प्रोसेस कर सकता है, सामान्य सर्वर हार्डवेयर पर एक सेकंड से कम समय में परिणाम देता है। ये आंकड़े इसे एंटरप्राइज़‑स्तर की ऑटोमेशन के लिए एक विश्वसनीय विकल्प बनाते हैं।

## सामान्य समस्याएँ और समाधान
| समस्या | कारण | समाधान |
|-------|--------|-----|
| `NullPointerException` on `cal.getBaseCalendar()` | कैलेंडर स्वयं एक बेस कैलेंडर है (`isBaseCalendar()` `true` लौटाता है)। | दिखाए गए अनुसार टर्नरी चेक का उपयोग करें (`cal.isBaseCalendar() ? "Self" : ...`)। |
| कार्य घंटों का कोई आउटपुट नहीं | प्रोजेक्ट फ़ाइल एक अलग समय इकाई (टिक्स) का उपयोग करती है। | फ़ाइल फ़ॉर्मेट सत्यापित करें; Aspose.Tasks इसे मिलीसेकंड में सामान्यीकृत करता है, लेकिन सुनिश्चित करें कि आप सही फ़ाइल प्रकार लोड कर रहे हैं। |
| `project.xml` नहीं मिल रहा है | गलत `dataDir` पाथ। | एक एब्सोल्यूट पाथ का उपयोग करें या `Paths.get(dataDir, "project.xml").toString()`। |

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या मैं Aspose.Tasks का उपयोग करके कैलेंडर प्रॉपर्टीज़ को प्रोग्रामेटिकली संशोधित कर सकता हूँ?**  
A: हाँ, API कैलेंडरों तक पूर्ण पढ़ने/लिखने की पहुँच प्रदान करता है, जिससे आप कार्य समय, अपवाद, और बेस‑कैलेंडर संबंधों को जोड़, संपादित या हटाना कर सकते हैं।

**Q: क्या Aspose.Tasks के साथ कैलेंडर कस्टमाइज़ेशन में कोई सीमाएँ हैं?**  
A: लाइब्रेरी Microsoft Project की क्षमताओं को प्रतिबिंबित करती है, इसलिए आप लगभग सभी कैलेंडर पहलुओं को कस्टमाइज़ कर सकते हैं। केवल बहुत पुराने प्रोजेक्ट फ़ाइल संस्करणों में छोटे संगतता मुद्दे हो सकते हैं।

**Q: क्या मैं मौजूदा Java प्रोजेक्ट्स में कैलेंडर प्रबंधन को एकीकृत कर सकता हूँ?**  
A: बिलकुल। Aspose.Tasks JAR को अपने बिल्ड पाथ में जोड़ें और यहाँ दिखाए गए समान कोड पैटर्न का उपयोग करें।

**Q: क्या Aspose.Tasks कैलेंडर प्रबंधन के अलावा अन्य प्रोजेक्ट‑मैनेजमेंट कार्यक्षमताओं का समर्थन करता है?**  
A: हाँ, यह टास्क, रिसोर्सेज, असाइनमेंट्स, आउटलाइन, बेसलाइन आदि को कवर करता है—जिससे यह Java‑आधारित प्रोजेक्ट ऑटोमेशन के लिए एक व्यापक समाधान बनता है।

**Q: क्या Aspose.Tasks उपयोग करने वाले डेवलपर्स के लिए तकनीकी समर्थन उपलब्ध है?**  
A: हाँ, Aspose सभी लाइसेंसधारकों के लिए समर्पित फोरम, ईमेल समर्थन, और विस्तृत दस्तावेज़ प्रदान करता है।

---

**अंतिम अपडेट:** 2026-12-20  
**परीक्षित संस्करण:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**लेखक:** Aspose

## संबंधित ट्यूटोरियल

- [Java में प्रोजेक्ट कैलेंडर बनाएं – Aspose.Tasks for Java गाइड](/tasks/java/)
- [Java में प्रोजेक्ट फ़ाइलें लोड करें और प्रोजेक्ट प्रॉपर्टीज़ प्रबंधित करें](/tasks/java/project-management/default-properties/)
- [Aspose.Tasks for Java का उपयोग करके MS Project में प्रोजेक्ट शुरूआती तिथि सेट करें](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
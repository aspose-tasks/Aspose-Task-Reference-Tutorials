---
date: 2026-12-20
description: Scopri come aggiungere il calendario predefinito aspose.tasks in Java.
  Questa guida passo‑passo ti mostra come creare un calendario standard di MS Project,
  impostarlo come predefinito e salvare rapidamente il file del progetto.
images:
- /java/calendars/make-standard/og-image.png
keywords:
- add default calendar aspose.tasks
- standard project calendar java
- aspose.tasks calendar creation
- java project management
lastmod: 2026-12-20
linktitle: Aggiungi il calendario predefinito con Aspose.Tasks
og_description: Scopri come aggiungere il calendario predefinito aspose.tasks in Java.
  Crea un calendario standard di MS Project, impostalo come predefinito e salva il
  file in pochi minuti.
og_image_alt: Developer guide showing Java code to add default calendar using Aspose.Tasks
og_title: Come aggiungere il calendario predefinito aspose.tasks in Java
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
title: Come aggiungere il calendario predefinito aspose.tasks in Java
url: /it/java/calendars/make-standard/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come aggiungere il calendario predefinito aspose.tasks in Java

## Introduzione
In questo tutorial imparerai **come aggiungere il calendario predefinito aspose.tasks** a un file Microsoft Project usando la libreria Aspose.Tasks per Java. Vedremo come creare un calendario standard di MS Project, promuoverlo a calendario predefinito (standard) e salvare il file di progetto. Alla fine, sarai in grado di incorporare la creazione del calendario in qualsiasi soluzione di gestione progetti basata su Java.

## Risposte rapide
- **Cosa significa “calendario standard”?** È la definizione predefinita di orario di lavoro applicata ai task che non hanno un calendario personalizzato assegnato.  
- **Quale libreria è necessaria?** Aspose.Tasks per Java – un'API pure‑Java che funziona senza l'installazione di Microsoft Project.  
- **Ho bisogno di una licenza?** Una versione di prova gratuita è sufficiente per lo sviluppo; è necessaria una licenza commerciale per le distribuzioni in produzione.  
- **Quale formato di file viene prodotto?** Un file Microsoft Project basato su XML (`.xml`).  
- **Quanto tempo richiede l'implementazione?** Circa 5‑10 minuti per una configurazione di calendario di base.

## Come aggiungere il calendario predefinito aspose.tasks?
`Project` è l'oggetto Aspose.Tasks che rappresenta un file Microsoft Project. `Calendar` modella un programma di orario di lavoro per il progetto. Carica un nuovo oggetto `Project`, crea un `Calendar` chiamato “My Cal”, chiama `makeStandardCalendar()` su di esso, quindi salva il progetto. Questa sequenza crea il calendario, lo imposta come predefinito del progetto e scrive il file su disco in poche righe di codice Java.

## Che cos'è un calendario standard in Microsoft Project?
Un calendario standard definisce i giorni e le ore di lavoro predefiniti per un progetto, tipicamente da lunedì a venerdì, dalle 8:00 alle 17:00. Quando aggiungi un calendario standard, qualsiasi task che non ha un calendario personalizzato assegnato eredita questi orari di lavoro, garantendo una pianificazione coerente in tutto il progetto.

## Perché usare Aspose.Tasks per creare un calendario?
Aspose.Tasks per Java supporta **oltre 50 formati di input e output** e può elaborare progetti con fino a **10.000 task** senza caricare l'intero file in memoria. Questa libreria pure‑Java ti consente di automatizzare la creazione di file Project su server, pipeline CI o qualsiasi applicazione Java, eliminando la necessità di un'installazione licenziata di Microsoft Project.

## Prerequisiti
Prima di iniziare, assicurati che i seguenti elementi siano presenti:

### Installazione del Java Development Kit (JDK)
Installa l'ultima versione del JDK dal sito Oracle o da una distribuzione OpenJDK.

### Libreria Aspose.Tasks per Java
Scarica la libreria dalla [pagina di download](https://releases.aspose.com/tasks/java/). Aggiungi il JAR al classpath del tuo progetto.

## Importa pacchetti
Abbiamo bisogno di un solo import per questo tutorial:

```java
import com.aspose.tasks.*;
```

## Guida passo‑passo

### Passo 1: imposta la directory dei dati
Definisci dove verrà salvato il file di progetto generato.

```java
String dataDir = "Your Data Directory";
```

Sostituisci `"Your Data Directory"` con il percorso assoluto sulla tua macchina (ad es., `C:/Projects/Output/`).

### Passo 2: crea un'istanza di progetto
`Project` è l'oggetto di livello superiore di Aspose.Tasks che rappresenta in memoria un singolo file Microsoft Project. Istanziarlo ti fornisce un contenitore per calendari, task, risorse e altri dati del progetto.

```java
Project project = new Project();
```

### Passo 3: definisci e rendi il calendario standard
`Calendar` è la classe che modella un programma di orario di lavoro. Aggiungere un nuovo calendario chiamato **“My Cal”** e chiamare `makeStandardCalendar` lo promuove a calendario predefinito per l'intero progetto.

```java
Calendar cal1 = project.getCalendars().add("My Cal");
Calendar.makeStandardCalendar(cal1);
```

> **Consiglio professionale:** Il metodo `makeStandardCalendar` segna automaticamente il calendario fornito come predefinito per il progetto, che è esattamente ciò di cui hai bisogno quando vuoi **aggiungere il calendario predefinito**.

### Passo 4: salva il progetto
`SaveFileFormat` è un'enumerazione che specifica il formato di file da utilizzare quando si salva un progetto. Persiste il progetto (incluso il nuovo calendario) in un file XML.

```java
project.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

Puoi cambiare il nome del file o il formato (`SaveFileFormat.Pp`) se preferisci una versione diversa di Project.

### Passo 5: visualizza il messaggio di completamento
Fornisci a te stesso un'indicazione visiva che il processo è terminato senza errori.

```java
System.out.println("Process completed Successfully");
```

## Problemi comuni e soluzioni
| Problema | Causa | Soluzione |
|----------|-------|-----------|
| **File non trovato** | `dataDir` punta a una cartella inesistente | Crea la cartella o usa un percorso assoluto |
| **Eccezione di licenza** | Esecuzione senza una licenza valida di Aspose.Tasks in produzione | Applica un file di licenza tramite `License license = new License(); license.setLicense("Aspose.Tasks.lic");` |
| **Calendario vuoto** | Dimenticare di aggiungere le definizioni di orario di lavoro | Usa `cal1.getWeekDays().add(WeekDay.DayType.Monday)` ecc., se ti servono ore personalizzate |

## Domande frequenti

**D:** Aspose.Tasks è compatibile con tutte le versioni di Microsoft Project?  
**R:** Sì, Aspose.Tasks supporta un'ampia gamma di versioni di Microsoft Project, dalla 2000 fino alle ultime release.

**D:** Posso personalizzare ulteriormente le impostazioni del calendario?  
**R:** Assolutamente! Puoi modificare i giorni lavorativi, aggiungere eccezioni e definire orari di lavoro specifici usando le classi `WeekDay` e `WorkingTime`.

**D:** Aspose.Tasks è adatto per applicazioni a livello enterprise?  
**R:** Certamente. La libreria è progettata per ambienti ad alte prestazioni e scalabili e offre supporto completo per file Project di grandi dimensioni.

**D:** Aspose.Tasks offre supporto tecnico per gli sviluppatori?  
**R:** Sì, Aspose fornisce forum dedicati, supporto basato su ticket e documentazione estesa per aiutarti a risolvere rapidamente qualsiasi problema.

**D:** Posso provare Aspose.Tasks prima di effettuare un acquisto?  
**R:** Sì, puoi esplorare una versione di prova gratuita disponibile sul [sito Aspose](https://purchase.aspose.com/buy), che ti permette di valutare tutte le funzionalità prima di impegnarti.

---

**Ultimo aggiornamento:** 2026-12-20  
**Testato con:** Aspose.Tasks for Java 24.12  
**Autore:** Aspose

## Tutorial correlati

- [Aggiungi calendario al progetto con Aspose.Tasks per Java](/tasks/java/calendars/create/)
- [Come impostare il calendario del progetto Java con Aspose.Tasks](/tasks/java/calendars/properties/)
- [Crea eccezioni di calendario personalizzate con Aspose.Tasks per Java](/tasks/java/calendar-exceptions/)

{{< blocks/products/pf/products-backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
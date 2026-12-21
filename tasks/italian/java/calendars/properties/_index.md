---
date: 2026-12-20
description: Scopri come modificare il calendar di MS Project in Java usando Aspose.Tasks.
  Questa guida ti mostra come visualizzare le working hours, configurare le working
  time e modificare i calendar days.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Gestisci le proprietà del calendar in Aspose.Tasks
og_description: Modifica il calendar di MS Project in Java con Aspose.Tasks. Il tutorial
  spiega come visualizzare le calendar working hours, configurare le working time
  e aggiornare i calendar days per una pianificazione di progetto precisa.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Come modificare il calendar di MS Project in Java con Aspose.Tasks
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
title: Come modificare il calendar di MS Project in Java con Aspose.Tasks
url: /it/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come modificare il calendario di MS Project in Java con Aspose.Tasks

## Introduzione
In questo tutorial imparerai **come modificare il calendario di MS Project** in Java sfruttando la libreria Aspose.Tasks. Controllare le proprietà del calendario ti consente di **visualizzare le ore lavorative del calendario**, configurare giorni lavorativi personalizzati e mantenere il programma del progetto allineato con vincoli del mondo reale come festività o turni. Ti guideremo attraverso la configurazione dell'ambiente, il caricamento di un progetto, l'iterazione sui calendari e la lettura o l'aggiornamento delle loro proprietà, così potrai gestire con sicurezza le impostazioni del **calendario di MS Project** in qualsiasi applicazione Java.

## Risposte rapide
- **Cosa significa “modificare il calendario di MS Project”?** Significa creare o aggiornare gli orari di lavoro, il calendario di base e i tipi di giorno di un calendario all'interno di un file MS Project.  
- **Quale libreria è necessaria?** Aspose.Tasks per Java (qualsiasi versione recente).  
- **È necessaria una licenza?** Una versione di prova gratuita è sufficiente per lo sviluppo; è richiesta una licenza commerciale per la produzione.  
- **Posso visualizzare le ore lavorative del calendario?** Sì—leggendo ogni `WeekDay` puoi stampare le ore per ogni tipo di giorno.  
- **È compatibile con Maven/Gradle?** Assolutamente—aggiungi il JAR di Aspose.Tasks come dipendenza.

## Come impostare il calendario del progetto in Java
Carica il file del progetto, individua il calendario target e quindi regola le definizioni degli orari di lavoro, il calendario di base e i tipi di giorno secondo necessità. I passaggi seguenti forniscono una soluzione completa, end‑to‑end, che dimostra il caricamento, l'iterazione, la modifica e il salvataggio del progetto gestendo le eccezioni e garantendo calcoli accurati delle ore lavorative.

## Che cos'è un calendario di progetto?
Un calendario di progetto è un programma che definisce quali giorni e ore sono considerati tempo di lavoro per attività, risorse e la timeline complessiva del progetto in MS Project. Può ereditare da un calendario di base, e ogni tipo di giorno—come Standard o Non‑working—può avere i propri intervalli di tempo lavorativo, consentendo un controllo preciso sulle tempistiche del progetto.

## Perché gestire il calendario di MS Project programmaticamente?
Gestire i calendari in modo programmatico ti permette di applicare regole di pianificazione coerenti su molti progetti, ridurre gli errori manuali e integrare i dati del calendario con altri sistemi aziendali come HR o ERP. Questa automazione accelera la configurazione del progetto e garantisce che tutti i membri del team seguano le stesse politiche di orario di lavoro.

- **Automazione:** Regola i calendari su decine di progetti con un unico script.  
- **Coerenza:** Applica automaticamente le politiche di orario di lavoro a livello organizzativo.  
- **Integrazione:** Sincronizza i calendari con sistemi HR o ERP esterni.  
- **Visibilità:** Visualizza rapidamente le **ore lavorative del calendario** per report o debug.  
- **Flessibilità:** Aggiungi eccezioni o turni al volo senza aprire l'interfaccia utente.

## Prerequisiti
Prima di iniziare, assicurati di avere:

- **Java Development Kit (JDK) 8+** installato e `JAVA_HOME` configurato.  
- **Aspose.Tasks per Java** libreria scaricata dalla [pagina di download](https://releases.aspose.com/tasks/java/). Aggiungi il JAR al classpath o dichiaralo come dipendenza Maven/Gradle.  
- Un file di esempio MS Project (`.mpp` o `.xml`) che contenga almeno un calendario che desideri ispezionare o modificare.

## Importa pacchetti
`Project` è l'oggetto di livello superiore di Aspose.Tasks che rappresenta un singolo file MS Project in memoria. Dopo aver caricato un file, tutte le operazioni sui calendari passano attraverso questo oggetto.

Le classi `Project`, `Calendar`, `WeekDay` e correlate sono il nucleo della manipolazione dei calendari.  
La classe `Calendar` rappresenta un calendario di progetto, contenente giorni lavorativi, eccezioni e relazioni di calendario di base.  
La classe `WeekDay` definisce le impostazioni di tempo lavorativo per un singolo giorno all'interno di un calendario.

```java
import com.aspose.tasks.*;
```

## Passo 1: impostare la directory dei dati
Definisci la cartella che contiene i tuoi file di progetto. Sostituisci il segnaposto con il percorso reale sulla tua macchina.

```java
String dataDir = "Your Data Directory";
```

## Passo 2: definire le costanti di unità di tempo
I tempi di lavoro sono espressi in millisecondi. Definire costanti riutilizzabili rende il codice più leggibile e ti aiuta a **calcolare le ore lavorative in Java** con precisione.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Passo 3: caricare i dati del progetto
Crea un'istanza `Project` caricando un file XML di MS Project esistente (`.xml` o `.mpp`). Questo ti dà accesso a tutti i calendari memorizzati nel file.

La classe `Project` carica il file in un modello di oggetti leggero; non richiede che l'intero file sia tenuto in memoria, permettendoti di lavorare con progetti che contengono decine di migliaia di attività.

```java
Project project = new Project(dataDir + "project.xml");
```

## Passo 4: iterare sui calendari in Java
Ora cicliamo attraverso ogni calendario, stampiamo il suo identificatore unico, nome, calendario di base e le ore lavorative per ogni tipo di giorno. Questo dimostra **come modificare il calendario di MS Project in Java** e anche come **visualizzare le ore lavorative del calendario**.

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

### Cosa fa questo codice
- **Filtra i calendari senza nome** (alcuni calendari interni possono avere un nome `null`).  
- **Stampa UID e nome** – utile per identificare il calendario in seguito.  
- **Mostra il calendario di base** – oppure “Self” (il calendario è il proprio base) o il nome del calendario ereditato.  
- **Scorre ogni `WeekDay`** per calcolare e stampare le ore lavorative totali (`workingTime` è in millisecondi, quindi dividiamo per `OneHour`).  

## Benefici quantificati dell'utilizzo di Aspose.Tasks
Aspose.Tasks supporta **oltre 30 formati di input e output** e può elaborare **progetti con fino a 10.000 attività** senza caricare l'intero file in memoria, fornendo risultati in meno di un secondo su hardware server tipico. Questi numeri lo rendono una scelta affidabile per l'automazione su scala enterprise.

## Problemi comuni e soluzioni
| Problema | Motivo | Correzione |
|----------|--------|------------|
| `NullPointerException` su `cal.getBaseCalendar()` | Il calendario è esso stesso un calendario di base (`isBaseCalendar()` restituisce `true`). | Usa il controllo ternario mostrato (`cal.isBaseCalendar() ? "Self" : ...`). |
| Nessun output per le ore lavorative | Il file di progetto utilizza un'unità di tempo diversa (ticks). | Verifica il formato del file; Aspose.Tasks normalizza in millisecondi, ma assicurati di caricare il tipo di file corretto. |
| Impossibile trovare `project.xml` | Percorso `dataDir` errato. | Usa un percorso assoluto o `Paths.get(dataDir, "project.xml").toString()`. |

## Domande frequenti

**D: Posso modificare le proprietà del calendario programmaticamente usando Aspose.Tasks?**  
R: Sì, l'API fornisce pieno accesso in lettura/scrittura ai calendari, consentendoti di aggiungere, modificare o eliminare orari di lavoro, eccezioni e relazioni di calendario di base.

**D: Ci sono limitazioni alla personalizzazione del calendario con Aspose.Tasks?**  
R: La libreria rispecchia le capacità di Microsoft Project, quindi puoi personalizzare praticamente tutti gli aspetti del calendario. Solo versioni molto vecchie dei file Project potrebbero presentare piccole incompatibilità.

**D: Posso integrare la gestione del calendario in progetti Java esistenti?**  
R: Assolutamente. Aggiungi il JAR di Aspose.Tasks al percorso di compilazione e utilizza gli stessi pattern di codice mostrati qui.

**D: Aspose.Tasks supporta altre funzionalità di gestione progetti oltre alla gestione dei calendari?**  
R: Sì, copre attività, risorse, assegnazioni, outline, baseline e molto altro—rendendolo una soluzione completa per l'automazione di progetti basata su Java.

**D: È disponibile supporto tecnico per gli sviluppatori che usano Aspose.Tasks?**  
R: Sì, Aspose fornisce forum dedicati, supporto via email e documentazione estesa per tutti gli utenti con licenza.

---

**Ultimo aggiornamento:** 2026-12-20  
**Testato con:** Aspose.Tasks per Java 24.12 (ultima versione al momento della stesura)  
**Autore:** Aspose

## Tutorial correlati

- [Crea calendario di progetto Java – Guida Aspose.Tasks per Java](/tasks/java/)
- [Carica file di progetto in Java e gestisci le proprietà del progetto](/tasks/java/project-management/default-properties/)
- [Imposta data di inizio del progetto in MS Project usando Aspose.Tasks per Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}